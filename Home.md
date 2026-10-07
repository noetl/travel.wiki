# Travel — a NoETL reference SPA

This repository is the operational example of how a domain-
specific single-page application is built on top of NoETL.

It is *not* "the travel app" in isolation. It is the worked
reference for how to assemble:

- a chat-style SPA that renders structured outputs as live
  UI widgets,
- a set of YAML playbooks that orchestrate multi-provider
  third-party APIs as MCP servers,
- a thin gateway integration that handles auth, SSE, and
  subscriptions without touching the database,
- a deployment that targets Cloudflare Pages for the SPA and
  Cloud Run / GKE for the gateway and NoETL.

Fork this repository and replace the travel-specific playbooks
and widgets with your own domain's, and you have an end-to-end
NoETL-driven SPA without writing a Python backend.

For the underlying NoETL platform:

- Application code: [`noetl/noetl`](https://github.com/noetl/noetl)
- Application wiki: [noetl wiki](https://github.com/noetl/noetl/wiki)
- Operational manifests + Helm chart: [`noetl/ops`](https://github.com/noetl/ops)
- Operational wiki: [ops wiki](https://github.com/noetl/ops/wiki)
- Foundational architecture principle:
  [Ephemeral Blueprints + Compute-Data Boundary](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)

## What this repo demonstrates

A NoETL SPA assembles four layers:

| Layer | In this repo | Generalized role |
|---|---|---|
| SPA shell | `src/components/shell/` | The conversational surface (chat thread, input bar, side pane). Domain-neutral. |
| Widgets | `src/components/widgets/` + `playbooks/widget-contract/*.schema.json` | The visual vocabulary the SPA can render. Each widget is a JSON schema + a React component. |
| Playbooks | `playbooks/itinerary-planner.yaml`, `playbooks/agent/`, `playbooks/widget-contract/` | The control flow. Decides what to do with user input, calls third-party APIs through MCP servers, emits widgets. |
| Gateway integration | `src/api/noetlClient.ts`, `gatewaySession.ts`, `calendarSubscription.ts` | The narrow contract between the SPA and the NoETL gateway: GraphQL execute, SSE callbacks, playbook-mediated live calendar refresh. |

The SPA holds **zero domain logic**. Every business decision
(which provider to call for hotels, how to format a price, what
"next step" looks like in the conversation) lives in playbooks.
Swap the playbooks; the SPA shell adapts automatically through
the widget contract.

## Pages

### Start here

| Page | What |
|---|---|
| [Travel user guide](travel-user-guide) | **Orientation.** The whole flow end to end as it runs today (`itinerary-planner` v93, `flight-planner` v4): the two playbooks, the five providers, the Vertex/Gemini slot-extraction pass, and the deployment. A map to the pages below, not a duplicate of them. |
| [Anti-fabrication design](anti-fabrication) | **The integrity property.** The planner never presents invented data as real — not inventory, not prices, not the inputs it searched on. What was wrong on all five surfaces, the three rules that replace it, and how to keep it from regressing. |
| [Flight use-cases](flight-use-cases) | F1–F10 behaviour: gating, origin inference, the three result groups (best value ≠ cheapest), duration heuristic, budget post-filter, corrections, lap infants — plus the coverage matrix and what is roadmap. |
| [Validating the travel flows](validating-the-travel-flows) | Runnable checks: the priority prompts and their expected behaviour, how to prove nothing is fabricated (positive control), and the known follow-ups. |

### Architecture and concepts

| Page | What |
|---|---|
| [Architecture](architecture) | How the four layers fit together. What the SPA owns, what the gateway owns, what the playbooks own. |
| [Widget contract](widget-contract) | The schema-driven contract between playbook outputs and SPA UI. How to add a widget. |
| [Business data via playbooks](business-data-via-playbooks) | Pattern view: how every read and write of business data flows through a playbook step, never through the SPA or the gateway. Read + write + live-update paths end-to-end. |
| [Business catalog (Firestore)](business-catalog) | The **business catalog** — items, categories, attributes, bundles, reservations — in Firestore, read from playbooks via the `automation/agents/mcp/firestore` connector. ⚠ Not the NoETL internal catalog: that one holds NoETL's own objects in EHDB only. The internal catalog holds the playbook that reads the business data, never the business data. |
| [Playbook: itinerary-planner](playbook-itinerary-planner) | Walkthrough of the orchestrator playbook. What each step does and why. |
| [Playbook: flight-planner](playbook-flight-planner) | Flight-focused planner restored from catalog `itinerary-planner` v41 and renamed. Why the rename made the restore safe, and the four runtime-contract changes v41 hit. |
| [Playbook: hotel-cards](playbook-hotel-cards) | HotelBeds search returning the SPA hotel-card shape. Field-by-field mapping, the two product placeholders, and what the provider cannot supply. |
| [Playbook: calendar/list](playbook-calendar-list) | Read playbook for the calendar widget. Called by the SPA on mount and on `calendar.event.touched` signals. |
| [Python → Rust migration](python-to-rust-migration) | Playbook authoring gotchas migrating from the retired Python runtime to the Rust runtime: tool-definition shapes, the `start` step, `json:`/`input:` rules, step-result accessor paths, and the `playbook`-tool async-result caveat. |
| [Travel-domain SLM](travel-slm) | Initiative (Phase 0 / RFC): replace the planner's LLM pass with a local fine-tuned small model behind a flag. ⚠ The backend is now **Vertex AI Gemini 2.5 Flash**, not OpenAI, and the planner had no LLM call at all before v69 — see the banner on that page. |
| [Travel SLM journey](Travel-SLM-Journey) | Track record: chronology + decisions. The deterministic floor, the teacher-ceiling finding (constrained decoding beats scale), the Phase-1 dataset, the first real Apple-Silicon LoRA, and the honest "not yet Muno-ready" verdict. |
| [Training the Travel SLM](Training-the-Travel-SLM) | Reproducible engineer guide: build the dataset, train locally on Apple Silicon (MLX) or on a GKE GPU pool, eval vs the floor, registry lineage, exact commands. |
| [Travel SLM prompt spec](Travel-SLM-Prompt-Spec) | Living training and validation specification: user prompt families, extract/render system prompt contracts, assistant JSON targets, use-case coverage matrix, and dataset acceptance gates. |

### Integration surfaces

| Page | What |
|---|---|
| [Gateway integration](gateway-integration) | How the SPA talks to the gateway: GraphQL `executePlaybook`, SSE callbacks, `subscription/event`, `playbook/state`. |
| [Auth and session](auth-and-session) | Auth0 hash-token flow + gateway session model. How to bring your own identity provider. |

### Operations

| Page | What |
|---|---|
| [Deployment](deployment) | Vite build, Docker container, nginx config, Cloudflare Pages, Wrangler. |
| [Validating the travel flows](validating-the-travel-flows) | How to verify the planner against live providers: priority scenarios, the positive-control method for empty-provider branches, front-end bundle checks. |
| [Adapting for your domain](adapting-for-your-domain) | Fork-and-replace checklist for non-travel industries. |

## In-repo source-of-truth files

When in doubt, the source is in the repo:

- Widget schemas: [`playbooks/widget-contract/*.schema.json`](https://github.com/noetl/travel/tree/main/playbooks/widget-contract)
- Generated TypeScript types: [`src/contracts/widgets.ts`](https://github.com/noetl/travel/blob/main/src/contracts/widgets.ts)
- Orchestrator playbook: [`playbooks/itinerary-planner.yaml`](https://github.com/noetl/travel/blob/main/playbooks/itinerary-planner.yaml)
- Architecture deep-dives:
  [`docs/architecture/`](https://github.com/noetl/travel/tree/main/docs/architecture)

## Cross-references

- [noetl wiki](https://github.com/noetl/noetl/wiki) — NoETL platform API, Rust runtime notes, and DSL history.
- [ops wiki](https://github.com/noetl/ops/wiki) — Kubernetes manifests, Helm chart, GKE install.
- [noetl/docs](https://github.com/noetl/docs) — design docs and feature specs.

## Adiona and hospitality foundation

- [Adiona → NoETL migration](Adiona-Migration) — MySQL-to-PostgreSQL catalog/user playbooks, setup and validation.
- [Hospitality foundation](Hospitality-Platform) — current scope and retirement of the mock starter.
