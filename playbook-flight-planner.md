# Playbook: flight-planner

A flight-focused planner registered at catalog path
`muno/playbooks/flight-planner`. It is **not** a fork of the live
[itinerary-planner](playbook-itinerary-planner) — that lineage keeps its own
path and continues to serve the full itinerary flow.

Source:
[`playbooks/flight-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/flight-planner.yaml)
(~1600 lines).

## Provenance — why this playbook exists

It is a restore of `muno/playbooks/itinerary-planner` **version 41** from the
catalog, renamed. v41 is the flight-centric ancestor of the current planner:
it predates the HotelBeds migration and routed hotels through Amadeus.

The rename is what makes the restore safe. Live is **v67**, so registering v41
to the same path would have regressed the planner by 26 versions — losing
HotelBeds hotels, activities, transfers, bookable hotels, and the single-step
persistence. As a new path it coexists.

| | v41 (this playbook's base) | v67 (live itinerary-planner) |
|---|---|---|
| lines | 1,089 | 4,789 |
| hotels via | `mcp/amadeus.search_hotels` | `mcp/hotelbeds.*` |
| tool branches | places, duffel-offers, amadeus-hotels, duffel-order | + hotels, hotel-book, activities, transfers, skip |
| persistence | 4 separate Firestore steps | one `persist_all_atomically` |

## What it does

One chat-thread event per invocation, event-sourced in Firestore, the same
shape as the itinerary planner:

1. Load the slot projection from `chat_threads/<id>/slot_state/current`.
2. Extract slot updates + at most one tool request + a render intent.
3. Dispatch the one provider branch that matched.
4. Normalize the response into slot state.
5. Render one widget envelope, persist the turn, return to the caller.

Scope is destinations (Google Places) and flights (Duffel test env) through
order creation. **Hotels are deliberately absent** — see below.

## Workflow steps

| Step | Tool | Notes |
|---|---|---|
| `start` | `noop` | Entry step the Rust runtime requires; routes to `normalize_input`. |
| `normalize_input` | `python` | Normalizes the caller payload, generates a thread id when absent. |
| `load_slot_state` | `playbook` → `mcp/firestore.get_doc` | Blocking (`return_result`), so `load_slot_state.data` carries the real projection. |
| `extract_turn` | `python` | Decides slot updates, `first_tool`, and the render intent. |
| `persist_turn_docs_atomically` | `playbook` → `mcp/firestore` | Fire-and-forget write. |
| `append_turn_events_atomically` | `playbook` → `mcp/firestore` | Fire-and-forget write; branches on `first_tool`. |
| `call_google_places` / `call_duffel_offers` / `call_duffel_create_order` | `playbook` → `mcp/<provider>` | Exactly one fires, or `skip_tool_dispatch` on a no-tool turn. |
| `skip_tool_dispatch` | `noop` | Carries the no-tool branch into `normalize_tool_response`. Load-bearing — see below. |
| `normalize_tool_response` | `python` | Single convergence point; folds whichever branch ran into slot state. |
| `render_widget_chat` | `python` | Emits the widget envelope + bot text. |
| `persist_render_docs_atomically` | `playbook` → `mcp/firestore` | Conditional: `when: post_docs \| length > 0`. |
| `append_render_events_atomically` | `playbook` → `mcp/firestore` | Persists the render events. |
| `final_result` | `python` | Returns the execution-level result; optional gateway callback. |

## Porting v41 to the current runtime

v41 **registered** without complaint and then failed to execute. Registration
does not fully validate a playbook — the runtime parses it again at
`/api/execute`. Four changes were needed, each surfaced by running it:

1. **`kind: agent` is no longer a ToolKind.** v41 used
   `kind: agent` + `framework: noetl` + `entrypoint: <path>`; the runtime
   rejects it with `data did not match any variant of untagged enum
   ToolDefinition`. The current form is `kind: playbook` + `path:`. The four
   steps whose result is consumed downstream also need `return_result: true`
   + `result_step:` + `timeout:`, or the template receives the async-start
   envelope instead of the provider payload
   ([ai-meta#136](https://github.com/noetl/ai-meta/issues/136)).
2. **A step named `start` is required** — `422 Workflow must have a step named
   'start'`.
3. **Step results are addressed flat.** v41 read
   `extract_turn.context.first_tool`; the runtime resolves
   `extract_turn.first_tool`. The `.context.` form silently resolved to
   nothing, so every routing arc's `when` evaluated false, all four arcs were
   skipped, and the turn wedged and re-drove `normalize_input`. 19 accessors.
4. **Exclusive-arc targets are skipped terminally.** `render_widget_chat` was
   both an arc of the tool-dispatch branch and the convergence point after
   `normalize_tool_response`. On a tool-dispatch turn it was marked skipped at
   the branch and could never be entered afterwards. `skip_tool_dispatch`
   exists to keep `normalize_tool_response` the single convergence point — the
   live planner carries the same noop for the same reason.

## Project references — per reference, not wholesale

Two different projects are in play and the split is not uniform:

| Reference | Project | Why |
|---|---|---|
| `gcp_project` (Firestore + Places) | `noetl-demo-19700101` | `shastaratech-noetl-prod` does not have the firestore, places or aiplatform APIs at all. This key also selects *which Firestore database holds the thread data*, so repointing splits the data rather than moving it. |
| `openai_secret_path` / `anthropic_secret_path` | `projects/1014428265962/...` (= the same old project, named by **number**) | Declared but **inert** — this playbook has no LLM call. Both projects 403 for the worker GSA; irrelevant here since nothing reads them. |

⚠ The two secret paths name the project by **number**, so a search for the
project *ID* does not find them.

## Known issue — extraction silently falls back

> ⚠ **This playbook did not move to Vertex.** The itinerary planner's LLM pass
> was swapped to Vertex AI Gemini in v71+ and no longer needs an API key;
> `flight-planner` is still the restored v41 lineage, which has **no LLM call at
> all** — its extraction is purely heuristic. The keychain note below describes
> the secret aliases it still declares.


The worker cannot currently read either LLM keychain alias:
`secretmanager.versions.access` is denied on **both** projects. The worker
logs a WARN, leaves the alias undefined, and extraction degrades to the
heuristic parser — while the execution still reports
`playbook.completed COMPLETED`. The only in-band signal is
`llm_contract.fallback_used: true` in the turn result.

⚠ **Historical note.** This once affected the live itinerary-planner too, and
[ai-meta#268](https://github.com/noetl/ai-meta/issues/268) tracked it. That is
now **closed**: the planner's extraction moved to Vertex AI Gemini, which
authenticates with Workload Identity and needs no secret at all. Only this
playbook still declares the OpenAI/Anthropic aliases, and since it has no LLM
call they are inert — the fallback described above is its *only* path, not a
degradation.

## Why the Amadeus branch was deleted

v41's `call_amadeus_hotels` targeted a provider whose developer API is gone.
The branch was removed rather than left in place: a branch that still dispatches
and reports success is the silent-failure mode recorded in
[ai-meta#234](https://github.com/noetl/ai-meta/issues/234), where four MCP
providers sat broken in production while every execution reported COMPLETED.

Two render-side remnants (`picked_hotel`, the `show_hotels` render branch)
cannot be reached from this playbook and are **labelled in place** rather than
deleted, so a replayed historical thread still renders.

Hotels belong to the [itinerary-planner](playbook-itinerary-planner) and to
[hotel-cards](playbook-hotel-cards), both on HotelBeds.

## Validating a change

Kind first, per
[deployment-validation](https://github.com/noetl/ai-meta/blob/main/agents/rules/deployment-validation.md):

```bash
# register (no port-forward: a bound local port can route elsewhere)
POD=$(kubectl --context kind-noetl -n noetl get pods -o name | grep server | head -1 | cut -d/ -f2)
kubectl --context kind-noetl -n noetl exec "$POD" -c noetl-server -- \
  wget -qO- --header='Content-Type: application/json' \
  --post-file=/tmp/reg.json http://127.0.0.1:8082/api/catalog/register
```

Then execute and read the **events**, not the status — `COMPLETED` does not
mean succeeded:

```bash
GET /api/ehdb/executions/<id>/events?limit=300
```

A healthy turn shows `step.enter` for the full path and ends at
`playbook.completed`. Kind has no Workload Identity, so provider calls fail
there; the credential-backed path is validated on prod.

## Related

- [Flight use-cases](flight-use-cases) — F1–F10 behaviour. ⚠ Implemented in the
  **itinerary-planner** (v93), which is the playbook the SPA calls; this
  standalone lineage does not carry it.
- [Anti-fabrication design](anti-fabrication) — the synthetic-offer fallback was
  removed here too (v4).
- [Playbook: itinerary-planner](playbook-itinerary-planner) — the live planner.
- [Playbook: hotel-cards](playbook-hotel-cards) — HotelBeds card search.
- [Python → Rust migration](python-to-rust-migration) — the runtime contract
  changes this restore ran into.
- [Widget contract](widget-contract).
