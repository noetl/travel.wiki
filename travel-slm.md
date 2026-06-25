# Travel-domain SLM — replace OpenAI in the itinerary-planner

**Status:** Phase 0 (design / RFC). No model trained, no infra stood up, planner unchanged.

This page tracks the initiative to replace the two OpenAI calls in the
Muno itinerary-planner with a **local, travel-domain Small Language
Model (SLM)**. Full design lives in the repo RFC:
[`docs/rfc/travel-slm.md`](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm.md).

- **Umbrella issue:** [noetl/travel#63](https://github.com/noetl/travel/issues/63) (`epic` / `slm` / `ml`) · children #64–#68 (one per phase)
- **Related:** [Python → Rust migration](python-to-rust-migration) ·
  noetl/ai-meta#137 (provider auth) · noetl/ai-meta#130 / #136 (per-hop latency)

## Why

The planner is designed around two OpenAI passes. A domain SLM replaces
them to **cut cost**, **remove the external dependency + secret from the
critical path**, **own the latency budget in-cluster**, and **specialize**
on the narrow travel intent→tool→widget task. It is a **swap, not a
rewrite**: the SLM emits byte-compatible JSON for the two contracts below.

## The two OpenAI roles the SLM replaces

| Pass | Model today | In → Out |
|---|---|---|
| `extract_turn` | `gpt-4o`, JSON mode, temp 0 | (user event, slot_state, thread) → `{slot_updates, tool_requests, render_intent}` |
| `render_widget_chat` | `gpt-4o-mini` | (slot_state, extraction, tool_summary, render_intent) → `{bot_message, widgets[]}` |

The exact I/O contract (tool catalog, argument keys, slot-state schema,
`render_intent` enum, the 24 widget types and their selection rules) is
specified in the RFC §2, derived from `playbooks/agent/system_prompt_extraction.md`,
`playbooks/agent/system_prompt_chat.md`, the `widget-contract/*.schema.json`
set, and the deterministic Python reference in `itinerary-planner.yaml`.

> **Useful fact for the dataset plan:** the current planner branch runs a
> deterministic Python implementation of both contracts (the step marks
> `llm_contract.fallback_used: true`). That gives the SLM project a working
> reference baseline **and** a free second labeling oracle alongside the
> OpenAI teacher.

## Recommended approach (from the RFC)

- **Model:** hybrid — a fine-tuned small instruct model (~0.5–3B; default
  Qwen2.5-1.5B / Llama-3.2-1B to confirm after a Phase-1 baseline) **plus
  grammar-guided decoding** so output is always schema-valid and tool/widget
  fields are always in-enum. A deterministic post-processor fills mechanical
  fields (geo coords, `duffel_env: test`, CTA ids) and is the safety fallback.
- **Serving:** mirror the MCP-provider pattern — an **in-cluster inference
  service over HTTP**, called from a new `automation/agents/mcp/travel-slm`
  playbook, so it slots into the catalog like another provider. (Worker-
  embedded model is a fallback only if the HTTP hop proves to be the
  bottleneck.)
- **Integration:** the planner calls the SLM playbook **behind a flag**
  (`extraction_engine` / `render_engine` ∈ `openai|slm|deterministic`, plus
  `slm_shadow`) so we A/B and shadow-eval before any cutover. Routing arcs
  and widget contracts stay unchanged.

## Phases (each is a child issue)

| Phase | What | Touches prod? |
|---|---|---|
| 0 — RFC | This design + contract + decisions | No |
| 1 — Dataset + baseline | Teacher-bootstrap dataset (OpenAI + deterministic oracle), eval harness, measure ceiling/floor/baseline | No |
| 2 — Train / fine-tune | LoRA/QLoRA chosen model + grammar decoding; hit offline targets | No |
| 3 — Serve + integrate | In-cluster inference service + `mcp/travel-slm` playbook + planner flags; kind-validate | Flagged, default OpenAI |
| 4 — Shadow-eval | `slm_shadow: true` vs OpenAI; match-rate + latency + widget-validity | Shadow only |
| 5 — Gated cutover | Flip engine flags per-pass on metric bar; instant rollback | Gated |

## Success metrics (vs OpenAI baseline)

Tool-selection match ≥ 98% · argument fidelity ≥ 95% (100% schema-valid) ·
slot-update correctness ≥ 95% · render-intent match ≥ 98% · widget-type
selection ≥ 98% · **widget-schema validity 100%** (grammar-enforced) ·
latency p50/p95 ≤ OpenAI · end-to-end turn equivalence ≥ 95%.

## Decisions needed to start Phase 1

Model size/family · CPU vs GPU serving · fine-tune vs prompt-small-instruct ·
one model two roles vs two models · teacher token budget + seed-corpus size ·
cutover aggressiveness · serving stack (vLLM/TGI vs llama.cpp/Ollama) ·
event-log replay access for the dataset. See RFC §10.

## Related

- [Playbook: itinerary-planner](playbook-itinerary-planner)
- [Widget contract](widget-contract)
- [Python → Rust migration](python-to-rust-migration)
- RFC: [`docs/rfc/travel-slm.md`](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm.md)
