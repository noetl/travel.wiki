# Validating the travel flows

How to check the planner actually behaves as documented — against the live
providers, not against the source. Current live state: `itinerary-planner`
**v93**, `flight-planner` **v4**.

Companion pages: [Flight use-cases](flight-use-cases),
[Anti-fabrication design](anti-fabrication), [Deployment](deployment).

> This page is the **manual** check against prod: a person reading events on a
> real turn. For the **automated** regression suite that runs on every push —
> playbooks as test cases, `--runtime local`, a pass/fail report — see
> [QA with NoETL playbooks](qa-with-noetl-playbooks). Neither replaces the other.

## First: check what is registered, not what is merged

Catalog versions are independent of git. **A merged PR is not a registered
playbook.** Read the version from the catalog:

```bash
CTX=<prod-context>
POD=$(kubectl --context "$CTX" -n noetl get pods -o name | grep server | head -1 | cut -d/ -f2)

kubectl --context "$CTX" -n noetl exec "$POD" -c noetl-server -- sh -c \
  'echo "{}" > /tmp/e.json; wget -qO- --header="Content-Type: application/json" \
     --post-file=/tmp/e.json http://127.0.0.1:8082/api/catalog/list'
```

⚠⚠ **Do not reach the API through `kubectl port-forward`.** A bound local port
routes your `curl` to whatever cluster already owns it, and `--context`
protects `kubectl` but **not** `curl`. A "kind" check has been executed against
**prod** this way. Use `kubectl exec … wget 127.0.0.1:8082` as above, which
cannot be misrouted.

## Running a scenario

One chat turn = one execution:

```bash
kubectl --context "$CTX" -n noetl exec "$POD" -c noetl-server -- sh -c \
  'cat > /tmp/x.json <<JSON
{"path":"muno/playbooks/itinerary-planner",
 "payload":{"thread_id":"check-001","user_uid":"qa",
            "event_type":"user_message",
            "event_payload":{"text":"flight from Lisbon to Paris on 2026-10-10"}}}
JSON
   wget -qO- --header="Content-Type: application/json" \
     --post-file=/tmp/x.json http://127.0.0.1:8082/api/execute'
```

Then read the **events**, not the status — `COMPLETED` does not mean correct,
and that is the whole point of this page:

```
GET /api/ehdb/executions/<execution_id>/events?limit=300
```

What to look at, in order:

1. the `tool` and `arguments` on the provider dispatch — **did every argument
   come from something the user said?**
2. the `widget_type` rendered;
3. `reason_code` / `blocking_constraints` / `alternatives` when it is an
   `error_card`.

Use a **fresh `thread_id` per scenario** unless you are deliberately testing a
multi-turn flow — slot state persists per thread.

## Priority scenarios

Expected behaviour for each. All were verified on prod against live providers.

### Discovery and gating

| Prompt | Expect |
| :-- | :-- |
| `trip to Lisbon` | `show_places` → `place_list`. Real Places results. |
| `find me a flight` | gates — `collect_missing`, no destination invented |
| `hotels in Paris` | gates on **dates** → `date_range_picker`. Must **not** search. |
| `things to do in Lisbon` | gates on **dates** |
| `airport transfer from CDG to my hotel` | gates on **date** |
| `airport transfer in Lisbon on 2026-10-10` | `error_card` · `transfer_endpoints_unknown` — Lisbon is not in the five-city geo map, so the pickup/drop-off must be asked for, **not guessed** |

### Flights

| Prompt | Expect |
| :-- | :-- |
| `flight from Lisbon to Paris on 2026-10-10` | `origin: LIS` (explicit beats the SFO default); **no `return_date`** — a single date is one-way |
| `flight from Lisbon to Paris 2026-10-10 to 2026-10-14` | `return_date: 2026-10-14` present |
| `flight from Lisbon to Paris on 2026-10-10, nonstop, business` | `cabin_class: business`, `max_connections: 0` |
| `...on 2026-10-10 under 10 USD` | `error_card` · `blocking_constraints: ["budget 10 USD"]` · **no offers shown** |
| `...on 2026-10-10 under 300 USD` | filtered `flight_list`, three groups intact |
| `I want to fly from Lisbon to Paris on 2026-10-10, 2 adults and a baby` | `passengers: [adult, adult, infant_without_seat]` |
| `flight from Lisbon to Paris next weekend` | a real resolved date, not a placeholder |

⚠ Pick the budget number against **current** fares. An "impossible" cap stops
being impossible when fares move — the `under 50 EUR` case began returning
results after the one-way fix dropped a fare 86.11 → 38.37. Verify the premise
of a negative test before calling a pass a regression.

### Corrections (two turns, same `thread_id`)

