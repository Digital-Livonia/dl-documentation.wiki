# How search works on dl.tlu.ee

The full technical reference lives in the app repo:
**[`docs/search-architecture.md`](https://github.com/Digital-Livonia/dl-app/blob/master/docs/search-architecture.md)**
(entry points, the Directus pipeline, coverage by field type, known gaps,
the testing plan). This page is the shorter, editor-facing version.

---

## What the search boxes do

| Where | What it searches |
|---|---|
| **Global search** (`/search`) | every dataset registered in the `databases` collection (see below), collection by collection, **plus** an ETERA hit count as a separate tile |
| **Type search** (`/databases/search`, `/parchments/search`, …) | the same, limited to one section |
| **A dataset's list/grid page** (`/databases/<name>?query=`) | just that dataset (or view) |
| **Texts** (`/texts`) | ETERA only (external) |
| **Inside the image viewer** | IIIF full-text search over that document's OCR (ETERA's service) |

Results appear **progressively** — each dataset shows its hits as soon as it
responds, rather than waiting for the slowest one. The ETERA count comes in on
its own and never holds the rest up.

## What a query actually matches

For each dataset, the search builds an `OR` over its **preset fields**:

- **plain text fields** (`string`, `text`) — substring, case-insensitive
- **whole numbers** — exact match, only when you typed a number
- **`search_index`** — a hidden per-collection column that holds the flattened
  text of that record's **repeater / multi-select / tag fields** (name
  alternatives, Dublin Core metadata, bindings, …). Kept in sync automatically
  by the `directus-extension-search-index` hook. This is what makes JSON-field
  content findable.

### Not (yet) searched

Anything that isn't a plain text column **on the record itself** is currently
invisible to search:

- **Translated text fields** — a collection's `..._translations` sub-table.
  Object location (`objects` → Location / "Asukoht"), and any other translatable
  text, cannot be found. Searching e.g. *Rundāle loss* returns nothing.
- **Classifier values reached through a relation** — occupation
  (`hasOccupation`), role (`hasRole`), anything whose label lives in
  `options` → `translations` → `option_value`. The data is there; the site
  doesn't query it. So "find everyone whose occupation is *habemeajaja*" does
  not work.
- **OCR / annotation text** in the main site search (it *is* searchable inside
  the image viewer).
- **Dates, geometry, booleans, files.**

Repeater / multi-select / tag fields **are** searched, but only on the
collections that have been set up with `search_index` (see below).

All of the above is what the planned unified `search_documents` index will
fix — see
[`docs/TODO.md`](https://github.com/Digital-Livonia/dl-app/blob/master/docs/TODO.md).

---

## Making a dataset searchable

### The `databases` registry

The `databases` collection is the list of browsable datasets — one row per real
collection or per filtered **view**. Its **`status`** decides where the dataset
is surfaced (this is web-app visibility only; the Directus API is governed by
roles/policies). The item pages (`/databases/<name>`) work whenever the row
exists — `status` controls *discovery*:

| `status` | `/databases/<type>` grid | search |
|---|---|---|
| `draft` | — | — |
| `published` | ✓ | ✓ |
| `unlisted` | — | ✓ | ← reached from the nav menu, not the grid (e.g. `people`) |
| `archived` | — | — |

### Steps for a new collection

1. Add a `databases` row: `name` = the collection or view name, the right
   `type`, and `status`:
   - `published` — in the grid **and** in search;
   - `unlisted` — in search only, reached from the nav menu.
2. Add the fields users should find to a **preset** (`list`, `grid`, or `detail`).
   Plain text fields are then searched automatically.
3. A **view** is searched with its own filter applied — a record that doesn't
   match the view's filter won't be found through it. If every record should be
   reachable, also register the base collection as its own row.

### Making a repeater / multi-select / tag field searchable

Those are stored as JSON and can't be matched directly. They go through the
`search_index` mechanism:

1. Create a `search_index` field on the collection — `text`, interface
   *input-multiline*, **hidden**, **readonly**.
2. Grant the **public policy** read access to that field (missing this returns a
   403 on the whole search — it's a known trap).
3. Add the collection and its JSON field names to `src/config.js` in
   [`directus-extension-search-index`](https://github.com/Digital-Livonia/directus-extension-search-index).
4. Redeploy the hook (that repo's **Deploy** action → `dev`, then `prod`) and run
   its `scripts/backfill.js` against each environment so existing records get a
   value.

New records fill `search_index` automatically from then on.

---

## Configuring a collection's presets

See [Presets](Presets) and [Views](Views).
