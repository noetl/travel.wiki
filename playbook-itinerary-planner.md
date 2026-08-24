# Playbook: itinerary-planner

The orchestrator playbook that runs once per user message in the
travel SPA. It is the worked example of "how a domain SPA's
business logic is one YAML file."

Source:
[`playbooks/itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml)
(~1450 lines).

## What it does

Given a user message in a chat thread, the playbook:

1. Loads current trip-planning state (slots: destination, dates,
   travelers, etc.) from Firestore.
2. Asks an LLM to extract slot updates from the user input and
   decide which tools (if any) to call (Google Places, Duffel).
3. Calls the tools through their MCP playbooks.
4. Normalizes responses into the slot state and persists the
   update through batched Firestore MCP calls.
5. Renders the result as one or more widget envelopes back to
   the SPA.
6. Persists associated calendar events when the user commits to
   bookings.

The entire flow runs in seconds end-to-end under normal cluster
load.

## Workflow steps (in order)

The playbook declares a `start` entry step plus the business
steps below. A normal provider-backed turn executes ~11 business
steps because only one provider branch runs. A render-only turn
executes 8-9. The full list:

| Step | Tool | Notes |
|---|---|---|
| `start` | `noop` | Entry step the Rust runtime requires; routes to `normalize_input`. See [Python → Rust migration §2](python-to-rust-migration). |
| `normalize_input` | `python` | Validates and normalizes the incoming user-message payload. |
| `load_slot_state` | `python` (**inline**) | Reads `chat_threads/<id>/slot_state/current` straight from the Firestore REST API. Was a `mcp/firestore` child playbook until v83 — that hop cost ~15 s for ~370 ms of work (see [Latency](#latency)). |
| `extract_turn` | `python` | Slot extraction. Runs **Vertex AI Gemini** first, then the deterministic heuristic routes — see [LLM extraction](#llm-extraction). |
| `call_google_places` / `call_duffel_offers` / `call_duffel_create_order` | `python` (**inline**) | Places and Duffel are called inline — no child execution. |
| `call_hotelbeds_hotels` / `call_hotelbeds_book` / `call_hotelbeds_activities` / `call_hotelbeds_transfers` | `playbook` → `mcp/hotelbeds*` | Hotels, activities and transfers are three independent **HotelBeds (APITUDE)** products, each its own MCP playbook, which replaced the removed Amadeus hotel search (Amadeus dropped developer-API support). Still child playbooks — [ai-meta#286](https://github.com/noetl/ai-meta/issues/286) tracks inlining them. |
| `skip_tool_dispatch` | `noop` | The no-tool branch. Load-bearing: exclusive-arc targets are skipped *terminally*, so the convergence point must not also be an arc of the branch. |
| `normalize_tool_response` | `python` | Coerces provider-specific responses into the shared internal shape. Single convergence point for every provider branch. |
| `render_widget_chat` | `python` | Builds the widget envelope(s) to send to the SPA. |
| `persist_all_atomically` | `playbook` → `mcp/firestore.batch_write` | Persists turn docs, render docs and events in **one** batched call. |
| `final_result` | `python` | Composes the final result the SPA gets from `executePlaybook`. |
| `shadow_slm_compare` | `python` | Shadow SLM comparison — off by default, never served. |

Exactly one provider branch fires per turn (or `skip_tool_dispatch` on a
no-tool turn), chosen by `extract_turn`.

> The MCP sub-playbook calls use `tool: kind: playbook` (`path:` +
> `payload:`). They were originally authored as the Python
> `kind: agent` shape, which the Rust runtime rejects — see
> [Rust runtime conformance](#rust-runtime-conformance--known-gaps).

The event stream remains replayable from Firestore. Batching only
collapses multiple adjacent Firestore writes into one MCP invocation;
the stored event types, widget envelopes, API call docs, calendar docs,
and slot-state projection stay in the same shapes clients already read.

## Workload contract

The playbook takes a workload like:

```yaml
workload:
  thread_id: "<uuid>"                  # which chat thread
  user_id: "<auth_subject>"             # from gateway session
  event_type: "user_message"            # what triggered this run
  event_payload:                        # the actual user input
    text: "trip to Paris"
  firestore_database: "(default)"
  ai_provider: "vertex-ai"              # was "openai" until v71
  llm_extraction_model: "gemini-2.5-flash"
  vertex_project: "noetl-demo-19700101"
  vertex_region: "us-central1"
  llm_extraction_enabled: true          # per-execution kill switch
  flight_provider: "duffel"             # duffel
  duffel_env: "test"
```

The SPA fills these in when it calls `executePlaybook` from
[`noetlClient.ts`](https://github.com/noetl/travel/blob/main/src/api/noetlClient.ts).

Credentials live in the NoETL keychain, not in the workload:

- `db_credential: pg_auth`
- `nats_credential: nats_credential`
- `keychain.openai_token.api_key` / `keychain.anthropic_token.api_key` — **still
  bound but no longer read.** Extraction moved to Vertex AI, which authenticates
  with the pod's Workload Identity rather than an API key. The aliases are left
  in place so nothing referencing them breaks.

The playbook references them by alias; the tool resolves them at
step execution. See the
[secrets-and-credentials rule](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
in the architecture doc.

## Where each pattern lives

### LLM as a deterministic extractor

`extract_turn` calls an LLM in JSON-mode with a system prompt
at
[`playbooks/agent/system_prompt_extraction.md`](https://github.com/noetl/travel/blob/main/playbooks/agent/system_prompt_extraction.md).
The output is a strict JSON object: which slots changed, which
tool to call next, which widget type to render. No natural-
language interpretation downstream — the python code reads the
JSON object.

### Provider abstraction through MCP playbooks

The playbook does not import Duffel directly. It
calls `tool: agent, framework: noetl, entrypoint: automation/agents/mcp/duffel`
(and similar). Each provider is a separate playbook in the
catalog under
[`automation/agents/mcp/`](https://github.com/noetl/ops/tree/main/automation/agents)
in `noetl/ops`. Adding a new provider is adding one MCP
playbook plus a new `call_<provider>` step here.

Current providers — full routing + auth matrix (all five wired into
`extract_turn` and dispatched through their own `call_<provider>`
step):

| Domain | Provider | Routing intent (`extract_turn.first_tool`) | MCP playbook · tool | Auth scheme | Secret store · credential | Live on prod? |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Places / enrichment | Google Places (New) | "trip to …", destination anchor → `mcp/google-places.search_text` | `automation/agents/mcp/google-places` · `search_text` | OAuth bearer minted from the GKE metadata server (Workload Identity / OIDC); no API key for searchText | metadata-server token (no GSM secret; WI binding of the worker KSA) | **LIVE** |
| Flights | Duffel (test) | flight / "fly to …" → `mcp/duffel.search_offers`, book → `create_order` | `automation/agents/mcp/duffel` · `search_offers`, `create_order` | Bearer token resolved by the in-python WI/GSM read (`_secret_bearer`: mint metadata-server token → read GSM → extract `.data.token`); same library-free pattern as HotelBeds / Google Places | GSM `duffel-api-test` via worker WI (worker GSA `noetl-worker-mcp@` holds `secretmanager.secretAccessor`) | **LIVE** |
| Hotels | HotelBeds (APITUDE) — Hotel Booking | "hotels in …" → `mcp/hotelbeds.search_hotels` | `automation/agents/mcp/hotelbeds` · `search_hotels` | `Api-key` + `X-Signature = SHA256(apiKey+secret+unix_seconds)`, `Accept-Encoding: gzip` | GSM `hotelbeds-hotels-test` via worker WI | **LIVE** |
| Activities | HotelBeds (APITUDE) — Activities | "things to do in …" → `mcp/hotelbeds-activities.search_activities` | `automation/agents/mcp/hotelbeds-activities` · `search_activities` | `Api-key` + `X-Signature` (as hotels) | GSM `hotelbeds-activities-test` via worker WI | **LIVE** — real `activity_list` rendered on prod (planner v1.5 / catalog v51) |
| Transfers | HotelBeds (APITUDE) — Transfers | "airport transfer from … to …" → `mcp/hotelbeds-transfers.search_transfers` | `automation/agents/mcp/hotelbeds-transfers` · `search_transfers` | `Api-key` + `X-Signature` (as hotels) | GSM `hotelbeds-transfers-test` via worker WI | **LIVE** — real `transfer_list` rendered on prod (planner v1.5 / catalog v51) |
| State / events | Firestore | (always, not intent-gated) | `automation/agents/mcp/firestore` · `get_doc`, `batch_*` | Workload Identity | metadata-server token | **LIVE** |

HotelBeds replaced the removed Amadeus hotel search. There are
**three independent HotelBeds APITUDE products**, each its own
playbook with its own apikey/secret, GSM secret, base path, and
rate limit — but a shared auth scheme: `Api-key` + per-request
`X-Signature = SHA256(apiKey + secret + unix_seconds)`, plus
`Accept-Encoding: gzip`. Each reads its `apikey`/`secret` from its
GSM secret (`hotelbeds-hotels-test` / `hotelbeds-activities-test`
/ `hotelbeds-transfers-test`) via the worker pod's Workload Identity
(the same library-free pattern as the google-places MCP, which mints
its searchText bearer from the metadata server rather than importing
`google.auth`). No secret values live in the playbooks.

All three HotelBeds products plus Google Places are wired into the
planner's routing: "hotels in Paris" → `call_hotelbeds_hotels`,
"things to do in Paris" → `call_hotelbeds_activities`, "airport
transfer to Paris" → `call_hotelbeds_transfers`, "trip to Paris" →
`call_google_places` — each routes exclusively (every other dispatch
arc skips).

Verification status (2026-06-26) — **Muno complete: all five
providers reachable one-shot and rendering REAL provider data in
their widgets** (planner v1.5, prod catalog v51). Each row below was
driven end-to-end on prod and the rendered `first_widget` inspected
(0 `synthetic-*` items):

- **Places** — `place_list` with a real Google Place (e.g.
  `ChIJD7fiBh9u5kcRYJSMaMOCCwQ`, "Paris").
- **Hotels** — `hotel_list` with 10 real HotelBeds hotels (e.g.
  `996693` "Hotel De La Villa Biron").
- **Activities** — `activity_list` with 10 real HotelBeds activities
  (e.g. `E-E10-CRUDINPAES` "Bateaux Parisiens – Paris Essentiel
  Early Dinner Cruise").
- **Transfers** — `transfer_list` with 10 real HotelBeds transfer
  rates (e.g. a CDG→Paris shared `Shuttle`, €44.40).
- **Flights (Duffel)** — `flight_list` with 10 real Duffel test
  offers (e.g. `off_0000B7iOjrb8pMvzd8N0cc`, USD \$223.21). The
  earlier `401 invalid_authorization_header` is gone: the bearer
  resolves via the in-python WI/GSM read of `duffel-api-test`
  (`.data.token`)
  ([noetl/ai-meta#151](https://github.com/noetl/ai-meta/issues/151)).

**Why Duffel for flights, not HotelBeds.** HotelBeds APITUDE has no
flights product — its three products are Hotel Booking, Activities,
and Transfers. So flights are sourced from Duffel (test environment),
which is also where the planner's `create_order` booking flow lives.
HotelBeds covers the three lodging/ground products; Duffel covers
air. Together with Google Places (destination enrichment) that is the
full five-provider set.

#### The synthetic-widget render bug (fixed v1.4 + v1.5)

Through catalog **v49 (planner v1.3)** routing was correct and every
`call_<provider>` tool returned real data, but the rendered widgets
showed **synthetic placeholder items** (`synthetic-hotel-1`,
`synthetic-activity-1`, …). Two independent defects on the render
side — the same Python→Rust step-result drift class as
[noetl/ai-meta#135](https://github.com/noetl/ai-meta/issues/135):

1. **`.summary` accessor shadow (v1.4).** `normalize_tool_response`
   returned its dict under the key `summary`, and `render_widget_chat`
   read `{{ normalize_tool_response.summary }}`. The Rust runtime
   shadows a step's `.summary` accessor with an auto-derived text
   summary, so the input resolved to the response-summary **string**
   instead of the dict — every provider widget collapsed to its
   synthetic fallback. Fix: return the dict under a non-colliding key
   `tool_result` and read `{{ normalize_tool_response.tool_result }}`.
   This fixed places/hotels/transfers/flights.

2. **>100 KB result-tier offload (v1.5).** Activities still rendered
   synthetic after v1.4. The HotelBeds activities envelope duplicates
   its items under both `control_data` and `data`, and the normalize
   result carried that full envelope **twice** (`raw_response` plus an
   unused top-level `raw`), pushing the result to ~118 KB. A step
   result over the 100 KB result-tier threshold
   ([noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104))
   is offloaded to object storage, and the off-server state builder
   hands the **next** step a placeholder rather than rehydrating it —
   so `render_widget_chat` saw an empty `tool_result` and fell back to
   `synthetic-activity-1`. Smaller results (flights ~76 KB) stayed
   inlined and rendered real. Fix: store only the lightweight envelope
   metadata in `raw_response` and drop the unused `raw` key; the
   activities result drops to ~25 KB and all five providers stay well
   under the threshold.

Transfers take the destination's GPS `to_code` as
`latitude,longitude` (e.g. CDG → `48.8566,2.3522`); the ATLAS
zone-code path 400s for Paris, so the planner passes coordinates.

### Hotel photos, real summary, and total rollup (planner v64)

Three planner refinements landed on `main` 2026-07-03 (source
squash [noetl/travel#95](https://github.com/noetl/travel/pull/95),
folding #88/#89/#93; live on prod via catalog registration —
planner **v64**, tracks
[noetl/ai-meta#175](https://github.com/noetl/ai-meta/issues/175) /
[#174](https://github.com/noetl/ai-meta/issues/174)):

- **Hotel photos on the card.** `search_hotels` now returns each
  hotel's `photos` (the HotelBeds MCP sources them from the Content
  API — see the
  [ops wiki HotelBeds MCP page](https://github.com/noetl/ops/wiki/agents-mcp-hotelbeds)).
  `_hotel_card` maps `photos` straight onto the widget card; the SPA
  `PhotoStrip` already renders `photos[0]` with an onError
  placeholder, so **no frontend change** was required.
- **Real itinerary summary.** The summary is assembled from the
  actually-booked flight + hotel (PNR / booking reference), not a
  placeholder.
- **Total rollup.** `_summary_components()` gates on a *confirmed*
  order: not-confirmed shows the picked-offer price + "selected";
  confirmed shows the order total + PNR and marks "(booked)". The
  same guard mirrors to hotels — fixes the earlier `$0 total +
  "(booked)"` on an un-booked offer.
- **Activities and transfers in the review.** The SPA renders
  `activity_list` / `transfer_list` with supported Add actions. The
  planner persists only the selected, normalised card
  (`picked_activity` / `picked_transfer`) rather than the full provider
  result set, preserving the slot-size fix above while letting the
  final `itinerary_summary` include selected activity and transfer
  prices in its notes and per-currency rollup.
- **Schema-safe cached hotel cards.** `itinerary_summary` embeds the
  selected hotel as a nested `hotel_card`. Cached slot state from older
  runs can carry `price_per_night` / `location.lat` / `location.lng` as
  strings, so the summary render path coerces valid numeric strings and
  drops invalid optional fields before emitting the widget envelope.

### Slot state as projection

The playbook builds slot state by replaying the events in the
thread. The `load_slot_state` step reads the projection;
`persist_turn_docs_atomically` and `persist_render_docs_atomically`
write it. The projection is rebuildable from the event log; it is a
cache, not the source of truth.

### Render decision in the playbook

`render_widget_chat` is `tool: python`. The python code reads
the extracted intent and the latest slot state and constructs
the widget envelope. The SPA never decides what to render;
the playbook does.

## Performance notes

The May 2026 consolidation reduced the declared workflow from
24 steps to 14 steps and the common provider-backed turn from about
18 executed steps to 11. It did this by adding Firestore MCP batch
methods in `noetl/ops` and using them for adjacent projection, replay,
widget, and chat writes.

Live validation on the demo GKE cluster used a temporary catalog path
(`muno/playbooks/itinerary-planner-consolidated`) before updating the
existing `muno/playbooks/itinerary-planner` registration. A three-turn
thread completed as:

| Turn | Widget | Executed steps | Duration |
|---|---:|---:|---:|
| Destination + party + dates | `place_list` | 11 | 12.494s |
| Flight options | `flight_list` | 11 | 15.213s |
| Schedule view | `calendar_view` | 8 | 8.846s |

The Firestore event sequence for that thread preserved the expected
order: `user_message`, `agent_slot_update`, optional
`agent_tool_call`, optional `agent_tool_response`,
`agent_widget_emit`, and `agent_chat`.

A single run still takes seconds, not milliseconds, because each step
is a NATS round-trip plus Postgres event writes through the worker pool.
The platform overhead per step varies with nested-playbook depth and
cluster load.

Under cluster contention (multiple concurrent threads on a
small worker pool), the duration can grow significantly. The
mitigations available:

- Bump `worker.autoscaling.minReplicas` in the Helm release
  (already at 3 in the demo cluster).
- Tune KEDA's `lagThreshold` and `cooldownPeriod` to react to
  bursts faster (the chart-templated `ScaledObject`).
- At the playbook level, keep adjacent Firestore projection and event
  writes grouped through `mcp/firestore.batch_set_docs` and
  `mcp/firestore.batch_append_events`.

The platform-side fix (batching event writes in the worker,
inlining trivial nested children) is tracked separately.

## Walking the source

Each step starts with `- step: <name>`. Look for:

- `desc:` for the step's purpose,
- `tool: { kind: ..., ... }` for what runs,
- `next.arcs[].step` for what runs after (with `when:` guards
  for conditional branches).

The
[NoETL DSL Refactoring Spec](https://github.com/noetl/docs/blob/main/docs/features/noetl_dsl_refactoring_spec.md)
defines `input`, `output`, `set`, `next`, and arc semantics.

## calendar.event.touched signal

After a successful `persist_render_docs_atomically` step that writes
one or more calendar-event documents to Firestore, the playbook
appends a `calendar.event.touched` event to the thread for each
calendar document written.  These events ride in the same
`append_render_events_atomically` batch call that persists the widget
envelope and the chat event, so they are never emitted for a failed
Firestore write.

### Payload shape

```python
{
    "thread_path": thread_path,
    "event": {
        "type": "calendar.event.touched",
        "payload": {
            "trip_id": trip_id,
            "user_uid": user_uid,          # null for anonymous threads
            "thread_path": thread_path,
            "event_id": cal_evt["event_id"],
            "op": "added",                 # currently always "added"
        },
        "actor": {
            "kind": "agent",
            "name": "muno-itinerary-planner",
        },
    },
}
```

One event is appended per calendar document in the batch.  For a
turn that produces three calendar entries (e.g. flight departure,
flight arrival, hotel check-in), three `calendar.event.touched`
events appear in the thread's Firestore event log.

### How the SPA uses this signal

The event is stored in the NoETL event log (Postgres) and published
on the NATS `noetl.events.*` subject.  The gateway's
`playbook_state.rs` `FORWARDED_EVENT_TYPES` allowlist now includes
`calendar.event.touched` (added in Round 03 of
[`noetl/ai-meta#23`](https://github.com/noetl/ai-meta/issues/23),
gateway v2.12.0, closing noetl/ai-meta#25).  The gateway NATS bridge
forwards the event as a `playbook/state` SSE frame to the originating
client.

`src/api/calendarSubscription.ts` listens for `calendar.event.touched`
as the primary signal for refreshing the `CalendarView` widget.
`playbook.completed` is kept as a fallback for turns that finish without
writing calendar events.  See [Gateway integration](gateway-integration)
for the full transport description.

## Rust runtime conformance & known gaps

This playbook was authored against the retired Python runtime. The
production Rust runtime parses it against a strict typed schema, and
three Python-era traits had to be reconciled — all three are now
fixed and the planner runs end-to-end on prod; the
activities/transfers wiring in travel#62 registers cleanly on the
Rust runtime (kind v12). Its prod planner re-register (reported as
v48 in noetl/ai-meta#137) is not re-confirmed in this session. The
general
catalogue is on the
[Python → Rust migration](python-to-rust-migration) page; the
playbook-specific status:

1. **Fixed — `kind: agent` → `kind: playbook`.** All 9 MCP
   sub-playbook calls used the Python `kind: agent` shape, which is
   not a Rust `ToolKind`; the server rejected the playbook at
   execute time with
   `400 … ToolDefinition at line 125` (the `load_slot_state` step).
   Converted to `kind: playbook` (`entrypoint:`→`path:`, drop
   `framework:`, keep `payload:`) + added the required `start` step.
   Shipped in [noetl/travel#59](https://github.com/noetl/travel/pull/59);
   the 4 MCP dep playbooks got their own `start` step in
   [noetl/ops#209](https://github.com/noetl/ops/pull/209). After this,
   "trip to Paris" parses, validates, and drives `start → normalize_input
   → load_slot_state → extract_turn → persist_turn_docs_atomically →
   append_turn_events_atomically` with 0 failures.

2. **Fixed — routing result-path drift.** The `next.when:` arcs
   read `extract_turn.first_tool` against the Rust worker's actual
   step-result shape (the Python-era `extract_turn.context.first_tool`
   wedged every arc). All `extract_turn.<field>` references were
   audited and aligned. Tracked:
   [noetl/ai-meta#135](https://github.com/noetl/ai-meta/issues/135).
   Verified live: each intent routes to exactly one `call_<provider>`
   arc and the run reaches `final_result: COMPLETED`.

3. **Fixed — MCP child results flow back.** The Rust `playbook` tool
   now returns the child playbook's real result (tools 3.18.0
   `return_result`) and forwards an explicit `payload:` (tools
   3.18.1). `normalize_tool_response` receives the full provider
   response, so a provider-backed turn builds a real itinerary.
   Tracked:
   [noetl/ai-meta#136](https://github.com/noetl/ai-meta/issues/136).
   See [Python → Rust migration §5](python-to-rust-migration).

Umbrella: [noetl/travel#60](https://github.com/noetl/travel/issues/60).

## LLM extraction

`extract_turn` runs **Vertex AI Gemini 2.5 Flash** in
`noetl-demo-19700101` / `us-central1`, authenticated with the pod's **Workload
Identity** — no API key, and no OpenAI dependency.

### It is a slot extractor, not a call builder

This split is the whole design. The model runs **before** the routing chain and
contributes `slot_updates` **only**; the deterministic heuristic then routes and
builds every provider call.

The model understands `"Lisbon"`, which the heuristic's small gazetteer cannot.
The heuristic constructs geolocation, IATA codes and default dates correctly,
which the model does not. Letting the model choose tools *and* build their
arguments was tried and broke flights, hotels and transfers.

Two pieces of deterministic glue bridge them: `region` is derived from
`flight_destination`, and from an airport code in the raw text, because every
provider branch gates on `region_ready`.

### Rules the extraction path enforces

| rule | why |
| :-- | :-- |
| **Merge, never replace.** The model may add or override a slot, never delete one the heuristic established. | It returned `{}` for a widget payload, wiping the parsed dates and looping the date picker forever. |
| **Skip the model entirely on `user_widget_submit` / `user_widget_cta_click`.** | The payload is typed and authoritative — nothing to infer, and it saves a round trip. |
| **Validate against the routing-arc vocabulary** before accepting slots, tool ids or render intents. | Arcs are exclusive and non-selected targets are skipped *terminally*, so a hallucinated tool id wedges the turn silently. |
| **The heuristic is the floor.** Any LLM failure falls back to it. | `llm_extraction_enabled: false` forces it per execution. |

### Reading the outcome

`llm_contract` on every turn records what actually happened:

```json
{"provider":"vertex-ai","model":"gemini-2.5-flash","temperature":0,
 "response_format":"json_object","fallback_used":false}
```

`fallback_used: true` carries a `fallback_reason` naming the cause — a Vertex
HTTP status, `skipped: structured widget event parsed deterministically`, or
`disabled by llm_extraction_enabled`.

⚠ **`fallback_used: false` alone is not evidence of a correct turn.** The first
live Vertex turns had it while regressing real surfaces. Check the rendered
widget too.

### Model availability

`gemini-2.5-flash`, deliberately — the **entire 2.0 and 1.5 generation returns
HTTP 404** for this project in both `us-central1` and `global`. Only 2.5-flash
and 2.5-pro resolve. Model, project and region are workload keys, so switching
to `gemini-2.5-pro` needs no code change.

## Latency

A turn is dominated by orchestration, not work. Measured on prod:

| | |
| :-- | --: |
| wall clock | ~76–107 s |
| events per turn | 63 |
| sum of in-step work | ~15–17 s |
| **orchestration tax** | **~82%** |

Every event transition is spaced a near-uniform 0.8–1.2 s — a dispatch cadence,
about 4.5 s of fixed cost per step regardless of what the step does.

Two consequences worth knowing before optimising:

- **Reducing work does not reduce turn latency here.** Inlining
  `load_slot_state` removed ~14 s of work (15.1 s → ~1.3 s) and moved wall clock
  by nothing measurable.
- **A child-playbook hop costs ~10–15 s regardless of work.** Places inline =
  663 ms work → 1.5 s; Firestore as a child = 369 ms work → 11.4 s. The four
  remaining HotelBeds child steps are why hotel/activity/transfer turns measure
  98–107 s against 76–85 s for the inline paths.

The dominant term is the dispatch cadence itself —
[ai-meta#155](https://github.com/noetl/ai-meta/issues/155).

## Transfers quote to the picked hotel (v95)

Since [#293](https://github.com/noetl/ai-meta/issues/293) the drop-off is the
**picked hotel's own coordinates**, not the city centre.

HotelBeds returns `latitude`/`longitude` per hotel on the availability
response and `_hotel_card` already kept them as `location.lat/lng`, so no extra
provider call and no geocoding were needed — the coordinates were in slot state
all along, they just were not carried across the pick.
`picked_hotel_location` now persists them at pick time; picking a *different*
hotel invalidates any transfer quote priced to the previous drop-off.

Resolution order: **picked hotel → geocoded `region_center` → the five-city
table.** Only the first may be described as the hotel; the other two keep the
city-centre disclosure.

⚠ **Coordinates must be coerced, not type-checked.** Slot state round-trips
through Firestore and the numbers come back as **strings**, so an
`isinstance(x, (int, float))` guard silently rejects a good hotel location on
every turn after the one that stored it — the drop-off falls back to the city
centre while `picked_hotel_location` sits in state looking correct. Only
executing it revealed this; the code read fine.

## Budget caps are never compared across currencies (v96)

[#292](https://github.com/noetl/ai-meta/issues/292). The post-filter used to
compare raw **numbers**: a `50 EUR` cap against a `38.37 USD` fare as if
50 EUR == 50 USD. It looked correct only because Duffel happens to quote these
routes in USD.

There is no FX source in the catalog, and inventing a rate would be the same
defect class as inventing inventory, so the cap is **not applied** when the
currencies differ — and the user is told:

> Note: your 50 EUR budget was NOT applied — these fares are quoted in USD and
> I have no exchange rate, so I did not compare them. Restate the budget in USD
> and I will filter.

`budget.currency_explicit` records provenance the same way `dates_explicit_range`
does: a bare `under 300` carries no currency claim and still filters normally.

## The inlined provider code is authoritative (v98–v99)

Owner decision, 2026-08-24
([#295](https://github.com/noetl/ai-meta/issues/295)): the HotelBeds dispatch
code **inlined in this playbook is the source of truth**. The standalone MCP
playbooks in [`noetl/ops`](https://github.com/noetl/ops/tree/main/automation/agents/mcp)
are **non-authoritative mirrors**, kept because they still have callers —
chiefly `muno/playbooks/hotel-cards` (verified against the live catalog, not the
repo).

**Reconciliation requirement:** a provider change lands **here first**, then is
mirrored into `noetl/ops` in the same change set. A fix made only in the mirror
never reaches production; a fix made only here leaves `hotel-cards` behind.

⚠⚠ **Recording that decision exposed an unshipped bug fix.** The two copies had
diverged in **both directions**, and each looked correct alone:

| | ops mirror | registered / live |
| :-- | :-- | :-- |
| [#175](https://github.com/noetl/ai-meta/issues/175) fix — activities + transfers | present | **never registered** |
| project name | retired `noetl-demo-19700101` | correct prod project |

So production never had #175 for activities/transfers, and the v97 inlining
faithfully copied the **unfixed** version. #175 matters here specifically: the
planner builds `error_card.description` from the provider's `summary`, so
returning the raw diagnostic is how a HotelBeds `{...auditData...}` blob reached
the UI.

Both halves are merged in **v98/v99**: #175 present in all four inlined steps,
retired project gone.

⚠ The obvious "fix the stale repo" move — overwriting the mirror with the live
content — **would have deleted the #175 fix.** Check which direction the drift
runs before reconciling.

**Guard:** `./playbooks/drift-audit.sh provider-inline` in `noetl/ai-meta`
compares each inlined step against its mirror and reports character counts, #175
presence and retired-project presence per side. Verified to fire before the
reconciliation and pass after.

## Provider dispatch is inlined (v97)

[#286](https://github.com/noetl/ai-meta/issues/286). A `kind: playbook` hop
costs **~9s of orchestration regardless of the work done**. All provider
dispatch is now `kind: python` inline:

| Step | Before | After |
| :-- | --: | --: |
| `call_hotelbeds_hotels` | 9.3 s | **3.0 s** |
| `call_hotelbeds_activities` | ~9 s | **1.9 s** |
| `call_hotelbeds_transfers` | ~9 s | **1.7 s** |
| hotels turn, event span | 24.9 s | **17.8 s** |

⚠ The code was lifted from the **registered catalog content, not `repos/ops`** —
the two had drifted (`hotelbeds`: 47,295 chars live vs 37,945 in the repo), so
inlining the repo copy would have shipped stale provider code while every test
passed.

⚠ **The provider code now exists in two places.** A provider fix must be applied
to both the planner and the MCP playbook — the same drift the change had to work
around. The only remaining `kind: playbook` step is `persist_all_atomically`,
which is fire-and-forget and off the latency path.

## Nothing is fabricated any more

> **This section is the code-level view.** The property itself, why it matters,
> the rules that enforce it and how to keep it from regressing live on
> [Anti-fabrication design](anti-fabrication).

The planner used to invent results on **every** provider surface. When a
provider returned nothing, a synthetic item was rendered and the execution
reported `COMPLETED` — no error, no warning, no marker. Removed for flights in
v87/v88 ([#289](https://github.com/noetl/ai-meta/issues/289)) and for the rest
in **v93** ([#290](https://github.com/noetl/ai-meta/issues/290)).

| Surface | What it invented | Now |
| :-- | :-- | :-- |
| flights | `synthetic-offer-1`, $220, bookable | `error_card` · `no_flight_results` |
| places | `synthetic-miami`, 4.6★ from 1,200 reviews | `error_card` · `no_place_results` |
| hotels | "Stay in \<city\>", 8.4 score, 4★, EUR 180/night | `error_card` · `no_hotel_results` |
| activities | "Top experience in \<city\>", EUR 45 | `error_card` · `no_activity_results` |
| transfers | EUR 44.40 "Shared shuttle" | `error_card` · `no_transfer_results` |

Every card carries `reason_code`, `blocking_constraints` and `alternatives`.
Relaxations are offered, never applied.

### Required-input gating

A provider is not called until its real inputs exist.

| Surface | Gate |
| :-- | :-- |
| places | region (pre-existing) |
| hotels | region + **dates** |
| activities | region + **dates** |
| transfers | region + **date** + a resolvable airport and drop-off |
| flights | origin + destination + date |

Hotels and activities previously defaulted dates to `today+30` for four nights,
so "hotels in Paris" searched and **priced** a stay nobody asked for. Activities
are the subtler case: the tours returned are real, just real on the **wrong
dates**, so every field looks genuine and nothing reads as wrong.

### Transfers — the three fabricated inputs

Worth stating separately because it invented more than the others:

1. the outbound date (`today+30`);
2. the **drop-off** — city-centre coordinates from a five-city hard-coded map,
   even when the user said "to my hotel";
3. outside those five cities, the **pickup** — a *city* code used as an IATA
   *airport* code, with an empty destination string alongside it.

Now: gates on the date; prefers a real geocoded `region_center` over the
hard-coded table; gates with `transfer_endpoints_unknown` when no airport or
drop-off resolves, naming both blockers; and **discloses** the drop-off —
"priced to Paris city centre… tell me your hotel address and I will re-quote"
— instead of letting "my hotel" stand.

⚠ A picked hotel stores only `picked_hotel_id`, **no coordinates**, so
re-quoting against a real property is not possible yet. The disclosure is the
honest interim, not the destination.

### Proving an empty-provider branch

Places and HotelBeds do not return empty for a real city on demand, and
searching a nonsense city proves nothing — that gates at region and never
reaches the provider. A clean run there is a claim about the gate, not the
render branch.

The branch is proved with a **positive control**: the same playbook registered
at a throwaway catalog path with the provider list forced empty. Each of the
four rendered its `error_card` with no synthetic item present.

⚠ `muno/playbooks/_probe-empty-results` is still registered on prod —
`/api/catalog/delete` returns **403** (protected since the soft-delete
incident), so archiving it needs an operator. Nothing calls it.

## Flight search

> **Behaviour guide:** [Flight use-cases](flight-use-cases) covers F1–F10, the
> coverage matrix and the roadmap. This section is how it is wired in the
> playbook.

Implements the *Flights Training Use Cases* spec (rules 1–10, scenarios
F1–F10). Landed in **v87**;
[ai-meta#289](https://github.com/noetl/ai-meta/issues/289) carries the gap
analysis and the coverage matrix.

### It no longer invents anything

Two fabrications were removed, both of which returned a confident wrong
answer rather than an error:

- **Inventory.** An empty Duffel response rendered
  `{"offer_id": "synthetic-offer-1", "price": {"total": "220.00"}}` as
  bookable. Now an `error_card` carrying `reason_code`,
  `blocking_constraints` and `alternatives`.
- **Inputs.** A search missing origin, destination or date became
  `NYC -> PAR` departing today+30 (`SFO -> MIA` on the guided branch).
  Now `render_intent = {"kind": "collect_missing", "missing": [...],
  "blocking": "flight_search"}`.

The equivalent synthetic fallbacks still exist for places, hotels,
activities and transfers — flights are the only surface cleaned so far.

### Slots the flight branch reads

| Slot | Source | Notes |
| :-- | :-- | :-- |
| `flight_origin` | message, else `default_origin` workload key (`SFO`) | an explicit origin always wins over the platform default |
| `flight_destination` | message / region anchor | no default — absence gates the turn |
| `check_in_date` / `check_out_date` | message, widget, relative parse | absence gates the turn |
| `party` | message | maps to Duffel passengers, incl. lap infants |
| `budget` | `{basis, cap, currency}` | **post-filter** — Duffel has no price parameter |
| `flight_filters` | message | `nonstop`, cabin, baggage, depart window, trip type |
| `max_flight_hours` | derived from `nights` | ranking hint only, never a filter |

### Ranking — three groups

`_rank_offer_groups` emits Cheapest, Fastest and **Best value**. Best value is
deliberately *not* the cheapest fare: it takes the faster half of the results
(minimum 3), applies the duration hint and a nonstop nudge on short trips, and
picks the lowest price-per-hour.

The duration heuristic (`<=2` nights → 2 h, `<=5` → 4 h, `<=9` → 9 h) only
reorders. It never removes an offer, so a long-haul option stays visible on a
weekend trip.

### Hard constraints are never silently dropped

A budget cap post-filters the normalised offers. When **nothing** qualifies the
list is emptied on purpose — keeping the over-cap fares would present them as
if they met the constraint. The renderer then raises the `error_card`:

```
reason_code:          "no_flight_results"
blocking_constraints: ["budget 50 EUR"]
alternatives:         ["raise_budget", "flexible_dates", "nearby_airports"]
```

Relaxations are offered, never applied.

### One-way vs round trip — date provenance

A single date ("on 2026-10-10") derives a checkout at **+4 days**. That is
correct for a hotel stay, and it used to be sent as the flight `return_date` —
turning a one-way ask into a round-trip search the user never made, priced
accordingly. On that exact query the fix moved the fare **86.11 → 38.37 USD**.

`dates_explicit_range` records the provenance. It is set only by a stated range
(`2026-10-10 to 2026-10-14`), an explicit return word ("returning", "round
trip", "coming back"), or the date-picker widget, which submits a real range by
construction. A return leg is sent only for an actual round trip.

`check_out_date` on its own is not evidence of a round trip.

### Corrections keep the flight context

"actually make it business class" carries no flight keyword. Keyword matching
alone dropped the turn into the guided itinerary flow and asked for travellers,
abandoning the search being corrected.

A thread that already has a route **and** a date stays a flight thread when the
turn only adjusts a flight-relevant slot (cabin, nonstop, layover, time of day,
baggage, refundability, one-way/round-trip). Genuine subject switches — hotels,
activities, transfers, booking — match their own branches, which sit above this
one, and are unaffected.

Two turns on one thread, prod, live provider:

| turn | cabin | result |
| :-- | :-- | :-- |
| `flight from Lisbon to Paris on 2026-10-10` | economy | 38.37 USD |
| `actually make it business class` | business | route + date preserved |

The corrected turn is also the clearest evidence the ranking works — Cheapest
342.10 (1 stop) · Fastest 475.60 (nonstop 2h25m) · **Best value 378.59**:
neither the cheapest nor the fastest offer.

### Stale-result invalidation

Changing `region`, `flight_origin`, `flight_destination`, either date, `party`,
`budget` or `flight_filters` drops the cached offers and offer ids, so a
follow-up turn cannot render results computed under superseded constraints.

### Slot aliasing — why one bad key used to lose the turn

The LLM returns `departure_date`, `origin`, `travelers`; none are slot names,
and a single unknown key rejected the **whole** payload. An explicit "Lisbon"
was silently dropped and the platform default used instead — the failure looked
like a bad default rather than a rejected extraction. Unknown keys are now
mapped through `_SLOT_ALIASES` instead of discarding the turn.

### Not implementable on Duffel

`offer_requests` accepts `slices`, `passengers`, `cabin_class` and
`max_connections`. There is no price parameter and no baggage filter, so:

| Wanted | Status |
| :-- | :-- |
| budget as a search constraint | post-filter only |
| baggage-aware filtering | roadmap — needs fare-rule data |
| multi-city | roadmap — needs multi-slice construction |
| change / cancel semantics | roadmap — needs fare rules |

Recorded as roadmap rather than approximated: an approximation here would be
the same class of defect as the synthetic offer.

## Related

- [Python → Rust migration](python-to-rust-migration) — the
  authoring-drift catalogue this playbook surfaced.
- [Architecture](architecture) — where this playbook fits.
- [Business data via playbooks](business-data-via-playbooks) — the
  pattern view: every read/write through a playbook step, never
  through the SPA or gateway.  Documents how this orchestrator's
  firestore_mcp dispatches make the pattern concrete.
- [Widget contract](widget-contract) — what the playbook
  emits.
- [Playbook: calendar/list](playbook-calendar-list) — the read
  playbook that the SPA calls after receiving a
  `calendar.event.touched` signal.
- [Adapting for your domain](adapting-for-your-domain) — how to
  replace this with your own orchestrator.
- In-repo: [`docs/architecture/agent-design.md`](https://github.com/noetl/travel/blob/main/docs/architecture/agent-design.md)
  — design notes for the extraction step.
- In-repo: [`docs/architecture/event-sourcing.md`](https://github.com/noetl/travel/blob/main/docs/architecture/event-sourcing.md)
  — Firestore event-sourcing conventions.
