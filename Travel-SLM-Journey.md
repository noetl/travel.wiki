# Travel SLM — track record (what we built and what we learned)

This page is the chronological record of the travel-domain Small
Language Model (SLM) effort: the goal, the decisions, the dead ends, the
numbers, and the honest current verdict. It is the companion to the
step-by-step [Training the Travel SLM](Training-the-Travel-SLM) guide —
read this page for *why* and *what happened*, that page for *how to do it*.

For the original design, see the RFC
[`docs/rfc/travel-slm.md`](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm.md)
and the design-stage [Travel-domain SLM](travel-slm) page.

- **Umbrella issue:** [noetl/travel#63](https://github.com/noetl/travel/issues/63) (`epic`/`slm`/`ml`)
- **Platform umbrella (this is the reference impl):** [noetl/ai-meta#139](https://github.com/noetl/ai-meta/issues/139)
- **Phase tracking:** dataset+baseline [#64](https://github.com/noetl/travel/issues/64) · train/fine-tune [#65](https://github.com/noetl/travel/issues/65) · serve [#66](https://github.com/noetl/travel/issues/66) · shadow [#67](https://github.com/noetl/travel/issues/67) · cutover [#68](https://github.com/noetl/travel/issues/68)

## Status at a glance

| | |
| :-- | :-- |
| Pipeline (dataset → finetune → eval → package, with G3 registry lineage) | **Validated end-to-end** — offline CPU stub + real local LoRA |
| First real fine-tune (Apple-Silicon MLX, Qwen2.5-1.5B LoRA) | **Done** — holds 100% schema validity |
| Per-field accuracy vs the deterministic floor | **Not beaten yet** (tool 0.56 / intent 0.56 / widget_type 0.38) |
| Muno-ready (can replace the OpenAI/Gemini path) | **No** — blocked on training data volume (58 examples) |
| Next lever | event-log replay to ~1000 turns, richer render conditioning, true grammar-constrained decode |

Nothing here touched prod. The planner still runs the deterministic
path; no GKE, IAM, secret, or flag change shipped.

## What prod actually runs (2026-06-28 investigation)

Two earlier sessions disagreed about whether the live planner calls
gpt-4o. Settled here, read-only, against prod
(`gke_noetl-demo-19700101`):

**The user-facing planner is 100% deterministic. It never calls
OpenAI, Vertex, or any LLM. The `gpt-4o` / `gpt-4o-mini` fields are
vestigial.**

Evidence, from the registered playbook
[`playbooks/itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml)
(prod catalog v51 `657533161378677602` and v53 `658884549467702124`):

- `extract_turn` (step at line ~180) and `render_widget_chat` (line
  ~1452) are both `tool.kind: python` with an inline `code:` block.
  Grepping those two code blocks for `requests` / `urllib` / `http` /
  `openai` / `anthropic` / `completion` / `chat.` / `api_key` returns
  **zero** network or LLM calls. Every tool decision comes from the
  `if/elif` regex + dict logic (`_city_hint`, `_resolve_place`,
  `tool_requests.append(...)`).
- The only tool kinds in the whole playbook are `python` (compute) and
  `playbook` (MCP dispatch to duffel / hotelbeds / google-places /
  firestore). There is no `kind: openai`, `kind: http`, or LLM step
  anywhere.
- `llm_contract.fallback_used: true` (line ~751) is a **hardcoded
  literal**, set unconditionally. It does not mean "called the LLM and
  fell back" — it means the deterministic path served the turn. The
  oracle always serves; there is no LLM call to fall back from. The
  `provider: openai` / `model: gpt-4o` siblings are static metadata
  attached to the oracle's output event.
- The keychain still resolves `openai_token` (a GCS secret read), and
  the resolved `openai_api_key` is passed into `extract_turn`'s inputs —
  but the code never reads it. Resolving the secret is not calling
  OpenAI.

Real prod execution `329443046267559936` ("Plan a weekend in Rome",
2026-06-28T02:09, catalog v53, COMPLETED) confirms it three ways:

1. **Latency.** `extract_turn` ran in **68 ms** (command.started
   02:09:26.296 → call.done 02:09:26.365); `render_widget_chat` in
   **62 ms**. A real gpt-4o JSON-mode round-trip is 1–5+ seconds. 68 ms
   is local Python.
2. **The recorded contract.** `extract_turn`'s result carries
   `"llm_contract": {"fallback_used": true, "model": "gpt-4o", ...}` —
   the hardcoded blob, not a call record.
3. **The oracle's blind spot.** The turn returned
   `render_intent: {"kind":"collect_missing","missing":["region","dates","party"]}`.
   The oracle's `_city_hint` map has no `"rome"` entry (only miami /
   paris / boston / nyc / london / sf / la), so it could not resolve
   Rome and asked for the region. A real gpt-4o call would have
   extracted Rome trivially. The oracle's failure to recognize Rome
   *is* the proof that the oracle — not an LLM — served the turn.

### Reconciling the "real gpt-4o dispatch" observation

The "turn shadow on in prod" session reported the live side making
"real gpt-4o dispatches." That was a misread. In the shadow step
(`shadow_slm_compare`, line ~2113) the **live** inputs are
`extract_turn.json_str`, `render_widget_chat.widgets`, and
`render_widget_chat.bot_message` — the oracle's own output. The only
network call in that step (`urllib.request`) goes to the SLM
`endpoint`, never to OpenAI. The session most likely read the static
`model: gpt-4o` in the `llm_contract` event, the GCS secret resolution
in logs, or the genuine MCP tool dispatches (duffel / google-places —
which *are* real external calls, just not OpenAI) as an OpenAI call.

### Implication for the SLM

The SLM's real comparison target is the **deterministic oracle**, not
gpt-4o — there is no gpt-4o in the live path to replace. The eval
already scores per-field exact match against the oracle, so the
measurement is pointed at the right baseline. The "replace the OpenAI
path" framing below is aspirational (the contract the planner was
*designed* around); the wired prod behavior is the oracle.

## Why a domain SLM

The Muno itinerary-planner was **designed** around two LLM passes
(below). In the wired prod playbook those passes run as the
deterministic oracle, not gpt-4o (see the investigation above) — so
the SLM specializes the same two contracts and is measured against the
oracle floor.

| Pass | Designed model | Wired in prod | In → Out |
| :-- | :-- | :-- | :-- |
| `extract_turn` | `gpt-4o`, JSON mode, temp 0 | deterministic oracle (`fallback_used: true`) | (user event, slot_state, thread) → `{slot_updates, tool_requests, render_intent}` |
| `render_widget_chat` | `gpt-4o-mini` | deterministic oracle | (slot_state, extraction, tool_summary, render_intent) → `{bot_message, widgets[]}` |

A fine-tuned, in-cluster SLM replaces those two passes to **cut cost**,
**remove the external dependency and its secret from the critical path**,
**own the latency budget in-cluster**, and **specialize** on the narrow
travel intent → tool → widget task. It is a **swap, not a rewrite**: the
SLM emits byte-compatible JSON for the same two contracts, behind engine
flags (`extraction_engine` / `render_engine` ∈ `openai|slm|deterministic`)
so we can A/B and shadow-eval before any cutover.

The exact I/O contract (4 tools, 12 render intents, 24 widget types, the
slot-state schema) is pinned in the RFC §2 and reproduced as a
deterministic Python module — which becomes the floor (next section).

## The deterministic oracle floor

Before any model, we built a **deterministic oracle**:
[`automation/mlops/slm/travel/oracle.py`](https://github.com/noetl/travel/blob/main/automation/mlops/slm/travel/oracle.py).
It is a pure-stdlib, rule-based reimplementation of both passes, derived
from the planner's own deterministic fallback logic (the steps that emit
`llm_contract.fallback_used: true`) and the two system prompts
(`playbooks/agent/system_prompt_extraction.md`, `system_prompt_chat.md`).

The oracle plays two roles:

1. **Label source** — it produces training labels at zero token cost.
2. **Quality floor** — every model candidate is scored against the
   oracle's decisions, and the oracle is the safety fallback a model must
   not regress below.

The floor is **100% schema-valid by construction** and effectively
instant (deterministic Python, sub-millisecond per turn). That sets the
bar precisely: a model wins only by **matching more of the oracle's
field-level decisions than a trivial baseline does**, while *holding* the
100% validity — it can't win on latency or validity, only on accuracy of
the harder, context-dependent turns.

## The teacher ceiling — and the finding that reframed the project

The plan was to bootstrap a richer dataset with a strong teacher model.
We chose **Vertex Gemini** (token minted from the worker pod's Workload
Identity via the GKE metadata server — no API key, no Secret Manager,
OpenAI dropped as the teacher; RFC decision #6).

The first ceiling run was the turning point. Raw **`gemini-2.5-pro`**,
with no output-schema enforcement (exec `328967313246134272`), scored:

- **0% valid widget envelopes**
- **49% valid extractions**

— **below the deterministic floor.** Not because the model was weak: it
picked sensible widget *types*, but emitted the wrong tool-request keys
(`tool_id` instead of `tool`) and empty payloads, so the envelopes failed
the contract schema.

**The conclusion that reframed the whole effort:** the lever is **not a
bigger model**. It is **schema/grammar-constrained decoding**. When we
handed the teacher a Vertex `generationConfig.responseSchema` derived from
the contract schemas (`lib/slm_schema.py` converts draft-07 → Vertex
`responseSchema`), the cheaper **`gemini-2.5-flash`** became schema-valid
**by construction** — 100% valid widget envelopes — at a fraction of the
cost. The Phase-1 dataset build spent **$0.068** total (85 flash calls, 5
transport timeouts) to label 40 of 45 turns.

This is the design center of everything downstream: *constrain the output,
don't enlarge the model.*

> The constrained teacher is **augmentation**, not the authoritative
> target. Each teacher label is validated and repaired toward the oracle
> contract before inclusion (3 render envelopes were repaired from the
> oracle on schema failure). The authoritative training target stays the
> deterministic oracle.

## Phase 1 — the dataset

Built by the generic `dataset_build` playbook from the travel seed corpus,
versioned as **`v1_constrained`**:

| | |
| :-- | :-- |
| Total turns | **45** (29 train / 16 eval, 30% holdout, split seed `muno-travel-13`) |
| Multitask examples | **58** (one extract + one render per turn) |
| Authoritative labels | deterministic oracle |
| Augmentation | constrained `gemini-2.5-flash` (40 turns labeled, repaired toward oracle) |
| Schema validity (final) | **100%** widget envelopes + extracts + vocab |
| Vocab | 4 tools, 12 render intents, 10 widget types observed |

Per-record fields carry all three label sets side by side: `labels`
(oracle, authoritative), `labels_teacher` (raw constrained teacher),
`labels_teacher_repaired` (teacher render payloads repaired to the oracle
on schema failure).

The dataset also revealed the floor↔ceiling gap that ranks candidates:
floor and teacher *agree* on widget_type 93% of the time but on tool only
36% and render_intent only 29% — i.e. the context-dependent turns ("that
flight", "those", multi-turn slot fills) are exactly where a model must
earn its keep.

## Phase B — the MLOps pipeline (MLOps-as-playbooks)

A hard requirement of the platform: **every MLOps stage runs as a NoETL
playbook**, event-sourced and replayable like everything else — no
external training scripts. Phase B ([noetl/ai-meta#141](https://github.com/noetl/ai-meta/issues/141),
ops [#219](https://github.com/noetl/ops/pull/219)) shipped the three
training-side stages:

| Playbook | Role |
| :-- | :-- |
| [`finetune.yaml`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/finetune.yaml) | Train a single multitask LoRA → write the adapter → register a G3 **model** (lineage → dataset) |
| [`eval.yaml`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/eval.yaml) (`candidate=slm`) | Pull the model, score it under schema-constrained decoding vs the floor → register a G3 **eval** (lineage → model) |
| [`package.yaml`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/package.yaml) | Export the model, write a model card, bundle → register a G3 **release** (lineage → model + eval) |

These sit on the three platform foundations: **G1** (GPU container /
k8s-Job dispatch), **G2** (long-running async poll/callback), **G3**
(artifact store + model/dataset/eval/release registry; ops
[#217](https://github.com/noetl/ops/pull/217)).

Three finetune backends share one artifact contract:

- **`stub`** (CPU, pure stdlib) — a nearest-prototype retrieval "model"
  that proves the whole orchestration end-to-end with no GPU. It holds
  100% schema validity and **honestly fails** the match gate
  (`tool_match≈0.69`) — the failing gate is the signal a real model must
  close, not faked to 1.0.
- **`mlx`** (Apple Silicon) — the real local LoRA (next section).
- **`peft`** (CUDA) — the real GPU LoRA, gated on the operator
  provisioning the GPU pool + trainer image + flags.

## The first real fine-tune — local Apple-Silicon (MLX)

ops [#220](https://github.com/noetl/ops/pull/220) added a `mode=mlx`
backend so a 1–1.5B LoRA trains in unified memory on a Mac — no GPU node
pool, no container — and ran it on the travel dataset. Committed artifacts:
[`examples/travel-mlx-v1/`](https://github.com/noetl/ops/tree/main/automation/mlops/slm/examples/travel-mlx-v1)
(`RESULTS.md`, `MODEL_CARD.md`, `eval_report.json`).

**Training**

| | |
| :-- | :-- |
| Host | Mac Studio (Mac13,1), Apple M1 Max (10 cores 8P/2E), 32 GB unified, macOS 26.3.1 |
| Runtime | `mlx-lm` 0.31.3 in an arm64 Python 3.12 venv |
| Base model | `Qwen/Qwen2.5-1.5B-Instruct` (bf16, ≈3 GB from HF) |
| Recipe | single multitask LoRA (extract + render in one adapter) |
| Trainable params | 5.276 M / 1543.714 M (**0.342%**) |
| Hyperparams | iters 800, batch 1, top-16 layers, lr 1e-4, max-seq 2048, `--mask-prompt` |
| Peak memory | 9.7 GB |
| Wall-clock | ≈25 min |
| Val loss curve | 0.811 → 0.077 → 0.079 → 0.088 → 0.089 |

It trained on the **oracle labels only** (49 train / 9 valid examples),
because the eval scores per-field exact match against the oracle `labels`
— training directly on that target is the cleanest test of "can the SLM
learn the floor's decisions".

**Eval** (16-example `v1_constrained` holdout, schema-constrained decoding):

| metric | SLM (mlx) | oracle floor | CPU stub |
| :-- | --: | --: | --: |
| widget_schema_validity | **1.0000** | 1.0 | 1.0 |
| extract_schema_validity | **1.0000** | 1.0 | 1.0 |
| tool_vocab_validity | **1.0000** | 1.0 | 1.0 |
| render_intent_vocab_validity | **1.0000** | 1.0 | 1.0 |
| tool_match | 0.5625 | 1.0 | 0.6875 |
| render_intent_match | 0.5625 | 1.0 | 0.6250 |
| arg_fidelity | 0.5625 | 1.0 | 0.4375 |
| slot_update_match | 0.6250 | 1.0 | 0.5000 |
| widget_type_match | 0.3750 | 1.0 | 0.5000 |

Candidate latency (unoptimized local serving, 2 generations/turn, greedy):
p50 9.2 s / p95 13.1 s. **Gate: FAIL** (match targets 0.95–0.98 not met).

## The honest verdict

The fine-tune **holds the floor's 100% schema validity** — every emitted
extract and widget envelope is contract-valid by construction — and the
generations are genuinely sensible: exact oracle match on clear turns
("plan a trip" → `collect_missing`, "confirm and purchase" →
`create_order`/`order_confirmation`), correct tool+intent on "what flights
are available".

But on **per-field match it does not beat the deterministic floor**, and
against the retrieval CPU stub it only **trades wins** — better on
arg_fidelity and slot_update (it generalizes structure rather than copying
a neighbour), worse on tool/intent/widget (where the stub copies a
memorised label that happens to match on this distribution-overlapping
holdout). The weakest pass is render (`widget_type_match` 0.375): on turns
with no tool data yet (e.g. `show_flights` before offers exist) the model
under-produces the widget the oracle emits.

**Root cause: 58 examples is tiny.** This is a data-volume problem, not a
model-architecture problem. The bounded vocab (4 tools, 12 intents)
generalizes — but only with coverage of the context-dependent turns the
model currently misroutes.

**So: pipeline proven, local training proven, model not yet Muno-ready.**

## Registry lineage

The run wrote a full dataset → model → eval → release lineage into the G3
registry (local file-backed backend for this offline run):

```
dataset  registry://muno/travel/dataset/travel_v1_constrained/1
model    registry://muno/travel/model/travel_slm_multitask/1     (mlx LoRA adapter, ≈39 MB tar)
eval     registry://muno/travel/eval/travel_slm_multitask/1      (lineage → model)
release  registry://muno/travel/release/travel_slm_multitask/1   (lineage → [model, eval])
```

## What the next iteration needs

In priority order (from `RESULTS.md` §"What a next iteration needs"):

1. **More data.** Wire the config's `event_log_replay` (cap 1000 turns of
   real Muno planner turns, already `status: enabled` in
   `slm.config.yaml`) into the train set. This is the single biggest lever.
2. **Richer render conditioning.** The render pass needs the
   `tool_summary` / slot context the oracle's `render` fn sees, not just
   `turn` + `extraction`, so it can emit the right widget on data-bearing
   turns.
3. **True grammar-constrained generation at decode time** (logit masking /
   outlines over the contract enums) rather than only post-hoc repair —
   this lifts the in-vocab-but-wrong tool/intent cases the repair lever
   can't fix.
4. **Teacher-augmented + curriculum** training once (1)–(3) land, and a
   larger candidate (e.g. **qwen2.5-3B**) if 1.5B plateaus below the gate.

## v2 + v3 results — the data + decode levers landed

The next-iteration list above was executed on the local Apple-Silicon
`mode=mlx` path.  Every match field climbed while schema validity stayed
pinned at 100%:

| field | v1 (45 turns) | v2 (701 turns) | v3 (950 turns + constrained decode) | gate |
| :-- | --: | --: | --: | --: |
| tool_match | 0.5625 | 0.8017 | **0.9444** | 0.98 |
| render_intent_match | 0.5625 | 0.8595 | **0.9236** | 0.98 |
| widget_type_match | 0.3750 | 0.6529 | **0.7917** | 0.98 |
| arg_fidelity | 0.5625 | 0.7934 | **0.9444** | 0.95 |
| slot_update_match | 0.6250 | 0.9091 | **0.9375** | 0.95 |
| schema validity (widget/extract) | 1.0 | 1.0 | **1.0** | 1.0 ✅ |

- **v2 — data scaling.** A 701-turn oracle-routed synthetic corpus
  (leak-free disjoint train/eval) + render conditioning on the
  `tool_summary` the oracle sees.  Lifted every field +0.23–0.30;
  widget_type nearly doubled.
- **v3 — targeted data + grammar-constrained decode.** Over-sampled the
  v2-weak `show_places` slice + contrast neighbours + the multi-widget
  `summary` sequence, plus **true logit-level constrained decoding** on the
  extract pass (lm-format-enforcer, `lib/slm_constrain.py`).  An A/B isolates
  the levers: the **data lever** is the big mover (`show_places` 3/14 →
  **27/27** correct tool), the **decode lever** *guarantees* 100% extract
  validity + a small tool_match bump but adds no semantic gain.
- **3B probe aborted** — capacity was not the bottleneck (the v3 1.5B result
  confirmed data/decode were).

**Verdict: not yet Muno-ready by the strict gate** — `widget_type_match`
0.79 (render generation for data-bearing widgets) is the ~0.19-short blocker;
the other four match fields are within ~0.006–0.057 of target.  Teacher spend
stayed **$0** (the constrained Gemini teacher only runs on the in-cluster
worker WI, not locally).  Full write-ups:
[v2](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v2/RESULTS.md)
·
[v3](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v3/RESULTS.md).

## v4 — render iteration (negative result; v3 stays best)

v4 attacked `widget_type_match` 0.79 with two levers and **did not clear the
gate**; v3 remains the best model.  The value is three concrete findings that
constrain the next iteration (full write-up:
[v4](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v4/RESULTS.md)):

1. **Aggressive render over-sampling regresses EXTRACT.**  v4 boosted
   flight/hotel/summary 1.7–1.8× while the funnel-start slices stayed flat;
   the longer render completions dominate the `--mask-prompt` loss, starving
   extract → the model hallucinated regions on collect_missing turns
   (`slot_update_match` 0.94 → 0.31).
2. **Envelope-keys-first render serialization destabilises free-running
   generation.**  Serializing render completions widget_type-first (to match a
   `force_json_field_order` render constraint) collapsed greedy decode into
   gibberish on TWO runs while val loss stayed low.  Reverting to the proven
   `sort_keys=True` restored clean generation (v4b: extract recovered, tool
   0.95 / slot 0.98).
3. **The payload-complete render constraint is blocked on the deep list
   widgets.**  lm-format-enforcer's `force_json_field_order` doesn't compose
   with `anyOf` (needed for multiple widget types), so `flight_list` /
   `hotel_list` truncate before closing → enabling the render constraint
   *crashed* `widget_type_match` to 0.30.  It's a clean win only on the shallow
   widgets (summary pair, order_confirmation, the collect_missing inputs);
   stays opt-in / OFF.

v4b (balanced data, reverted serialization, registry model v6) lands
`widget_type` 0.768 ≈ v3 0.792 with slightly worse routing (`render_intent`
0.84) — no net improvement.  **Next lever:** a per-type *single*-schema (no
anyOf) render constraint keyed off the chosen `render_intent`, so
`force_json_field_order` works and the deep list payloads complete; plus
routing data for the show_flights↔show_hotels boundary.  Local-only; no
prod/GPU/flag/IAM touch.

## Next: shadow rollout + data flywheel (design)

The v1→v4 plateau has one root cause: **we trained on a synthetic seed corpus**
(45→950 hand-built turns), not real traffic. The
[Travel SLM shadow-rollout RFC](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm-shadow-rollout.md)
(design only — no code, no infra, no prod change) lays out how to fix that by
putting v3 to work in **shadow mode**.

A correction the RFC pins down by reading the planner source: the two passes
**do not call OpenAI today** — `extract_turn` and `render_widget_chat` run the
deterministic heuristic oracle (the `gpt-4o` workload fields are vestigial;
`llm_contract.fallback_used: true`). The oracle is also the labeler, so the
"live path" and the "oracle floor" are the same measurement — and the oracle is
brittle (8 hardcoded cities), which is precisely where real traffic exposes the
high-value training turns the synthetic corpus never had.

The plan, in five parts:

1. **Shadow architecture** — a non-blocking side branch (`shadow_slm_extract` /
   `shadow_slm_render` → `log_shadow_comparison`) runs v3 in parallel with the
   oracle and logs both outputs. It never feeds `render_widget_chat`, so the
   served turn is provably unchanged. Default-OFF workload flag
   (`slm_shadow.enabled`). The comparison engine already exists — `slm_eval.py`
   computes per-field agreement + schema validity + latency.
2. **Promotion gate** — per-pass, per-widget-class: schema validity 100%, tool /
   render_intent ≥ 0.98, arg/slot ≥ 0.97, `widget_type` ≥ 0.98 *for the class*,
   latency p95 + cost budgets, ≥ N real turns over ≥ 2 weeks. Hard fallback:
   any invalid / low-confidence / timed-out SLM output yields to the oracle.
3. **Data flywheel** — shadow logs + `slm_replay.py` (event-log ingest, PII
   redaction) → `dataset_build` re-labels with the constrained Vertex-Gemini
   teacher → next training iteration trains on **real** turns. The mechanism is
   already built; this is wiring, not invention.
4. **Serving options** — (A) local MLX endpoint for a tiny pilot (zero infra);
   (B) CPU in-cluster service behind `mcp/travel-slm` (realistic prod);
   (C) GPU-backed vLLM/TGI on GKE (scale). Each carries an explicit
   operator infra/IAM/flag checklist — nothing is provisioned by the RFC.
5. **Honest assessment** — v3 is right on 4/5 fields + 100% valid but short of
   the `widget_type` gate on the data-bearing list widgets (`flight_list` /
   `hotel_list`). Promotion is safe first for extract-side routing + shallow
   widgets; list-widget render stays on the oracle until a flywheel-fed retrain
   clears the gate. Reversible at every rung via one flag flip.

## The continuous-improvement loop — operationalizing the flywheel

The flywheel pieces above (shadow capture, `slm_replay --shadow`,
`dataset_build`, `finetune`, `eval`, `package`, the G3 registry) were each
built and proven, but a human still had to run them in order and eyeball
whether a new model was worth promoting. The continuous-improvement loop is
the orchestration that ties them into ONE gated NoETL playbook whose job is
"keep the domain SLM constantly improved" with no human in the inner loop.

- **Playbook**: [`automation/mlops/slm/improve.yaml`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/improve.yaml)
- **Engine**: [`lib/slm_improve.py`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/lib/slm_improve.py)
- **Assertion harness**: [`lib/slm_improve_smoke.py`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/lib/slm_improve_smoke.py)

It is generic — every knob comes from the org `slm.config.yaml` `improvement`
block, so any domain runs the identical loop by pointing `config` at its own
file. Five stages run as five NoETL steps sharing one `run_dir`, with two
gates:

1. **HARVEST** — ingest NEW shadow records since the last run
   (`slm_replay --shadow`, read-only event-log) + an optional oracle-labeled
   synthetic top-up for thin slices → assemble + **register a candidate
   dataset** in G3 (leak-free split, 100% schema validity). `new_real_turns`
   counts only the real-traffic delta.
2. **THRESHOLD GATE** — proceed to train only when the candidate carries
   ≥ `min_new_real_turns` NEW real turns (travel: 200) **or** the scheduled
   cadence elapsed; otherwise the loop no-ops and reports "insufficient new
   data". This is what stops pointless retrains on quiet weeks.
3. **TRAIN** — finetune a candidate on the new dataset with the validated
   recipe (qwen2.5-1.5B single multitask LoRA, balanced extract distribution,
   **no envelope-first render serialization** — the v4 negative-result
   learnings) → **register a G3 model** (lineage → dataset). `mode=mlx` real
   local LoRA / `mode=container` GPU Job / `mode=stub` for CI.
4. **EVAL + PROMOTION GATE** — eval the candidate under constrained decoding
   on the holdout (schema validity + per-field match vs the oracle floor **and
   vs the current champion**). Promote to champion **only if it regresses no
   field vs the champion AND meets every configured per-field threshold**;
   otherwise keep the champion and record the candidate rejected with the
   per-field reason. Promotion registers a G3 `release` — the new champion
   marker; lineage → [model, eval].
5. **REPORT** — emit `run_summary.json`: dataset delta, the candidate-vs-
   champion per-field table, the promote/reject decision + reason, and every
   lineage URN.

The **champion** is the latest G3 `release` for `<domain>_slm_multitask`. On
the first loop run, before any loop-registered release exists, the gate
bootstraps the champion from `improvement.champion` in the config — travel's
**v3** (the constrained-decode winner). So the loop will not promote a
regression: a candidate that loses to v3 on any field, or misses a threshold,
is rejected and v3 stays serving.

### How to run it

```bash
# offline / kind validation (file-backed registry, stub backend, no server):
NOETL_REGISTRY_BACKEND=local NOETL_REGISTRY_LOCAL_DIR=/tmp/slm_reg \
noetl exec automation/mlops/slm/improve.yaml -r local \
  --set config=<abs path>/travel/automation/mlops/slm/travel/slm.config.yaml \
  --set shadow_corpus=<harvested slm_replay --shadow corpus> \
  --set base_corpus=<seed corpus> \
  --set champion_eval_ref=registry://muno/travel/eval/travel_slm_multitask/3

# reproducible assertion harness (asserts every loop invariant):
NOETL_REGISTRY_BACKEND=local python3 lib/slm_improve_smoke.py --config <slm.config.yaml>
```

### Scheduling (operator-gated — not scheduled on prod)

The playbook is written to run on a cadence (the config
`improvement.schedule` cron) or on a data-threshold trigger; an operator wires
the trigger — see the `§ SCHEDULE / TRIGGER HOOK` block at the bottom of
`improve.yaml`. The threshold gate makes a cadence run cheap when no new
traffic arrived: it harvests, sees < N new turns, and no-ops before training.
Nothing is scheduled on prod by this work.

## Timeline of decisions and PRs

| When | What | Where |
| :-- | :-- | :-- |
| Phase 0 | RFC + contract + I/O spec + deterministic-oracle design | [travel#69](https://github.com/noetl/travel/issues/69), RFC `docs/rfc/travel-slm.md` |
| Phase A | Travel instance: oracle + seed corpus + `slm.config.yaml` | [travel#73](https://github.com/noetl/travel/pull/73) (merged) |
| Phase A | Teacher ceiling + pluggable Vertex Gemini provider | [ops#216](https://github.com/noetl/ops/pull/216) (merged) |
| Phase A | Point teacher at `vertex_gemini` (WI token, OpenAI dropped) | [travel#75](https://github.com/noetl/travel/pull/75) (merged) |
| Foundation | G3 registry surface for the SLM template pack | [ops#217](https://github.com/noetl/ops/pull/217) (merged) |
| Phase B | finetune + eval(SLM) + package playbooks + libs | [ops#219](https://github.com/noetl/ops/pull/219) (merged) |
| Phase B | `mode=mlx` real LoRA on Apple Silicon + first (v1) results | [ops#220](https://github.com/noetl/ops/pull/220) (open) |
| Phase B | v2 data scaling (701 turns) + render `tool_summary` conditioning | [ops#220](https://github.com/noetl/ops/pull/220) (open) |
| Phase B | v3 targeted data (950 turns) + logit-level constrained decode | [ops#220](https://github.com/noetl/ops/pull/220) (merged) |
| Phase B | v4 render iteration — payload-complete render constraint + v4/v4b data (negative result; 3 findings) | ops/travel `kadyapam/slm-v4-render-iteration` |
| Shadow (design) | Shadow rollout + data-flywheel RFC (put v3 to work non-serving; real corpus from prod) | [travel#67](https://github.com/noetl/travel/issues/67), RFC `docs/rfc/travel-slm-shadow-rollout.md` |
| Loop | Continuous-improvement loop — harvest → threshold gate → train → eval + promotion gate → report; generic, config-driven; kind-validated (v3 kept as champion) | ops/travel `kadyapam/slm-improve-loop`, [ai-meta#150](https://github.com/noetl/ai-meta/issues/150) |

## Related

- [Training the Travel SLM](Training-the-Travel-SLM) — the reproducible how-to.
- [Travel-domain SLM](travel-slm) — the design-stage RFC summary.
- [Travel SLM shadow-rollout RFC](https://github.com/noetl/travel/blob/main/docs/rfc/travel-slm-shadow-rollout.md) — shadow mode, promotion gate, data flywheel, serving options.
- [Playbook: itinerary-planner](playbook-itinerary-planner) — the consuming playbook.
- [Widget contract](widget-contract) — the render-output schema the SLM must satisfy.
- [Python → Rust migration](python-to-rust-migration) — the runtime the SLM serves into.
- Model cards: [v1](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v1/MODEL_CARD.md) · [v3](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v3/MODEL_CARD.md)
- Results: [v2](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v2/RESULTS.md) · [v3](https://github.com/noetl/ops/blob/main/automation/mlops/slm/examples/travel-mlx-v3/RESULTS.md)
- Template pack README: [`automation/mlops/slm/README.md`](https://github.com/noetl/ops/blob/main/automation/mlops/slm/README.md)
