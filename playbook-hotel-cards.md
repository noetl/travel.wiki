# Playbook: hotel-cards

HotelBeds hotel search that returns the Muno **hotel-card** JSON shape the SPA
renders. Registered at catalog path `muno/playbooks/hotel-cards`.

Source:
[`playbooks/hotel-cards.yaml`](https://github.com/noetl/travel/blob/main/playbooks/hotel-cards.yaml).

## What it does

```
start → search_hotels → map_cards → final_result → end
```

`search_hotels` calls the registered provider
[`automation/agents/mcp/hotelbeds`](https://github.com/noetl/ops/blob/main/automation/agents/mcp/hotelbeds.yaml)
(tool `search_hotels`) and blocks for the real result; `map_cards` maps the
availability summary onto the card contract.

## The card contract

```jsonc
{
  "id": "h35024",
  "name": "Monterey Plaza Hotel & Spa",
  "stars": 4,
  "bedType": "Ocean View King",
  "price": "€675",                 // per night
  "breakfastIncluded": false,
  "image": "https://photos.hotelbeds.com/giata/bigger/...jpg",
  "__renderDetailCard": true,
  "location": "California Coast - CA",
  "rating": null,
  "ratingLabel": "",               // ⚠ product placeholder
  "pricePerNight": 675.21,
  "totalPrice": 2700.84,
  "nights": 4,
  "amenities": [],
  "description": "4-star in Monterey — Room Only rate",
  "category": "Premium",           // ⚠ product placeholder
  "rooms": [ { "id": "...-r1", "type": "Ocean View King", "price": "€675",
               "totalPrice": 2700.84, "sleeps": 2, "refundable": true,
               "image": "...", "rate_key": "..." } ]
}
```

### Where each field comes from

| Card field | Source |
|---|---|
| `id`, `name` | `code`, `name` |
| `stars` | first integer in `categoryCode` (`4EST`) or `categoryName` |
| `bedType`, `rooms[].type` | `roomName` of the cheapest bookable rate |
| `price`, `pricePerNight` | `minRate ÷ nights` |
| `totalPrice` | `minRate` (HotelBeds quotes the whole stay) |
| `nights` | `checkOut − checkIn` |
| `breakfastIncluded` | `boardName` / board code `BB` |
| `image` | Content-API photo path on the GIATA CDN |
| `location` | `destinationName` / `zoneName` |
| `rating` | first usable `reviews[].rate`, normalised to a /10 scale |
| `rooms[].refundable` | `rateClass` ≠ `NRF` |
| `rooms[].rate_key` | the short-lived bookable token, carried for a later book step |
| **`ratingLabel`**, **`category`** | **not derivable — product placeholders** |

## ⚠ The two product placeholders

`ratingLabel` (the sample maps `8.7` → `"Excellent"`) and `category` (the
sample shows `"Premium"`) are ranking/presentation decisions product owns and
has not made yet. They are computed by **one function and nothing else**:

```python
def _product_placeholder(rating, stars, min_rate):   # in map_cards
```

Every result also carries a machine-readable marker:

```json
"placeholder_fields": ["ratingLabel", "category"]
```

so a consumer can tell which fields are not product-decided. When the decision
lands, replacing that function body is the whole change. The open questions are
items 9–10 of
[`playbooks/travel-slm/implementation-plan.md` §5](https://github.com/noetl/ai-meta/blob/main/playbooks/travel-slm/implementation-plan.md)
(default sort orders, what "value"/"best" mean, how preference tags re-weight).

## Nothing on the card is invented

Where the provider cannot supply a field the card carries the **empty value**,
not a plausible-looking guess. This is a deliberate constraint, not an
oversight — a fabricated amenity or room price becomes a training label and a
user-visible claim.

Known limits, each a provider gap rather than a mapping bug:

| Field | Limit |
|---|---|
| `rooms[]` | HotelBeds availability surfaces **one** bookable rate per hotel through this provider (the cheapest), so the array has one real entry rather than a full room list. |
| `amenities` | Derived from `boardName` only. The facilities list lives in the Content API, which the provider does not expose. |
| `description` | Composed from real fields (stars, zone, board); the Content-API description is not exposed. |

A fuller `rooms[]` needs an additive passthrough in the shared provider. That
is deliberately **not** done here: the live itinerary-planner resolves that
provider at latest version, so changing it has blast radius beyond this page.

## Geolocation — prefer coordinates

The provider needs coordinates **or** a name in its own fallback table, and that
table holds six cities (`paris`, `miami`, `boston`, `new york`, `london` + IATA
codes). Anything else returns:

```
validation_error: could not resolve a geolocation: supply latitude/longitude or a known city
```

The first prod run hit exactly this with `"Monterey, California"` and returned
`count: 0` while the execution reported COMPLETED — the mapper surfaced it as
`provider_error: true` rather than emitting an empty card list silently. The
workload therefore defaults to explicit `latitude`/`longitude`, with `city` as
a label. Caller-supplied coordinates take precedence over the table.

## Credentials

By reference only. The provider reads the HotelBeds apikey/secret from GCP
Secret Manager (`hotelbeds-hotels-test`) using the worker pod's Workload
Identity. This playbook never sees or carries them.

The provider is pinned to the **TEST/SANDBOX** host `api.test.hotelbeds.com`;
no live booking is reachable from here.

## Dates are relative, never literal

The workload carries **no absolute date**. `check_in` / `check_out` default to
empty and the `resolve_dates` step derives the stay at execution time:

| knob | default | meaning |
| :-- | :-- | :-- |
| `check_in_offset_days` | `7` | default check-in is `today + 7` |
| `nights` | `4` | default stay length |

A caller-supplied `check_in` / `check_out` (YYYY-MM-DD) **wins and is forwarded
verbatim.** The step never rewrites a date the caller chose, so a bad explicit
date fails in the provider with the real reason rather than being silently
replaced by a plausible one. The step records which branch ran:

```json
"dates_source": {"check_in": "relative_default", "check_out": "relative_default"}
```

⚠ **Do not put a literal date back in the workload.** An absolute default is
correct only until it is not. `check_in: "2026-09-10"` shipped as a default and
at midnight on 2026-09-11 HotelBeds began refusing every availability call:

```
HTTP 400  INVALID_DATA: The check-in must be in the future.
```

Because the provider maps any failed call to an empty card list, the playbook
returned **zero hotels for every caller while still completing `COMPLETED`**,
and the user-facing message said "temporarily unavailable — try again in a
moment", which was never going to come true. See noetl/ai-meta#338.

The provider now rejects a past check-in itself, before the round trip, naming
the offending value. The bound is strictly **before today**: a same-day
check-in is accepted by HotelBeds (verified — HTTP 200), so it is not refused
here.

## Running it

```json
{
  "path": "muno/playbooks/hotel-cards",
  "payload": {
    "city": "Monterey, California",
    "latitude": 36.6002, "longitude": -121.8947, "radius": 25,
    "adults": 2, "rooms": 1, "children": 0, "limit": 5
  }
}
```

Omitting the dates is the normal case — they resolve to `today + 7` for four
nights. Pass `check_in` / `check_out` only when the caller actually chose them.

⚠ `children >= 1` currently fails: the provider omits the `paxes` element
HotelBeds requires per child (noetl/ai-meta#341). Leave `children: 0` until
that lands.

Read the **result**, not the status: check `count`, `provider_error`, and
`hotelbeds_env` before trusting the cards. A validated prod run returns
`count: 4`, `hotelbeds_env: "test"`, `provider_error: null`.

## Error taxonomy — which failures claim to be transient

A provider failure no longer always reads as temporary:

| class | statuses | message the caller shows | `code` |
| :-- | :-- | :-- | :-- |
| transient | transport/timeout, 5xx, 408, 429 | "Hotels are temporarily unavailable, please try again in a moment." | `availability_failed` |
| request | other 4xx | HotelBeds' own constraint, verbatim | `availability_rejected` |
| auth | 401 / 403 | the generic line (operator problem; detail must not reach the UI) | `availability_auth_failed` |

The full diagnostic stays in `_meta.error` for logs in every case. The reason
for the split: a 4xx is permanent, so retry advice is false **and** it hides
the constraint — which is how a stale date went a day without being diagnosed.

## Related

- [Playbook: itinerary-planner](playbook-itinerary-planner) — the live planner,
  which has its own bookable hotel flow.
- [Playbook: flight-planner](playbook-flight-planner).
- [Widget contract](widget-contract).
