# Flight use-cases — F1–F10 behaviour and coverage

How the planner behaves on flight requests, as implemented in
`itinerary-planner` **v93**. Implements the owner-supplied *Flights Training
Use Cases* spec (10 general rules, scenarios F1–F10; MVP = F1–F6 + F7–F8),
landed via [ai-meta#289](https://github.com/noetl/ai-meta/issues/289).

Companion pages: [Anti-fabrication design](anti-fabrication) (why nothing is
invented), [Validating the travel flows](validating-the-travel-flows) (prompts
to run), [Playbook: itinerary-planner](playbook-itinerary-planner) (the code).

## Required-input gating (rule 4)

The planner does **not** call Duffel until origin, destination and a departure
date all exist. Anything missing renders `collect_missing` naming the blocking
field.

Before v87 each missing input was fabricated — `origin or "NYC"`,
`destination or "PAR"`, `departure = today+30` — so "find flights to Paris"
silently searched dates nobody chose.

## Origin inference (rule 2)

Resolution order:

1. an origin stated in the message (always wins);
2. the platform default — workload key `default_origin`, currently `SFO`.

The default is a disclosed platform setting, not a guess about the user, and an
explicit origin overrides it on every turn.

## Three result groups (rule 6)

Every flight result renders **Cheapest**, **Fastest** and **Best value**.

Best value is deliberately **not** the cheapest fare:

1. sort candidates by duration, tie-broken by stops;
2. keep the faster half (minimum 3) — the "stronger" pool;
3. apply the rule-1 duration hint and the rule-9 layover preference as
   *ordering nudges*;
4. pick the lowest **price-per-hour**, ties breaking toward fewer stops.

Because the slow tail is excluded from the pool, best-value coincides with
cheapest only when the cheapest fare is genuinely fast — which is the intended
meaning.

A worked example from a real prod run (business-class correction turn):

| Group | Fare | Duration | Stops |
| :-- | --: | :-- | :-- |
| Cheapest | 342.10 | 5h50m | 1 |
| Fastest | 475.60 | 2h25m | nonstop |
| **Best value** | **378.59** | — | — |

Three genuinely different offers.

## Duration → flight-radius heuristic (rule 1)

Derived from trip length and used **only** to reorder:

| Nights | Hint |
| :-- | :-- |
| ≤ 2 | 2 h |
| ≤ 5 | 4 h |
| ≤ 9 | 9 h |
| longer | none |

It never removes an offer, so a long-haul option stays visible on a weekend
trip. It is applied inside the best-value pool, not to the result set.

## Layovers by trip length (rule 9)

On trips of **5 nights or fewer**, if a nonstop is among the strong candidates
the best-value pool narrows to nonstops. Longer trips leave connections in
contention. Like rule 1 this is an ordering nudge — nothing is filtered out,
and Cheapest/Fastest still show whatever genuinely is cheapest and fastest.

## Budget (rule 7, F5)

Duffel's `offer_requests` has **no price parameter**, so budget is a
**post-filter** over returned fares, never a search constraint.

When nothing meets the cap the offer list is emptied **on purpose** and an
`error_card` names the constraint:

```
reason_code:          "no_flight_results"
blocking_constraints: ["budget 50 EUR"]
alternatives:         ["raise_budget", "flexible_dates", "nearby_airports"]
```

Keeping the over-cap fares would present them as if they met the constraint.
Relaxations are offered, never applied.

⚠ **Known defect:** the cap is compared to the fare as a bare number with **no
currency conversion** — a `50 EUR` cap against a `38.37 USD` fare. It only looks
correct because Duffel returns USD for these routes.
[ai-meta#292](https://github.com/noetl/ai-meta/issues/292).

## One-way vs round trip — date provenance

A single date derives a checkout at **+4 days**, which is right for a hotel
stay. That derived value used to be sent as the flight `return_date`, pricing a
round trip nobody asked for — on one query, **86.11 → 38.37 USD** once fixed.

`dates_explicit_range` records the provenance. A return leg is sent only for a
stated range, an explicit return word, or the date-picker widget (which submits
a real range by construction). `check_out_date` alone is not evidence of a
round trip.

## Corrections and stale results (rules 8, 9 / F9)

**Stale invalidation.** Changing region, origin, destination, either date,
party, budget or filters drops cached offers and offer ids, so a follow-up turn
cannot render results computed under superseded constraints.

**Corrections keep the flight context.** "actually make it business class"
carries no flight keyword. Keyword matching alone dropped that turn into the
guided itinerary flow and asked for travellers, abandoning the search being
corrected. A thread with a route **and** a date now stays a flight thread when
the turn only adjusts a flight-relevant slot (cabin, nonstop, layover, time of
day, baggage, refundability, trip type). Genuine subject switches — hotels,
activities, transfers, booking — match their own branches and are unaffected.

## Passengers, children and lap infants (rule 10)

Party maps to Duffel passengers. A child under 2 becomes
`infant_without_seat`, **one per adult**; overflow infants get seats. Verified
on prod: two adults and a baby →
`passengers: [adult, adult, infant_without_seat]`.

⚠ The spec's "typically age 16+" for the ticketed adult is not modelled — the
platform has no adult-age slot.

## Cabin, stops and preferences (F7)

Passed to Duffel: `cabin_class`, `max_connections` (`0` for nonstop),
`departure_date`, `return_date`, `passengers`.

Held as preferences but **not claimed as applied**: baggage, fare flexibility,
departure-time window. Duffel cannot filter on them, so the planner does not
imply it did.

## Baggage and fare flexibility — implemented, **disabled for latency**

Owner decision, 2026-08-27. The capability exists end to end and is **switched
off**; this section records why, and how to turn it back on.

**Duffel does return the data** — a live `GET /air/offers/{id}` carries
`baggages: [{quantity, type}]` and `conditions: {change_before_departure,
refund_before_departure}`. But the **search** response (`offer_requests`) carries
neither. Populating them costs **one extra GET per shown offer**.

Measured on prod: `call_duffel_offers` **2.6s → 8.5–9.9s** for 10 offers. That
was judged too slow, so enrichment is **off by default** and search sits at
**~2.0–3.0s**.

**Consequence, accepted:** with enrichment off every offer reads as *unknown*, so
the baggage and fare-flexibility preferences cannot steer. Nothing is
fabricated — unknown never excludes, and no offer is labelled as having or
lacking a bag. Asking for "a checked bag" simply returns the normal ranking.

**It was proven to work before being switched off:**

| Ask | Best value | Cheapest |
| :-- | :-- | :-- |
| plain | 34.34 · `checked=0` | 34.34 |
| "with a checked bag" | **79.70 · `checked=1`** | 34.34 |
| "refundable" | **81.43 · `refundable=true`** | 34.34 |

**To re-enable:** pass `enrich_offers: "1"` in the tool arguments. Nothing else
changes — the field pass-through, the counters and the preference predicates are
all still in place. A middle option, if this is revisited, is to enrich
*conditionally* — only on turns where the user actually asks for a bag or a
refundable fare — so the cost is paid only when it buys something.

⚠ Three bugs were found while proving this, each of which made the feature look
implemented while doing nothing: a `retryable` kwarg `_request` does not accept
(swallowed by a broad `except`, silently skipping every offer); `baggages` read
from the offer's top-level `passengers` instead of
`slices[].segments[].passengers[]`; and a **second** whitelist in `_offer_card`
dropping the fields after the dispatch had retained them. Enrichment outcomes
are now counted (`enrich_ok` / `enrich_err`) so a silent skip cannot masquerade
as missing provider data again.

**F7's departure-time window is unaffected and stays on** — it reads
`segments[].departure.at` from the list response and costs nothing.

## Coverage matrix

### General rules

| Rule | State |
| :-- | :-- |
| 1 · duration→radius heuristic | ✅ ranking hint only |
| 2 · origin inference + explicit override | ✅ |
| 3 · profile precedence | ➖ N/A — no profile store exists |
| 4 · required-input gating | ✅ |
| 5 · one primary tool per turn | ✅ exclusive arcs + `tool_requests[:1]` |
| 6 · three result groups | ✅ best value ≠ cheapest |
| 7 · no-result handling, no invented inventory | ✅ see [Anti-fabrication](anti-fabrication) |
| 8 · stale results | ✅ |
| 9 · layovers by trip length | ✅ ordering nudge on ≤5 nights |
| 10 · children / lap infants | ✅ adult-age rule not modelled |

### Scenarios

| # | Scenario | State |
| :-- | :-- | :-- |
| F1 | Open discovery | ✅ gates without inventing a destination |
| F2 | Named destination, no dates | ✅ gates on dates |
| F3 | Named origin + destination | ✅ explicit origin wins; one-way stays one-way |
| F4 | Exact dates, destination missing | ✅ gates on destination |
| F5 | Budget-led | ⚠ partial — post-filter + relaxation; no price parameter, and [#292](https://github.com/noetl/ai-meta/issues/292) currency |
| F6 | Relative / window dates | ⚠ partial — relative parsing works ("next weekend" → a real date); month-*window* scanning is roadmap |
| F7 | Route / stops / baggage / cabin / timing | ⚠ partial — cabin, nonstop and **departure window** applied; baggage & flexibility implemented but **disabled for latency** (see above) |
| F8 | Passenger / family | ✅ |
| F9 | Corrections | ✅ stale invalidation + context retention |
| F10 | Empty result / provider failure | ✅ honest `error_card` |

## Roadmap — not implementable on Duffel today

`offer_requests` accepts `slices`, `passengers`, `cabin_class` and
`max_connections`. It has no price parameter and no baggage filter. Tracked in
[ai-meta#291](https://github.com/noetl/ai-meta/issues/291):

| Item | Blocked on |
| :-- | :-- |
| Budget as a *search* constraint | no price parameter |
| Baggage-aware filtering | fare-rule / baggage data per offer |
| Multi-city | multi-slice construction + a UI shape |
| Change / cancel semantics | fare rules |
| Month-window date scanning | repeated searches + a cost model |
| Lap-infant adult-age rule | no adult-age slot |

These are **recorded, not approximated**. Approximating any of them would be
the same defect class as the synthetic offer that
[#289](https://github.com/noetl/ai-meta/issues/289) removed.

## Related

- [Anti-fabrication design](anti-fabrication)
- [Validating the travel flows](validating-the-travel-flows)
- [Playbook: itinerary-planner](playbook-itinerary-planner)
