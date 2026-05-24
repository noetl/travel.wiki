# Playbook: itinerary-planner

The orchestrator playbook that runs once per user message in the
travel SPA. It is the worked example of "how a domain SPA's
business logic is one YAML file."

Source:
[`playbooks/itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml)
(~1500 lines).

## What it does

Given a user message in a chat thread, the playbook:

1. Loads current trip-planning state (slots: destination, dates,
   travelers, etc.) from Firestore.
2. Asks an LLM to extract slot updates from the user input and
   decide which tools (if any) to call (Google Places, Duffel,
   Amadeus, etc.).
3. Calls the tools through their MCP playbooks.
4. Normalizes responses into the slot state and persists the
   update.
5. Renders the result as one or more widget envelopes back to
   the SPA.
6. Persists associated calendar events when the user commits to
   bookings.

The entire flow runs in seconds end-to-end under normal cluster
load.

## Workflow steps (in order)

The playbook has 16+ steps. The full list with what each tool
does:

| Step | Tool | Notes |
|---|---|---|
| `normalize_input` | `python` | Validates and normalizes the incoming user-message payload. |
| `append_input_event` | `agent` → `mcp/firestore.append_event` | Persists the user message as an event in the chat thread. |
| `load_slot_state` | `agent` → `mcp/firestore.get_doc` | Reads `chat_threads/<id>/slot_state/current` projection. |
| `extract_turn` | `python` | LLM JSON-mode extraction. Decides slot updates, tool requests, and what to render. |
| `persist_slot_state` | `agent` → `mcp/firestore.set_doc` | Writes the merged slot state back. |
| `append_slot_update_event` | `agent` → `mcp/firestore.append_event` | Audit trail of slot deltas. |
| `append_tool_call_event` | `agent` → `mcp/firestore.append_event` | Records the tool call about to be made. |
| `call_google_places` / `call_duffel_offers` / `call_amadeus_hotels` / `call_duffel_create_order` | `agent` → `mcp/<provider>` | Exactly one fires per turn, based on `extract_turn`'s decision. |
| `normalize_tool_response` | `python` | Coerces provider-specific responses into the shared internal shape. |
| `persist_tool_slot_state` | `agent` → `mcp/firestore.set_doc` | Updates slot state with tool result snapshots. |
| `persist_api_call` | `agent` → `mcp/firestore.append_event` | Records the API call for audit and replay. |
| `append_tool_response_event` | `agent` → `mcp/firestore.append_event` | Records the structured tool response. |
| `render_widget_chat` | `python` | Builds the widget envelope(s) to send to the SPA. |
| `append_widget_event` | `agent` → `mcp/firestore.append_event` | Persists each widget envelope so the SPA can resume from history. |
| `persist_calendar_event_*` | `agent` → `mcp/firestore.set_doc` | When a booking is committed, fan out one calendar entry per booking item. |
| `final_result` | `python` | Composes the final result the SPA gets in the GraphQL `executePlaybook` response. |

The shape "one step = one tool call = one event" is the contract
the [Ephemeral Blueprints architecture](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
describes. Every step is independently replayable from the event
log.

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
  ai_provider: "openai"                 # openai / anthropic
  flight_provider: "duffel"             # duffel / amadeus
  amadeus_env: "test"
  duffel_env: "test"
```

The SPA fills these in when it calls `executePlaybook` from
[`noetlClient.ts`](https://github.com/noetl/travel/blob/main/src/api/noetlClient.ts).

Credentials live in the NoETL keychain, not in the workload:

- `keychain.openai_token.api_key`
- `keychain.anthropic_token.api_key`
- `db_credential: pg_auth`
- `nats_credential: nats_credential`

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

The playbook does not import Duffel or Amadeus directly. It
calls `tool: agent, framework: noetl, entrypoint: automation/agents/mcp/duffel`
(and similar). Each provider is a separate playbook in the
catalog under
[`automation/agents/mcp/`](https://github.com/noetl/ops/tree/main/automation/agents)
in `noetl/ops`. Adding a new provider is adding one MCP
playbook plus a new `call_<provider>` step here.

### Slot state as projection

The playbook builds slot state by replaying the events in the
thread. The `load_slot_state` step reads the projection;
`persist_slot_state` writes it. The projection is rebuildable
from the event log; it is a cache, not the source of truth.

### Render decision in the playbook

`render_widget_chat` is `tool: python`. The python code reads
the extracted intent and the latest slot state and constructs
the widget envelope. The SPA never decides what to render;
the playbook does.

## Performance notes

A single run takes seconds, not milliseconds, because each step
is a NATS round-trip + Postgres event writes through the worker
pool. The platform overhead per step is ~100–600ms depending on
nested-playbook depth.

Under cluster contention (multiple concurrent threads on a
small worker pool), the duration can grow significantly. The
mitigations available:

- Bump `worker.autoscaling.minReplicas` in the Helm release
  (already at 3 in the demo cluster).
- Tune KEDA's `lagThreshold` and `cooldownPeriod` to react to
  bursts faster (the chart-templated `ScaledObject`).
- At the playbook level, collapse trivial `tool: agent` steps
  (e.g. multiple `append_*_event` calls) into a single MCP call
  that batches the writes. The pattern is the same one
  [`auth0_login_optimized.yaml`](https://github.com/noetl/e2e/blob/main/fixtures/playbooks/api_integration/auth0/auth0_login_optimized.yaml)
  uses for the auth flow.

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

## Related

- [Architecture](architecture) — where this playbook fits.
- [Widget contract](widget-contract) — what the playbook
  emits.
- [Adapting for your domain](adapting-for-your-domain) — how to
  replace this with your own orchestrator.
- In-repo: [`docs/architecture/agent-design.md`](https://github.com/noetl/travel/blob/main/docs/architecture/agent-design.md)
  — design notes for the extraction step.
- In-repo: [`docs/architecture/event-sourcing.md`](https://github.com/noetl/travel/blob/main/docs/architecture/event-sourcing.md)
  — Firestore event-sourcing conventions.
