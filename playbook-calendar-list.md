# Playbook: calendar/list

Read playbook that returns the full `calendar_view` widget envelope
for a given trip.  The SPA calls it on widget mount and after each
`playbook.completed` signal on the NoETL SSE channel that indicates
the itinerary-planner may have written new calendar events.

Source:
[`playbooks/catalog/calendar/list.yaml`](https://github.com/noetl/travel/blob/main/playbooks/catalog/calendar/list.yaml)
(~160 lines).

## Purpose

The playbook reads all calendar-event documents for a trip from
Firestore and returns a pre-rendered `calendar_view` widget envelope.
It is the read-side counterpart to the calendar-event writes that
the itinerary-planner performs in `persist_render_docs_atomically`.

This playbook is used by:

- `src/api/calendarSubscription.ts` — calls it on widget mount and
  on each `playbook.completed` SSE signal.

It is not exposed in the NoETL catalog UI (`exposed_in_ui: false`)
and is not an MCP server (`agent: false`).

## Workload contract

```yaml
trip_id:      required  # the trip identifier
thread_path:  required when user_uid is null
              # e.g. "chat_threads/<id>"
user_uid:     optional  # authenticated user UID; null for anonymous threads
```

The remaining fields (`gcp_project`, `firestore_database`) have
defaults in the playbook's `workload:` block and do not need to be
supplied by the caller.

⚠ **`gcp_auth` is gone.** It was inert: Firestore access is
**Workload Identity / ADC** — the MCP child mints the worker's own
service-account token from the GKE metadata server — so there is no
credential alias and nothing in the keychain on this path. The field
named one and nothing read it.

⚠ **`gcp_project` was pinned to the wrong project** until
[noetl/travel#135](https://github.com/noetl/travel/pull/135). It read
`noetl-demo-19700101`, whose Firestore has been frozen since
**2026-08-09**, while live reads and writes go to
`shastaratech-noetl-prod` (newest document **2026-09-30**). Both
projects hold a `(default)` database and a `chat_threads` collection,
so the wrong project returns an **empty collection, not an error** —
an empty calendar is indistinguishable from a wrong-project read.

### When each field is used

| Field | Authenticated thread | Anonymous thread |
|---|---|---|
| `user_uid` | required (non-null, non-empty) | null / absent |
| `trip_id` | required | required |
| `thread_path` | optional (ignored) | required |

If `user_uid` is absent or null the playbook falls back to
`thread_path`; if both are absent it raises a validation error.

## Output

The playbook's final step (`render_calendar_widget`) emits:

```json
{
  "display_events": [ /* CalendarEvent[] sorted by start_at */ ],
  "event_count": 4,
  "envelope": {
    "widget_type": "calendar_view",
    "variant": "full",
    "schema_version": 1,
    "payload": {
      "trip_id": "<trip_id>",
      "display_events": [ /* same as above */ ],
      "editable": true,
      "empty_state_text": "No events yet. Confirm a flight or hotel to populate the schedule."
    }
  }
}
```

The `envelope.payload` shape matches `CalendarViewPayload` in
[`src/contracts/widgets.ts`](https://github.com/noetl/travel/blob/main/src/contracts/widgets.ts).
See [Widget contract](widget-contract) for the full schema.

## Dispatch chain

```
SPA (calendarSubscription.ts)
  └─ executePlaybook("travel/playbooks/catalog/calendar/list", workload)
       └─ NoETL gateway (GraphQL executePlaybook mutation)
            └─ NoETL worker: step resolve_collection_path (python)
            └─ NoETL worker: step query_calendar_events
                 └─ kind: playbook, path: automation/agents/mcp/firestore
                      └─ firestore_mcp.query_collection
            └─ NoETL worker: step render_calendar_widget (python)
```

The MCP server at `automation/agents/mcp/firestore` is a playbook in
the `noetl/ops` catalog.  The `query_collection` tool reads the
derived Firestore collection path and returns documents sorted by
`start_at` ascending.

⚠⚠ **It is reached with `kind: playbook`, not `kind: agent`.** This
step declared `kind: agent` until
[noetl/travel#135](https://github.com/noetl/travel/pull/135), and that
playbook **could never have run**: the server's `ToolKind` enum has
**25** variants and `agent` is not one of them — it is in the explicit
reject list beside `mcp`, `provider` and `result_fetch`
(`orchestrate-core/src/playbook.rs`). An MCP provider is an ordinary
child playbook, which is what
[`itinerary-planner`](playbook-itinerary-planner)'s
`persist_all_atomically` step already does.
[noetl/travel#134](https://github.com/noetl/travel/issues/134).

`scripts/business_catalog_items_test.py` now asserts that no playbook
under `playbooks/catalog/` uses a rejected kind, and the
`playbook tests` workflow runs it on every PR.

## Collection-path derivation

`resolve_collection_path` (step 1) derives the path from the workload:

```python
if user_uid:          # authenticated thread
    collection_path = f"users/{user_uid}/trips/{trip_id}/events"
else:                 # anonymous thread
    collection_path = f"{thread_path}/trip/current/events"
```

This mirrors the logic in
[`itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml)
around line 1066–1069 so both the orchestrator and the read playbook
always resolve to the same Firestore path.

## Source link

[`playbooks/catalog/calendar/list.yaml`](https://github.com/noetl/travel/blob/main/playbooks/catalog/calendar/list.yaml)

## Related

- [Playbook: itinerary-planner](playbook-itinerary-planner) — the
  orchestrator that writes calendar events and emits
  `calendar.event.touched` after each write.
- [Business data via playbooks](business-data-via-playbooks) — the
  pattern view: this read playbook is the SPA's only path to
  calendar data; documents the full read + write + live-update
  loop end-to-end.
- [Widget contract](widget-contract) — the `calendar_view` schema this
  playbook's output must conform to.
- [Gateway integration](gateway-integration) — how `executePlaybook`
  reaches the NoETL worker via the gateway.

## ⚠ Six defects, and the shape that finally worked

This playbook was registered in prod and **could not run**. Fixed over
noetl/travel#135 → #139, re-registered as **v6**, and verified by execution on
2026-10-07.

| # | defect | PR |
| :-- | :-- | :-- |
| 1 | `kind: agent` — not one of the 25 `ToolKind` variants, it is in the reject list | #135 |
| 2 | `gcp_project: noetl-demo-19700101` — retired, Firestore frozen since 2026-08-09 | #135 |
| 3 | no step named `start` — rejected at parse time, which **masked #1** | #136 |
| 4 | the render step read fields at the top level; they live under `data`, so **0 of 12** documents survived | #137 |
| 5 | `{{ query_calendar_events.result }}` — resolves to **nothing** | #138 |
| 6 | no `return_result` — the dispatch was **async**, so the step got `{"status":"started"}` | #139 |

Every one produced a **clean `COMPLETED`, 0 failed steps, and an empty calendar**. That
is also what a genuinely empty trip looks like, which is why each earlier fix appeared
to have worked.

### Proof it reads the live project

Same thread, same registered playbook, only `gcp_project` differing:

| run | `gcp_project` | `event_count` | `documents_returned` |
| :-- | :-- | --: | --: |
| live | `shastaratech-noetl-prod` | **12** | **12** |
| control | `noetl-demo-19700101` | **0** | **0** |

Firestore holds exactly **12** documents at
`chat_threads/chat-mtalhs7m-78hi4c/trip/current/events`, so the live number is
right and the control shows the discriminator works.

### Guards

- `scripts/calendar_list_render_test.py` — 20 checks, fixtures in the **real** envelope
  and wrapper shapes, with a RED control feeding the pre-fix assumption.
- `scripts/business_catalog_items_test.py` — 53 checks, including **structural** checks
  no fixture could replace: every playbook has a `start` step; no child is read via
  `.result`; and every child whose output is read declares `return_result`, a
  `result_step` and an integer `timeout`.

Both run in the `playbook tests` workflow on every PR.
