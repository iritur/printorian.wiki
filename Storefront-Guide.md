# Storefront guide

The customer-facing SPA (`frontend/apps/web`). Its bundle is served from internet
hosting, which reverse-proxies `/api` back to the farm — so it is **same-origin with the
API** and uses the same session cookie. That machine holds no data at rest.

Dev server: **http://localhost:5173** (`run_web.bat`).

---

## The screens

| Screen | Path | Needs an account |
|---|---|---|
| Promo / home | `/STORE/HOME` | no |
| Catalogue | `/CATALOG/LOCAL.LIBRARY` | no |
| Configurator | `/STORE/CONFIGURATOR` | no |
| Checkout | `/STORE/CHECKOUT` | yes |
| Cabinet — order tracking | `/CABINET/ORDERS` | yes |
| Account | `/CABINET/ACCOUNT/…` | yes |
| Journal — index and post | `/JOURNAL/REPORTS` | no |

Browsing and **getting a price** need no account. Registration is required to check out,
and an address is required before logistics can be priced at all.

## Catalogue

Staff-curated models with categories, suitability tags and a size class, plus sorting
and filters. Picking one hands its `ModelAsset` to the configurator.

Curation happens in the console (`manage_library`); the storefront is read-only here.

## Configurator

Four steps plus a live quote, and the quote updates as you move:

| Step | What it sets |
|---|---|
| **Material** | By type, or by usage scenario — the recommender maps a use case to material properties and then to specs **actually in stock** |
| **Colour** | One, or up to four for multicolour. More than one requires an AMS machine downstream, which the scheduler will enforce |
| **Size** | Scale. A resize adds an engineering-labour line |
| **Finish** | Support removal, sanding, priming, painting, polishing, assembly |

Plus quantity, rush, and the delivery method.

**Uploading your own model.** Drop an STL (or another supported mesh) into the model
well. The file is analysed on the way in — volume, bounding box, triangle count,
manifold check — and that analysis is what the quote is computed from. A problem is
reported, not silently repaired.

The upload is content-addressed: uploading a file the farm already holds costs one hash
and no disk.

**The 3D viewer** renders the mesh so you can confirm you configured the part you meant
to.

## The price panel

Not a number — a **breakdown**. Every line carries its basis:

```
Материал · филамент       842,00 ₽     168 г × 5,01 ₽/г
Труд · надзор за печатью  1 680,00 ₽   4,2 ч × 400 ₽/ч
Логистика · упаковка         40,00 ₽   1 × 40 ₽
```

Change an option and the panel shows the **delta** — "+120 ₽ labour, −260 ₽ material" —
which is honest subtraction between two runs of the same pure function, not a second
implementation of the arithmetic.

Pickup shows **no shipping line at all**, not a zero one. Logistics may read as undefined
until an address exists.

Everything about the engine: [Pricing](Pricing).

## Checkout

Delivery method and address, payment method, then the gateway. On a settled payment the
order moves to `paid` and the farm starts work.

Three things are pinned to the order at this moment and never recomputed: the breakdown,
the `rate_snapshot_id`, and the `engine_version`. A rate change next month does not
re-price an order placed today.

See [Payments](Payments) for what each method does.

## Cabinet — watching the order

The pipeline as **nine visible stages**, plus:

- **Queue position** while the job is waiting for a machine.
- **The promised delivery moment**, and the credit accrued if it has passed.
- A per-order history.

Two stages are worth explaining to a customer who asks:

- **`prep`** — a person is slicing this. On a repeat of a configuration the farm has
  sliced before, it is instantaneous, because the plate is cached.
- **`price_review`** — the sliced truth cost more than the quote by more than the
  tolerance, so the order is held for a decision rather than being silently absorbed or
  silently re-charged.

Updates arrive over a WebSocket as **invalidations**: the page is told something went
stale and asks for it again, so a dropped frame costs a refetch rather than leaving the
screen quietly wrong.

## Account

| Section | What is there |
|---|---|
| Profile | Name, contact, `person` or `company` |
| Loyalty | The ladder, current tier, progress to the next |
| Orders | History, and a CSV export |
| Addresses | Multiple, with a default |
| Models | Everything uploaded, with the file downloadable |
| Billing | Receipts and documents |
| Notifications | Preferences |
| Security | Password change; **active sessions, each revocable**, or all at once |
| Data | A full export, and account closure |

The loyalty ladder:

| Tier | From lifetime spend | Discount |
|---|---|---|
| `standard` | 0 ₽ | 0 % |
| `silver` | 100 000 ₽ | 4 % |
| `gold` | 300 000 ₽ | 8 % |

## Journal

The farm's public reports — index, posts, and an **RSS feed** at `/journal/rss`, plus
subscribe and unsubscribe by token. Written in the console by anyone with
`manage_journal`.

## Language

RU and EN throughout. The backend returns **codes and structured data**; every label
comes from the client's message catalogue (ADR-0012), so no user-facing string is
hardcoded server-side. A pricing line code with no RU **and** EN label fails a test.

## Two things to know as an operator of this app

**Quotes are rate-limited.** `POST /pricing/quote` takes an optional actor, so it is
reachable without signing in, and every call parses a mesh. The default ceiling is 30
per minute; uploads are 10 per minute.

**Request bodies are refused by size at the ASGI layer**, before anything buffers them —
default 200 MB, with a per-customer storage quota of 2 GB *displayed but not enforced*.
Refusing a quote mid-configuration is the wrong UX; growth is bounded by
`model_retention_days` (default 180) instead.

## Related

- [Customer Workflow](Customer-Workflow) — the journey these screens implement
- [Console Guide](Console-Guide) — the other app
- [Configuration](Configuration) — the limits above, and where they are set
