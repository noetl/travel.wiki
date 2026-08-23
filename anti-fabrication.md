# Anti-fabrication design

**The integrity property of the travel planner: it never presents invented data
as real.** Not inventory, not prices, not the inputs it searched on.

This page exists so the property cannot quietly regress. It was violated on
**every** provider surface until 2026-08-23, and each violation reported
`COMPLETED` with no error, no warning and no marker.

Landed by [ai-meta#289](https://github.com/noetl/ai-meta/issues/289) (flights,
v87/v88) and [ai-meta#290](https://github.com/noetl/ai-meta/issues/290) (the
other four, v93).

## What was wrong

### Invented inventory

When a provider returned nothing, the planner rendered a confident fiction:

| Surface | Fabricated |
| :-- | :-- |
| flights | `synthetic-offer-1` — **$220**, rendered as bookable |
| places | `synthetic-miami` — 4.6★ from 1,200 reviews, labelled with whatever city the user typed |
| hotels | "Stay in \<city\>" — 8.4 score from 1,200 reviews, 4★, wifi + breakfast, **EUR 180/night** |
| activities | "Top experience in \<city\>" — **EUR 45**, addable to the itinerary like a real tour |
| transfers | a **EUR 44.40** "Shared shuttle" no provider quoted |

### Invented inputs

Subtler, and in one case worse:

- **flights** — a missing route became `NYC → PAR` departing `today+30`
  (`SFO → MIA` on the guided branch). A user who never named a city got a
  plausible route back.
- **hotels / activities** — dates defaulted to `today+30` for four nights, so
  "hotels in Paris" searched *and priced* a stay nobody asked for.
- **activities is the subtlest defect found in either investigation**: the
  tours returned were *real, just real on the wrong dates*. Every field is
  genuine, so nothing reads as wrong.
- **transfers fabricated three at once** — the date; the **drop-off**
  (city-centre coordinates from a five-city hard-coded map, *even when the user
  said "to my hotel"*); and outside those five cities the **pickup**, using a
  *city* code as an IATA *airport* code alongside an empty destination string.
- **flights, one-way** — a derived `+4d` hotel checkout was sent as a
  `return_date`, pricing a round trip nobody requested (**86.11 → 38.37 USD**
  on one query once fixed).

## The three rules that replace it

### 1. Never render inventory a provider did not return

No synthetic fallback anywhere. An empty result renders an `error_card`:

```
reason_code:          "no_hotel_results"
blocking_constraints: ["Paris 2026-10-10 to 2026-10-14"]
alternatives:         ["flexible_dates", "widen_area", "fewer_rooms", "another_city"]
```

Reason codes in use: `no_flight_results`, `no_place_results`,
`no_hotel_results`, `no_activity_results`, `no_transfer_results`,
`transfer_endpoints_unknown`.

### 2. Do not call a provider until its real inputs exist

| Surface | Gate |
| :-- | :-- |
| places | region |
| hotels | region + **dates** |
| activities | region + **dates** |
| transfers | region + **date** + a resolvable airport **and** drop-off |
| flights | origin + destination + date |

A missing input renders `collect_missing` (or an `error_card` naming both
blockers, for transfers) — never a guess.

### 3. Offer relaxations; never apply one silently

A hard constraint the user stated is preserved. When it excludes everything,
the result set is emptied **on purpose** so the card can name the constraint
and offer alternatives. Keeping the excluded items would present them as if
they satisfied it.

## Where a default is still allowed

Not every default is a fabrication. The distinction is **disclosure and
overridability**:

| Default | Why it is legitimate |
| :-- | :-- |
| `default_origin: SFO` | A platform setting, disclosed, and any stated origin overrides it. |
| Transfer drop-off = city centre | The quote genuinely goes there, and the bot **says so**: "priced to Paris city centre… tell me your hotel address and I will re-quote." |

⚠ The transfer case is an **interim, not a solution** — a picked hotel stores
only `picked_hotel_id`, no coordinates, so there is nothing better to quote
against yet.
[ai-meta#293](https://github.com/noetl/ai-meta/issues/293).

The line: a default the user can see and override is a product decision. A
default presented as the user's own stated intent is a fabrication.

## Proving an empty-provider branch — use a positive control

This is the part most likely to be got wrong by a future change.

**Asking for a nonsense city proves nothing.** It gates at region and never
reaches the provider, so a clean run is a claim about **the gate**, not about
the render branch. And Google Places and HotelBeds do not return empty for a
real city on demand.

The method that works is a **positive control**: register the same playbook at
a throwaway catalog path with the provider list forced empty
(`hotels = []`), execute, and confirm the `error_card` renders with no
synthetic item. That is how all four surfaces were verified.

This is the reachability lens: *existence* of a branch is what a naive test
measures; whether it is *reached* is the question.

⚠ The probe used for #290 (`muno/playbooks/_probe-empty-results`) is still
registered on prod — `/api/catalog/delete` returns 403, correctly locked since
the soft-delete incident, so archiving needs an operator:
[ai-meta#294](https://github.com/noetl/ai-meta/issues/294).

## Guarding against regression

If you touch a render branch or a provider-call branch, check:

1. **No `or [{...}]` fallback** on a provider result list. `grep -n "synthetic"`
   over the playbook should return **comments only**.
2. **Every provider argument traces to a user-stated slot** or to a disclosed,
   overridable platform default. A `date.today() + timedelta(...)` inside a
   provider argument is the smell.
3. **A derived value is not stored in the same field as a stated one** without
   provenance. `check_out_date` held both "the user stated a range" and "we
   derived an end date"; every reader downstream had to guess. The fix was to
   store the provenance (`dates_explicit_range`), not to teach each reader a
   heuristic.
4. **An empty result renders an `error_card`**, verified by positive control —
   not by reasoning about the code.

## Related

- [Validating the travel flows](validating-the-travel-flows) — the runnable checks.
- [Flight use-cases](flight-use-cases) — the rules this property sits under.
- [Playbook: itinerary-planner](playbook-itinerary-planner) — the code.
- `agents/rules/representation-drift.md` in
  [`noetl/ai-meta`](https://github.com/noetl/ai-meta) — the general shape of
  "a copy that stopped agreeing with reality".
