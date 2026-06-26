# Business data via playbooks

How travel-domain business data (chat threads, slot state, calendar
events, itineraries) gets stored, read, and live-updated — entirely
through NoETL playbooks. The SPA never holds a database connection,
and after Round 03 of
[noetl/ai-meta#23](https://github.com/noetl/ai-meta/issues/23)
neither does the gateway. Every touch goes through a worker tool.

This page is the **pattern view**. For the playbook-specific
references, see:

- [Playbook: itinerary-planner](playbook-itinerary-planner) — the
  orchestrator that drives chat turns.
- [Playbook: calendar/list](playbook-calendar-list) — the read
  playbook the SPA calls when it needs to refresh the calendar
  widget.
- [Gateway integration](gateway-integration) — the wire shape
  between SPA and NoETL gateway, including how
  `calendar.event.touched` SSE frames trigger re-reads.

## Why this exists

NoETL's foundational rule
([Ephemeral Blueprints + Compute-Data Boundary](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)):

> Gateway is gatekeeper only.  Workers are atomic compute blocks.
> Data access happens inside a playbook step, never in the gateway
> or the client.

For the travel reference SPA this means:

| Layer | Allowed to touch business data? |
|---|---|
| Browser (SPA) | No. |
| Gateway | No. |
| Worker tool, called by a playbook step | Yes. |

Concretely the SPA cannot import `firebase` / `firebase-admin` /
`pg` / `mysql` / `mongodb`, and the gateway's `Cargo.toml` carries
zero database client crates (gateway PR
[#18](https://github.com/noetl/gateway/pull/18) deleted the last
Firestore subscription path).  Every read and write originates in
a playbook step that a worker executes.

Practical payoff: swapping the storage backend (Firestore →
Postgres → DynamoDB → …) becomes a playbook edit, not a coordinated
multi-codebase change. Adapting this reference SPA to your domain
follows the same pattern — see
[Adapting for your domain](adapting-for-your-domain).

## The cast

For the travel SPA the data-access pieces are:

| Piece | What | Lives at |
|---|---|---|
| `firestore_mcp` agent playbook | Wraps Firestore as an MCP tool surface (8 tool kinds: `set_doc`, `batch_set_docs`, `get_doc`, `batch_get_docs`, `query_collection`, `delete_doc`, `append_event`, `batch_append_events`, `replay_events`) | [`noetl/ops/automation/agents/mcp/firestore.yaml`](https://github.com/noetl/ops/blob/main/automation/agents/mcp/firestore.yaml) |
| `muno/playbooks/itinerary-planner` | The orchestrator. One execution per chat turn. Dispatches firestore_mcp tools to load + persist business data. | [`repos/travel/playbooks/itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml) |
| `travel/playbooks/catalog/calendar/list` | The read playbook the SPA calls when it needs the current calendar list (mount + re-read on `calendar.event.touched`) | [`repos/travel/playbooks/catalog/calendar/list.yaml`](https://github.com/noetl/travel/blob/main/playbooks/catalog/calendar/list.yaml) |
| `calendar.event.touched` event | Orchestrator-emitted NoETL event signaling a calendar write landed. Forwarded by the gateway as a SSE frame. | Emitted from `itinerary-planner.yaml`; forwarded by [`noetl/gateway/src/playbook_state.rs`](https://github.com/noetl/gateway/blob/main/src/playbook_state.rs) |
| `calendarSubscription.ts` | The SPA module that calls the read playbook on mount and re-runs it on each `calendar.event.touched` SSE frame | [`repos/travel/src/api/calendarSubscription.ts`](https://github.com/noetl/travel/blob/main/src/api/calendarSubscription.ts) |

## Write path: orchestrator turn

A single chat turn from the user is one orchestrator execution.
The orchestrator does its own work in Python tool steps and then
dispatches Firestore writes via `firestore_mcp`.

```
SPA  ──POST /graphql executePlaybook(muno/playbooks/itinerary-planner, …)──▶  gateway
                                                                              │
                                                                              ▼
                                                                          noetl /api/execute
                                                                              │
                                                                              ▼
                                          ┌──────────────────────────────────────────┐
                                          │  worker pool                             │
                                          │                                          │
                                          │  itinerary-planner orchestrator runs:    │
                                          │                                          │
                                          │  1. normalize_input (python)             │
                                          │  2. load_slot_state                      │
                                          │     └─ agent: firestore_mcp / get_doc    │
                                          │  3. extract_turn (python)                │
                                          │     ├─ slot updates                      │
                                          │     ├─ tool dispatches                   │
                                          │     ├─ widget envelopes                  │
                                          │     └─ Firestore docs + events to write  │
                                          │  4. persist_turn_docs_atomically         │
                                          │     └─ agent: firestore_mcp /            │
                                          │        batch_set_docs                    │
                                          │  5. append_turn_events_atomically        │
                                          │     └─ agent: firestore_mcp /            │
                                          │        batch_append_events               │
                                          │  6. render_widget_chat (python)          │
                                          │     └─ assembles UI envelopes + emits    │
                                          │        calendar.event.touched events to  │
                                          │        post_events                       │
                                          │  7. persist_render_docs_atomically       │
                                          │     └─ agent: firestore_mcp /            │
                                          │        batch_set_docs                    │
                                          │  8. append_render_events_atomically      │
                                          │     └─ agent: firestore_mcp /            │
                                          │        batch_append_events               │
                                          │        ↑                                 │
                                          │        Calendar event docs land here;    │
                                          │        calendar.event.touched events     │
                                          │        emitted to the NoETL event log    │
                                          │        in the SAME batch_append_events   │
                                          │        call, so the signal can never     │
                                          │        precede a failed Firestore write. │
                                          │  9. final_result → done.                 │
                                          └──────────────────────────────────────────┘
```

### Anatomy of one firestore_mcp dispatch

Each Firestore-touching step in the orchestrator is a single YAML
node of `kind: agent` that calls the firestore_mcp playbook with a
`tool` + `arguments` payload. The full surface is documented in the
[`firestore_mcp` page in the ops wiki](https://github.com/noetl/ops/wiki/agents-mcp-firestore);
the dispatch shape from a caller's perspective:

```yaml
- step: persist_turn_docs_atomically
  tool:
    kind: agent
    framework: noetl
    entrypoint: automation/agents/mcp/firestore
    payload:
      method: tools/call
      tool: batch_set_docs
      firestore_database: "{{ workload.firestore_database }}"
      arguments:
        items: "{{ extract_turn.context.turn_docs }}"
```

Where `extract_turn.context.turn_docs` is a Python-built list of
`{path, doc, merge}` triples that the orchestrator's
`extract_turn` step assembled earlier in the same execution.  The
list shape is identical regardless of how many docs go in — one
dispatch handles atomic batch writes of up to 500 documents (the
Firestore batch limit).

The other orchestrator step kinds that use firestore_mcp follow
the same shape with different `tool` + `arguments`:

| Step | tool | arguments |
|---|---|---|
| `load_slot_state` | `get_doc` | `{path: "{thread_path}/slot_state/current"}` |
| `persist_turn_docs_atomically` | `batch_set_docs` | `{items: [{path, doc, merge}, ...]}` |
| `append_turn_events_atomically` | `batch_append_events` | `{items: [{thread_path, event}, ...]}` |
| `persist_render_docs_atomically` | `batch_set_docs` | same shape; this batch carries the calendar event docs |
| `append_render_events_atomically` | `batch_append_events` | same shape; this batch carries `calendar.event.touched` |

## The `calendar.event.touched` signal

After Round 03 ([noetl/gateway#17](https://github.com/noetl/gateway/pull/17))
the gateway's `FORWARDED_EVENT_TYPES` allowlist includes
`calendar.event.touched`. The flow:

```
orchestrator render_widget_chat (Python step)
  └─ for each calendar event written this turn:
       post_events.append({"type": "calendar.event.touched",
                           "payload": {trip_id, user_uid, thread_path,
                                       event_id, op}})

append_render_events_atomically
  └─ firestore_mcp.batch_append_events writes them to Firestore
     AND emits each as a NoETL event on subject noetl.events.<exec>.…

noetl-server publishes the NoETL event on NATS
gateway/src/playbook_state.rs subscribes
  └─ event_type matches calendar.event.touched in FORWARDED_EVENT_TYPES
  └─ ConnectionHub::send_to_client routes to the SPA's SSE channel

SPA receives playbook/state SSE frame with
  event_type = "calendar.event.touched"
calendarSubscription.ts sees it
  └─ re-runs catalog://travel/playbooks/catalog/calendar/list
```

The orchestrator's success-conditional flow guarantees no phantom
signals: the `calendar.event.touched` events are flushed by the
same `append_render_events_atomically` step that runs strictly
AFTER `persist_render_docs_atomically` succeeds. A Firestore-write
failure stops the DAG before the signal reaches the event log.

## Read path: calendar widget refresh

When the SPA needs the current calendar list (on mount, or when a
`calendar.event.touched` frame arrives), it calls the read
playbook:

```
SPA  ──POST /graphql executePlaybook(
       travel/playbooks/catalog/calendar/list,
       { user_uid, trip_id, thread_path }
       )──▶  gateway  ──▶  noetl  ──▶  worker
                                          │
                                          ▼
   ┌──────────────────────────────────────────────────────┐
   │  catalog/calendar/list playbook runs:                │
   │                                                      │
   │  1. resolve_collection_path (python)                 │
   │     - users/{user_uid}/trips/{trip_id}/events  OR    │
   │     - {thread_path}/trip/current/events              │
   │                                                      │
   │  2. query_calendar_events                            │
   │     └─ agent: firestore_mcp / query_collection       │
   │        with collection_path + order_by start_at      │
   │                                                      │
   │  3. render_calendar_widget (python)                  │
   │     - assemble closed-contract calendar_view widget  │
   │       envelope from the returned documents           │
   └──────────────────────────────────────────────────────┘

Worker posts the final widget envelope back via /api/internal/callback/async
gateway forwards as playbook/result SSE frame
SPA receives + renders the calendar
```

The SPA never sees the collection path. The widget envelope from
the read playbook is closed-contract: `trip_id`, `display_events`,
`editable`, `empty_state_text`. Reading from a different backend
(swap firestore_mcp.query_collection for postgres_mcp.select) is a
playbook edit; the widget envelope, the SPA module, and the SSE
signal name all stay identical.

## End-to-end timeline: one user turn that adds a calendar entry

```
t=0    SPA  ─send "confirm Paris flight on 2026-06-27"─▶  gateway
t=0+   gateway dispatches executePlaybook(itinerary-planner, ...)
t=1s   worker: load_slot_state           ←  firestore get_doc
t=2s   worker: extract_turn (python) — builds turn_docs + post_events
t=3s   worker: persist_turn_docs         ─→  firestore batch_set_docs
t=4s   worker: append_turn_events        ─→  firestore batch_append_events
t=5s   worker: render_widget_chat — recognises a calendar write,
              appends calendar.event.touched events to post_events
t=6s   worker: persist_render_docs       ─→  firestore batch_set_docs
              (calendar event documents now durable in Firestore)
t=7s   worker: append_render_events      ─→  firestore batch_append_events
              (calendar.event.touched events emitted to NoETL log)
t=7s+  noetl publishes events on noetl.events.<exec>.…
t=7s+  gateway subscribes; calendar.event.touched matches
       FORWARDED_EVENT_TYPES; forwards to SPA's SSE
t=7s+  SPA's calendarSubscription receives playbook/state frame
       with event_type=calendar.event.touched
t=7s+  SPA re-runs catalog/calendar/list playbook
t=8s   read playbook query_collection ←  firestore
t=9s   widget envelope back via /api/internal/callback/async
t=9s+  SPA renders the updated calendar
```

Note: the orchestrator's `playbook.completed` event is also
forwarded (it has been since v2.11.0). The SPA's
`calendarSubscription.ts` keeps listening for `playbook.completed`
as a fallback so turns that finish without writing a calendar
event still clear loading state.

## What this pattern is NOT

- It is **not** a Firestore-specific design. firestore_mcp is one
  implementation of the agent-as-MCP pattern. Swap it for
  `postgres_mcp`, `dynamo_mcp`, your own
  `{backend}_mcp.yaml` — the orchestrator dispatch shape stays the
  same; only the agent playbook's underlying tool implementation
  changes.
- It is **not** a generic "ORM in YAML" abstraction. The tools the
  agent exposes are the operations the domain actually needs
  (`get_doc`, `batch_set_docs`, `query_collection`,
  `append_event`), not a CRUD-for-everything surface.
- It is **not** a hot path that flows through the gateway. The
  gateway proxies `/noetl/execute`; the worker calls the agent
  playbook in-process via the `noetl` framework dispatch. Inter-
  agent traffic doesn't traverse the gateway.

## Adapting for your domain

To use this pattern with a different backend:

1. Author `your-backend_mcp.yaml` at
   `automation/agents/mcp/<your-backend>.yaml` in your ops repo.
   Expose the operations your domain orchestrator needs as
   `tools/list` + `tools/call` handlers — usually a small set,
   `get_<entity>` + `set_<entity>` + `query_<entity>` + one or
   two append-only event helpers if you want event sourcing.
2. Register the playbook on your NoETL catalog (`noetl register
   playbook -f ...`). Add the corresponding credential(s) via the
   keychain (`noetl register credential -f ...`).
3. Edit your domain orchestrator's `tool: agent` dispatches —
   change `entrypoint: automation/agents/mcp/firestore` to
   `entrypoint: automation/agents/mcp/<your-backend>`, and rename
   the `tool:` field to match your agent's tool surface.
4. For live-update signals: pick an orchestrator-emitted event
   type name (e.g. `inventory.row.touched`); add it to the
   gateway's `FORWARDED_EVENT_TYPES` allowlist
   ([`noetl/gateway/src/playbook_state.rs`](https://github.com/noetl/gateway/blob/main/src/playbook_state.rs)).
5. Add a read playbook at
   `catalog://your-domain/playbooks/catalog/<entity>/list` that
   takes the routing key in workload and emits the read widget's
   envelope.
6. Point the SPA's subscription module at the new playbook + the
   new signal name.

The widget contract — schemas under
`playbooks/widget-contract/*.schema.json` and React renderers
under `src/components/widgets/` — stays the same.

## MCP provider credential resolution

Each external-API MCP provider playbook needs an API token. On the
prod **Rust** runtime the working mechanism is an **in-python
Workload-Identity read of GCP Secret Manager**, done inside the
provider's `tool: python` step:

1. Mint an OAuth2 access token from the GKE metadata server
   (`GET http://metadata.google.internal/.../service-accounts/default/token`
   with `Metadata-Flavor: Google`) — stdlib `urllib`, no `google-auth`
   library.
2. Read the GSM secret via the Secret Manager REST API with that token.
3. Base64-decode the payload, then extract the field the playbook needs.

The worker pod's GSA
`noetl-worker-mcp@noetl-demo-19700101.iam.gserviceaccount.com` holds
`roles/secretmanager.secretAccessor` on each provider secret.

| Provider | MCP playbook | GSM secret | Field extracted |
|---|---|---|---|
| Flights (Duffel) | `automation/agents/mcp/duffel.yaml` | `duffel-api-test` | `.data.token` (full credential file) → `Authorization: Bearer` |
| Hotels (HotelBeds) | `automation/agents/mcp/hotelbeds.yaml` | `hotelbeds-hotels-test` | `apikey` + `secret` → SHA256 `X-Signature` |
| Activities (HotelBeds) | `automation/agents/mcp/hotelbeds-activities.yaml` | `hotelbeds-activities-test` | `apikey` + `secret` |
| Transfers (HotelBeds) | `automation/agents/mcp/hotelbeds-transfers.yaml` | `hotelbeds-transfers-test` | `apikey` + `secret` |
| Places (Google) | `automation/agents/mcp/google-places.yaml` | (metadata-minted OIDC bearer) | searchText OAuth bearer |

All five use the same library-free metadata-token + Secret Manager REST
pattern (noetl/ai-meta#137). `mcp/duffel` was migrated to it on
2026-06-25; before that it tried a keychain *wallet* entry
(`kind: secrets` / `provider: gcp`, read via
`{{ keychain.duffel_token.token }}`), which **does not resolve on the
Rust runtime** — the template namespace renders empty, so the bearer
was blank and Duffel returned `401 invalid_authorization_header`. The
keychain wallet-shape gap is tracked as **noetl/ai-meta#151**
(`mcp/amadeus` still carries the broken shape but is removed from the
planner — `flight_provider: duffel`).

## Operator diagnostics

### Symptom → root cause

| Symptom | Likely cause | Where to look |
|---|---|---|
| SPA shows stale calendar; new event never appears | Either firestore write failed silently, or the `calendar.event.touched` signal isn't in FORWARDED_EVENT_TYPES | Check `noetl.event` log for `calendar.event.touched` rows tied to the execution_id; check gateway `playbook_state.rs:FORWARDED_EVENT_TYPES`. |
| Orchestrator emits `playbook.completed` but no `calendar.event.touched` | Render step didn't recognise the turn as a calendar-changing turn | Look at `render_widget_chat` step output for the `intent` variable; only `calendar_live` / certain other intents append the signal |
| Read playbook returns empty list when calendar should have entries | Wrong `collection_path` resolution — check whether the SPA is calling with `user_uid` or `thread_path` | `query_calendar_events` step in `catalog/calendar/list.yaml`; mirrors the path logic in `itinerary-planner.yaml` lines ~1067-1069 |
| Firestore write returns 401 / 403 | firestore_mcp credentials not registered, or the right credential not bound | `noetl get credential <name> --include-data` against gke-prod; check the keychain block on the `firestore_mcp.yaml` agent playbook |
| firestore_mcp dispatch never fires | Orchestrator's preceding step failed without short-circuiting; or the `next:` arc didn't route correctly | Walk the execution events for the parent orchestrator exec_id; `step.exit` events show which step ran last |
| Duffel flights return `401 invalid_authorization_header` (empty bearer) | Provider playbook used the keychain `kind: secrets`/`provider: gcp` wallet shape (`{{ keychain.*.token }}`), which renders empty on the Rust runtime (noetl/ai-meta#151) | Confirm `mcp/duffel` resolves the bearer via the in-python WI/GSM read (the `_secret_bearer` step), not a `keychain:` block; check the GSA has `secretmanager.secretAccessor` on `duffel-api-test` |

### Useful queries

The NoETL event log carries the full audit trail per execution.
Query against gke-prod with the gateway's `/noetl/postgres/execute`:

```sql
-- All calendar.event.touched events for one thread, latest first:
SELECT execution_id, created_at, payload->>'trip_id' AS trip_id,
       payload->>'event_id' AS event_id, payload->>'op' AS op
FROM noetl.event
WHERE event_type = 'calendar.event.touched'
  AND payload->>'thread_path' = '<thread_path>'
ORDER BY created_at DESC
LIMIT 20;
```

```sql
-- Recent firestore_mcp dispatches by tool + isError counts:
SELECT
  (result->'context'->>'tool') AS tool,
  COUNT(*) FILTER (WHERE (result->'context'->>'isError')::bool) AS errors,
  COUNT(*) AS total
FROM noetl.event
WHERE event_type = 'command.completed'
  AND result->'context'->>'backend' = 'firestore'
  AND created_at > NOW() - INTERVAL '1 hour'
GROUP BY 1
ORDER BY total DESC;
```

## Related

- [Playbook: itinerary-planner](playbook-itinerary-planner) — the
  orchestrator's step-by-step contract.
- [Playbook: calendar/list](playbook-calendar-list) — the read
  playbook's contract.
- [Gateway integration](gateway-integration) — wire-level shape
  between SPA and gateway, including the
  `calendar.event.touched` SSE forwarding.
- [Widget contract](widget-contract) — how widget envelopes are
  structured; what the SPA renders.
- [Adapting for your domain](adapting-for-your-domain) — the
  fork-and-adapt workflow.
- noetl wiki:
  [Credential Resolution Flow](https://github.com/noetl/noetl/wiki/credential-resolution-flow)
  — how credentials (Firestore service account, Duffel token, etc.)
  reach the worker tool that uses them.
- ops wiki:
  [Agent: Firestore MCP](https://github.com/noetl/ops/wiki/agents-mcp-firestore)
  — full tool reference for firestore_mcp.