| Turn | Prompt | Expect |
| :-- | :-- | :-- |
| 1 | `flight from Lisbon to Paris on 2026-10-10` | `flight_list` |
| 2 | `actually make it business class` | re-searches at `cabin_class: business`, **route and date preserved** — must not fall back to asking for travellers |

### Happy paths (regression after any shared-code change)

`trip to Lisbon` · `hotels in Paris 2026-10-10 to 2026-10-14` ·
`things to do in Lisbon 2026-10-10 to 2026-10-14` ·
`airport transfer in Paris on 2026-10-10` ·
`flight from Lisbon to Paris on 2026-10-10`

All five must return **real provider results**, unchanged.

## Confirming nothing is fabricated

Two checks, and the second is the one that matters.

**Static.** Over `playbooks/itinerary-planner.yaml`:

```bash
grep -n "synthetic" playbooks/itinerary-planner.yaml     # comments only
grep -n "date.today() + timedelta" playbooks/itinerary-planner.yaml
```

The second must not appear inside any provider-argument construction. Hits in
widget defaults (a date picker's suggested range) are fine — a *suggestion* the
user can change is not a search input.

**Dynamic — the positive control.** A nonsense city proves nothing: it gates at
region and never reaches the provider, so a clean run tests **the gate**, not
the render branch. Real providers will not return empty for a real city on
demand.

Register the same playbook at a throwaway path with the provider list forced
empty, and run the happy-path prompt against it:

```yaml
# copy of itinerary-planner.yaml with:
#   name: muno_probe_planner
#   path: muno/playbooks/_probe-empty-results
# and, in the render step:
    hotels = tool_summary.get("hotels") ...
    hotels = []          # PROBE: force the empty-provider branch
```

Expected for each of `places` / `hotels` / `activities` / `transfers` /
`offers`: `widget=error_card`, a populated `reason_code`, and **no
`synthetic`** anywhere in the rendered payload.

Archive the probe path afterwards — see
[#294](https://github.com/noetl/ai-meta/issues/294) for why that currently
needs an operator.

## Front-end checks

The SPA can be healthy and still be serving a broken bundle. From
[Deployment](deployment):

```bash
BUNDLE=$(curl -s https://mestumre.dev/ | grep -oE '/assets/index-[A-Za-z0-9_-]+\.js' | head -1)
curl -s "https://mestumre.dev$BUNDLE" | grep -c 'AIza'          # must be > 0
curl -s "https://mestumre.dev$BUNDLE" | grep -c 'ALLOW_GUEST'
```

`0` on the first means a **keyless bundle** is live — maps and photos are
silently broken while the shell loads fine
([#177](https://github.com/noetl/ai-meta/issues/177)).

Repo-side gates before shipping: `npm test`, `npm run smoke:widgets`,
`npm run type-check`, `npm run build`.

## Known follow-ups

Expected deviations — a check that surfaces one of these has found a **known**
issue, not a new one.

| Issue | What you may see |
| :-- | :-- |
| ~~#292~~ | **Fixed in v96** — a cap in a different currency is no longer applied, and the turn says so. Bare numbers still filter. |
| ~~#293~~ | **Fixed in v95** — transfers now quote to the picked hotel's own coordinates. City-centre disclosure remains only when no hotel is picked. |
| [#294](https://github.com/noetl/ai-meta/issues/294) | `muno/playbooks/_probe-empty-results` still registered on prod. Nothing calls it; needs catalog-admin to archive. |
| [#177](https://github.com/noetl/ai-meta/issues/177) | Keyless Cloudflare bundle racing the keyed Actions deploy. |
| [#291](https://github.com/noetl/ai-meta/issues/291) | Multi-city, baggage filtering and fare-rule semantics are **not implemented** — by decision, not omission. |

### Checking the transfer drop-off (#293)

Three turns on one `thread_id`:

1. `hotels in Paris 2026-10-10 to 2026-10-14` → `hotel_list`
2. pick a hotel (`user_widget_cta_click`, `action_id: view_hotel:<id>`) →
   `picked_hotel_location` carries that hotel's lat/lng
3. `airport transfer on <date>` → `to_code` must be **the hotel's coordinates**,
   `dropoff_is_city_centre=false`, and the bot names the hotel

With no hotel picked, `to_code` falls back to the city centre and the
disclosure must still appear.

### Checking the currency guard (#292)

| Prompt | Expect |
| :-- | :-- |
| `... under 50 EUR` (fares in USD) | results shown, **not filtered**, plus an explicit "budget was NOT applied" note |
| `... under 10 USD` | `error_card` — still filters |
| `... under 10` | `error_card` — bare number treated as the fare currency |

## Related

- [Anti-fabrication design](anti-fabrication) — what these checks defend.
- [Flight use-cases](flight-use-cases) — the behaviour being validated.
- [Travel user guide](travel-user-guide) — the flow overview.
