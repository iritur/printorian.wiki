# Customer workflow

The path a customer takes from "I have a model" to "the parcel arrived", and what the
system is doing at each step. The staff side of the same pipeline is
[Farm Workflow](Farm-Workflow); the state machine underneath is
[Order Lifecycle](Order-Lifecycle).

---

## The whole journey

```mermaid
flowchart LR
    A[choose or upload<br/>a model] --> B[configure<br/>material · colour · scale<br/>finishes · quantity · rush]
    B --> C[transparent price<br/>with per-option deltas]
    C --> B
    C --> D[register · address]
    D --> E[pay]
    E --> F[watch the cabinet<br/>nine visible stages]
    F --> G[parcel ships]
```

---

## 1. Choose a model, or bring one

Two entrances, one outcome — a `ModelAsset`:

- **The catalogue.** Staff-curated models with categories, suitability and a size
  class. Browsing is public; no account is needed to get a price.
- **An upload.** STL and other supported meshes. The file is analysed on the way in —
  volume, bounding box, triangle count, manifold check — and the result is what the
  quote is computed from.

The upload is **content-addressed by SHA-256**. Uploading a file the farm already holds
costs one hash and no disk, and — quietly important — it means two customers who upload
the same part under different names share the same cached
[prepared plate](Job-Lifecycle#prepared-plates-and-why-repeat-orders-are-free-of-humans)
later on.

Mesh analysis is real work, so it runs off the event loop in a bounded thread pool. A
model with a problem is *reported*, not silently repaired: an estimate computed from a
mesh nobody could verify would be a number the farm did not measure.

## 2. Configure it

| Option | What it changes |
|---|---|
| **Material** | By type (PLA, PETG, ABS…), or by *usage scenario* — the system recommends from properties and what is actually in stock |
| **Colour** | One, or up to four for multicolour. More than one requires an AMS machine downstream |
| **Scale** | A resize adds engineering labour as its own priced line |
| **Finishes** | Support removal, sanding, priming, painting, polishing, assembly — each with its own time norm and consumables |
| **Quantity** | A tiered discount ladder: every step down the ladder is cheaper per unit |
| **Rush** | Both a price uplift **and** a scheduling priority. It is not a label |
| **Delivery** | Pickup, courier or freight. Pickup has no shipping line at all — not a zero one |

Everything here becomes a `Configuration` on an `OrderLine`, and a `PriceSpec` for the
engine.

## 3. See the price, and why it is that price

The quote is not a number, it is a **`Breakdown`**: a list of typed line items, each
carrying its *basis*, so the screen can explain itself without re-deriving anything.

```
Труд · надзор за печатью      1 680,00 ₽      4,2 ч × 400 ₽/ч
```

Because the engine is a pure function, comparing two configurations is subtraction
rather than a second implementation:

```
diff(price(spec_a, rates), price(spec_b, rates))  →  +120 ₽ labour, −260 ₽ material
```

That is what makes the configurator's per-option deltas trustworthy. Full detail —
every line code, the order of operations, the discount ladder and the loyalty tiers —
is on [Pricing](Pricing).

**Logistics may be undefined until you have an address.** The engine omits what does
not apply rather than printing a nought the customer has to interpret.

## 4. Register and pay

Registration is ordinary: an email, a password, and a `CustomerKind` — `person` or
`company`. That is **not a role**; it decides which payment methods and which documents
apply, because an individual pays by card and a company is invoiced and needs the
invoice to carry its own name.

Payment goes through a provider adapter — YooKassa, T-Pay, `manual`, or `mock` in
development. The order moves `awaiting_payment → paid` on a settled payment, and only
then does the farm start spending anything. See [Payments](Payments).

At checkout, three things are pinned to the order and never recomputed:

- the **`Breakdown`** the customer agreed to,
- the **`rate_snapshot_id`** — a foreign key to the immutable bundle of every rate used,
- the **`engine_version`**.

That is what makes the quote reproducible years later, and what stops a rate change
next month from silently re-pricing an order placed today (ADR-0020).

## 5. Watch it happen

The cabinet shows the pipeline as **nine customer-visible stages**, a queue position
while the job is waiting, and the promised delivery moment.

```
paid → prep → queued → printing → post-production → quality check → packing → shipped → completed
```

Two states exist because reality demanded them, and the customer sees them:

- **`prep`** — a human has to slice this before anything can be dispatched. On a repeat
  of a configuration the farm has already sliced, the cached plate makes this
  instantaneous.
- **`price_review`** — the sliced truth exceeded the quote beyond tolerance, so the
  order is held for a decision rather than silently costing the farm money or silently
  overcharging the customer.

Progress arrives over a WebSocket. What crosses it is an *invalidation*: the page is
told something went stale and asks for it again, so a dropped frame costs a refetch
rather than leaving the screen quietly wrong.

## 6. Late means cheaper — automatically

The delivery promise lives on the order as `promised_at` plus a named decay policy. A
worker sweeps every order past its promise that still owes work and **recomputes**
`orders.sla_credit` — recomputed rather than accumulated, so a pass that runs twice
cannot double-count. The clock stops when the parcel leaves: the credit is frozen at
`shipped`.

| Policy | Grace | Per full day late | Cap |
|---|---|---|---|
| `standard` | 12 h | 5 % of the total | 30 % |
| `strict` | 2 h | 10 % | 50 % |
| `none` | — | 0 % | 0 % |

The credit is **not** a line in the breakdown and cannot be — the breakdown is pinned at
checkout. It settles in two places instead: revenue reads net it off, and where the
order is already paid it can be returned through the payment provider. Details, and the
two honest gaps in it, are on [SLA and Variance](SLA-and-Variance).

## 7. The account

Beyond orders, the cabinet carries: profile, the loyalty ladder and progress up it,
addresses, uploaded models, receipts and billing documents, notification preferences,
active sessions (each revocable), a CSV export of orders, a full data export, and
account closure.

| Tier | Reached at lifetime spend | Discount |
|---|---|---|
| `standard` | 0 ₽ | 0 % |
| `silver` | 100 000 ₽ | 4 % |
| `gold` | 300 000 ₽ | 8 % |

A negotiated tier — a contract with one customer — is expressible in exactly the same
terms as an earned one, because the engine takes a `CustomerTier` and knows nothing
about ladders.

---

**Next:** [Storefront Guide](Storefront-Guide) for the screens themselves ·
[Order Lifecycle](Order-Lifecycle) for the states and who may move them
