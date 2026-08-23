# Travel user guide — what the planner does, end to end

Orientation page for the travel/Muno flow as it runs **today**:
`itinerary-planner` **v93** and `flight-planner` **v4**, live on prod.

This page is a map, not a duplicate. Each section links to the page that owns
the detail.

- Building a domain SPA on this pattern → [Architecture](architecture),
  [Adapting for your domain](adapting-for-your-domain)
- Step-by-step playbook internals → [Playbook: itinerary-planner](playbook-itinerary-planner)
- Flight behaviour rule by rule → [Flight use-cases](flight-use-cases)
- **Why results are never invented** → [Anti-fabrication design](anti-fabrication)
- Checking a deploy or a change → [Validating the travel flows](validating-the-travel-flows)

## The shape of one turn

The SPA sends one chat event per user message to a single playbook —
`muno/playbooks/itinerary-planner`
([`ChatThread.tsx:14`](https://github.com/noetl/travel/blob/main/src/components/shell/ChatThread.tsx)).
Everything else is inside that playbook:

1. **Load** the slot projection for the thread from Firestore.
2. **Extract** slot updates from the message (LLM + heuristic; see below).
3. **Route** to at most one provider call — rule 5, one primary tool per turn.
4. **Normalise** the provider response into slot state.
5. **Render** exactly one widget envelope + bot text.
6. **Persist** the turn and return.

The SPA holds no domain logic. It renders whatever widget the playbook emits,
against the schemas in [Widget contract](widget-contract).

## The two playbooks

| Playbook | Catalog path | Live version | Role |
| :-- | :-- | :-- | :-- |
| itinerary-planner | `muno/playbooks/itinerary-planner` | **v93** | The only playbook the SPA calls. Full flow: destinations, flights, hotels, activities, transfers, booking, calendar, summary. |
| flight-planner | `muno/playbooks/flight-planner` | **v4** | Standalone flight-only lineage, **not wired to the UI**. Restored from planner v41. See [Playbook: flight-planner](playbook-flight-planner). |

⚠ Catalog versions are independent of git. A merged PR is **not** a registered
playbook — verify against the catalog, not the repo. See
[Validating the travel flows](validating-the-travel-flows).

## Providers

Every provider is reached as an MCP server through a playbook step. The SPA
never calls a provider, and neither does the gateway
([Business data via playbooks](business-data-via-playbooks)).

| Surface | Tool | Notes |
| :-- | :-- | :-- |
| Destinations | `mcp/google-places.search_text` | Text search; also supplies the geocoded centre used by transfers. |
| Flights | `mcp/duffel.search_offers`, `mcp/duffel.create_order` | Duffel **test** environment. Ordering is sandbox only. |
| Hotels | `mcp/hotelbeds.search_hotels`, `mcp/hotelbeds.book_hotel` | HotelBeds APITUDE. Booking is TEST/SANDBOX only. |
| Activities | `mcp/hotelbeds-activities.search_activities` | Date-bound availability. |
| Transfers | `mcp/hotelbeds-transfers.search_transfers` | IATA pickup → GPS drop-off. |
| Thread persistence | `mcp/firestore.append_event` | Event-sourced chat thread + slot projection. |

Credentials are referenced by keychain alias inside the playbook step, never
carried in worker or gateway environment variables.

## LLM extraction — a slot extractor, not a call builder

The planner's extraction pass runs **Vertex AI Gemini 2.5 Flash**
(`llm_extraction_model: gemini-2.5-flash`) in project
`noetl-demo-19700101`, authenticated by GKE Workload Identity through the
metadata server — **no API key**.

The load-bearing design rule:

> **The model is a slot extractor, not a call builder.**

The LLM runs *before* the routing chain and contributes `slot_updates` only. It
does not choose the provider, does not build provider arguments, and cannot
emit more than one tool request. Routing and argument construction are
deterministic playbook code. A hallucinated tool name or a malformed argument
therefore cannot reach a provider.

Two consequences worth knowing:

- **Unknown keys are aliased, not fatal.** The model returns `departure_date`,
  `origin`, `travelers` — none are slot names. One unknown key used to reject
  the *entire* payload, silently dropping an explicit city. Unknown keys now map
  through an alias table.
- **Widget events skip the LLM.** A date-picker submit carries structured slots
  already; sending it through the model returned `{}` and wiped the parsed
  values.

Model choice was probed, not assumed: 2.0 and 1.5 return 404 against this
project; only 2.5-flash and 2.5-pro resolve.

## Deployment

Full detail in [Deployment](deployment); the shape:

| Surface | Where |
| :-- | :-- |
| SPA bundle | Cloudflare Pages, project `travel` |
| `mestumre.dev` (apex) | the travel demo — same Pages deployment as the subdomain |
| `travel.mestumre.dev` | Cloudflare Pages (SPA) |
| `gateway.mestumre.dev` | Cloudflare Tunnel → GKE gateway |
| `noetl.mestumre.dev` | NoETL console, gated by **Cloudflare Access** in front of Auth0 |
| Gateway / server / workers | GKE (`gateway`, `noetl` namespaces) |

**Guest mode.** The public demo builds with `VITE_ALLOW_GUEST=true`, so the apex
is usable without a login. Set `false` for a login-only deployment. Auth0
callback/logout/origin lists must include **every** origin the SPA is served
from — the apex as well as the subdomain; a missing apex entry shows up as a
callback rejection on a login that works from the subdomain.
([Auth and session](auth-and-session).)

**Keyed build.** Production deploys must go through the keyed GitHub Actions
workflow, which fetches the restricted Google Maps key from Secret Manager via
Workload Identity before building. A keyless bundle loads the shell and
silently breaks every map and photo surface — nothing errors. The native
Cloudflare Git integration produces exactly such a bundle and *races* the keyed
deploy: [ai-meta#177](https://github.com/noetl/ai-meta/issues/177). The check
for it is in [Deployment](deployment#-the-keyless-bundle-race-and-how-to-check-for-it).

## Related

- [Anti-fabrication design](anti-fabrication) — the integrity property that
  governs every surface above.
- [Flight use-cases](flight-use-cases) — F1–F10 behaviour and coverage.
- [Validating the travel flows](validating-the-travel-flows) — how to check all
  of this is true right now.
- [Gateway integration](gateway-integration), [Widget contract](widget-contract).
