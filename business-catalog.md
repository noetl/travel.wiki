# The business catalog (Firestore)

The travel domain's **business catalog** — items, categories, attributes, images,
bundles, reservations — lives in **Google Firestore** and is read from playbooks
through the Firestore MCP connector.

It is **not** the NoETL internal catalog, and keeping those apart is the point of this
page.

## Two catalogs, one word

| | **internal catalog** | **business catalog** — this page |
| :-- | :-- | :-- |
| holds | NoETL's own objects: `playbook`, `credential`, `mcp`, `agent`, `memory`, `subscription` | domain data: items, categories, attributes, images, bundles, reservations |
| storage | **EHDB only.** No external datastore, ever. | **Firestore** — this domain's choice; another domain could pick anything |
| interface | `/api/catalog/*` on the NoETL server | a **playbook step**, under that playbook's policy block |
| scales with | how many things NoETL knows about | how much domain data a tenant has |
| owned by | the platform | this application |

> **The internal catalog holds the playbook that reads the business data. It never
> holds the business data.**

Nothing on this page goes into EHDB. A domain entity registered in the internal
catalog is a defect, not an optimisation.

The pattern itself is not new — see
[Business data via playbooks](business-data-via-playbooks). This page is about the
*catalog-shaped* slice of it: a model with entity types, a taxonomy, attributes and
relations, rather than one document per conversation.

## The connector already exists — do not build one

| | |
| :-- | :-- |
| connector | `automation/agents/mcp/firestore`, a playbook in [noetl/ops](https://github.com/noetl/ops/blob/main/automation/agents/mcp/firestore.yaml) |
| registered | **version 11** in the prod catalog |
| transport | `kind: python` + `urllib` against **Firestore REST v1**, hand-rolled value encoding so the worker image needs no `google-cloud-firestore` dependency |
| auth | **Workload Identity / ADC** — the worker's own service-account token from the GKE metadata server. No key, no secret, nothing in the keychain. |
| project | `shastaratech-noetl-prod`, database `(default)`, `us-central1` |

Ten tools: `get_doc` · `set_doc` · `delete_doc` · `query_collection` · `append_event` ·
`replay_events` · `batch_get_docs` · `batch_set_docs` · `batch_append_events` ·
`batch_write`.

⚠ **There is no `firestore` tool kind, and `agent` is not a tool kind either.** The
server's `ToolKind` enum has 25 variants; `agent` is in the explicit reject list. An MCP
provider is reached as a child playbook:

```yaml
tool:
  kind: playbook
  path: automation/agents/mcp/firestore
  payload:
    method: tools/call
    tool: get_doc
    arguments: { path: "catalog/items/{{ workload.item_id }}" }
```

### What the connector cannot do

Measured against the registered v11 implementation, not its docstrings. The model is
designed to stay inside these; see
[noetl/ai-meta#451](https://github.com/noetl/ai-meta/issues/451).

| limit | consequence |
| :-- | :-- |
| `where` is AND-only over `=` `<` `<=` `>` `>=` `array-contains` | no `in`, no `array-contains-any`, no `!=`, no `OR` — one category per query |
| the query is built without `allDescendants` | **no collection-group queries**; a subcollection is queryable only under a known parent |
| `limit` caps at 500 with **no cursor** | a collection over 500 documents cannot be fully read, and the reply carries no `has_more` |
| `delete_doc` does not recurse | **no cascade** |

### Two response shapes, and they differ

A real source of silent bugs:

- `query_collection` → `{collection_path, count, documents: [...]}`
- `batch_get_docs` → `{count, succeeded, failed, results: [...], by_path: {...}, errors: []}`

Reading `documents` off a `batch_get_docs` reply yields an **empty join**, which is
indistinguishable from "no item has a translation". `scripts/business_catalog_items_test.py`
carries a RED control for exactly this.

## The model

The entity/relation shape is borrowed from a relational catalog **structurally** — one
polymorphic entity, an EAV collapse, a self-referencing taxonomy, localization split out
by language. Not its tables: Firestore has no joins, no foreign keys and no recursive
queries.

```text
catalog/
  items/{item_id}                 ← the polymorphic entity
    content/{lang_code}           ← localized text, one doc per language
    images/{image_id}
    units/{unit_id}
  categories/{category_id}
    content/{lang_code}
  category_types/{id}/content/{lang_code}
  attributes/{id}/content/{lang_code}
  reservations/{reservation_id}
  languages/{lang_code}
  currencies/{code}/history/{effective_at}
```

Everything sits under `catalog/` so it never collides with the planner's conversational
state (`chat_threads/`, `users/`).

Three adaptations worth knowing:

- **A recursive CTE becomes a materialised ancestor array.** `items.category_ids` holds
  the whole closure and `categories.ancestor_ids` the path, so "everything under Beach"
  is one `array-contains` instead of a walk Firestore cannot do. The cost is rewriting
  affected documents when the taxonomy moves.
- **Localization is `items/{id}/content/{lang_code}`** — the document id *is* the
  language, so a localized read is a `get_doc` at a computed path, no query and no
  index. `available_langs` is denormalised onto the parent so the fallback decision
  needs no extra read, because collection-group queries are unavailable.
- **`attrs` is a map, not a subcollection** — Firestore auto-indexes `attrs.<key>`, so
  the EAV rows arrive with the parent in one read. The 1 MiB document ceiling is the
  bound.

## Relations: three shapes, and no integrity

| relational | Firestore | when |
| :-- | :-- | :-- |
| FK column | a **field holding an id or path** | the child is read on its own (`reservations.item_id`) |
| FK + "find the many side" | a **denormalised array on the many side** | the query "all X for this Y" must work (`items.category_ids`) |
| FK with a dependent lifetime | a **subcollection** | the child is meaningless alone (`items/{id}/content/{lang}`) |

⚠⚠ **Firestore enforces none of it.** No `REFERENCES`, no cross-document `NOT NULL`, no
`ON DELETE`. So `nullable` and cardinality are advisory, and **`on_delete: cascade` must
be written as playbook steps** — `delete_doc` deliberately does not recurse, and an
orphaned subcollection is invisible to every query under its deleted parent while still
billed and readable by path. **Prefer soft delete** (`status: "archived"`), matching the
platform's own `POST /api/catalog/restore` posture.

## ⚠ Composite indexes are a prerequisite, not a side effect

Measured 2026-10-07 on `shastaratech-noetl-prod`: **zero** composite indexes deployed,
and the repo had **no index declaration file at all** — `firestore.rules` governs client
access and says nothing about indexes. Every query in this model needs one, and without
it the query fails at request time.

`firestore.indexes.json` in `noetl/travel` declares the six. Applying it is a separate
act:

```bash
firebase deploy --only firestore:indexes --project shastaratech-noetl-prod
```

## Where the code is

| | |
| :-- | :-- |
| design | `docs/architecture/business-catalog-firestore.md` |
| worked read path | `playbooks/catalog/items/list.yaml` |
| index declaration | `firestore.indexes.json` |
| guard | `scripts/business_catalog_items_test.py` — 29 checks, runs the playbook's own embedded code, no network; gated by the `playbook tests` workflow |

## Related

- [Business data via playbooks](business-data-via-playbooks) — the general pattern this
  is an instance of.
- [Playbook: calendar/list](playbook-calendar-list) — the other Firestore read playbook.
- [Adapting for your domain](adapting-for-your-domain) — swapping Firestore for another
  backend is a playbook edit, which is the payoff of keeping the business catalog out of
  the platform.
