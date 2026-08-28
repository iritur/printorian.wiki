# Order lifecycle

Fourteen states, nine of them visible to the customer. The table below is the
authority in `contexts/ordering/policies.py`; anything outside it is a bug rather than
a business decision, and is refused loudly rather than half-applied.

---

## The states

```mermaid
stateDiagram-v2
    direction LR
    [*] --> draft
    draft --> awaiting_payment
    awaiting_payment --> paid
    paid --> prep: needs slicing
    paid --> queued: prepared plate cached
    prep --> price_review: over tolerance
    prep --> queued
    price_review --> queued
    queued --> printing
    printing --> queued: remake
    printing --> post_production
    post_production --> quality_check
    quality_check --> post_production: finish again
    quality_check --> queued: reprint
    quality_check --> packing
    packing --> shipped
    shipped --> completed
    completed --> [*]
```

| State | Means | Customer sees it |
|---|---|---|
| `draft` | Being configured; nothing is owed | — |
| `awaiting_payment` | Priced and pinned, waiting for money | — |
| `paid` | Money settled. The farm may now spend | ✓ |
| `prep` | A human has to slice this before anything dispatches (ADR-0006) | ✓ |
| `price_review` | Sliced truth exceeded the quote beyond tolerance; held for a decision (ADR-0013) | ✓ |
| `queued` | Ready work, waiting for a machine | ✓ |
| `printing` | On a bed | ✓ |
| `post_production` | Finishing work on the floor | ✓ |
| `quality_check` | Awaiting inspection | ✓ |
| `packing` | Parcel being made up | ✓ |
| `shipped` | Handed to the carrier. The SLA clock stops here | ✓ |
| `completed` | Terminal | ✓ |
| `cancelled` | Terminal. Reachable only from `draft` and `awaiting_payment` | — |
| `refunded` | Terminal. Reachable from `paid` through `post_production` | — |

## The transition table

| From | May go to |
|---|---|
| `draft` | `awaiting_payment`, `cancelled` |
| `awaiting_payment` | `paid`, `cancelled` |
| `paid` | `prep`, `queued`, `refunded` |
| `prep` | `queued`, `price_review`, `refunded` |
| `price_review` | `queued`, `refunded` |
| `queued` | `printing`, `refunded` |
| `printing` | `post_production`, `queued` *(remake)*, `refunded` |
| `post_production` | `quality_check`, `refunded` |
| `quality_check` | `packing`, `post_production` *(finish again)*, `queued` *(reprint)* |
| `packing` | `shipped` |
| `shipped` | `completed` |
| `completed`, `cancelled`, `refunded` | — terminal |

**Note what is absent.** `packing` cannot be refunded and neither can `quality_check`:
by then the parts exist and the money question is a manager's, handled through the
payments path rather than by a state change. And nothing returns from `shipped` except
`completed` — the clock has stopped and the parcel is gone.

## Three derived properties, and what they gate

Rather than scattered `if status in (...)` checks, the enum carries three properties,
and each is used by something that would be wrong without it:

| Property | True for | Used by |
|---|---|---|
| `is_terminal` | `completed`, `cancelled`, `refunded` | `OPEN_STATUSES`, which is also the *predicate of the partial index* the order desk reads through — an index predicate disagreeing with the application's idea of "open" would silently stop matching |
| `is_paid` | everything except `draft`, `awaiting_payment`, `cancelled` | "cancelling from here owes the customer a refund" |
| `counts_against_sla` | paid, and not `shipped` / `completed` / `refunded` | the SLA sweep — the clock runs from payment until the parcel leaves |

## Who may move an order

The two paths are not equal:

- **The system moves it** as a consequence of work: intake, scheduling, telemetry, the
  post-production and packaging sweeps. Nobody clicks.
- **A person moves it** through `POST /orders/{id}/advance`, which requires
  `manage_order` — manager and owner only. That is the escape hatch for the cases the
  floor cannot express, and it goes through the same transition table.

Every transition writes an `order_events` row with the actor, the from-state and the
to-state. That table plus placement are the *only* two writers of order history, which
matters when reading [SLA and Variance](SLA-and-Variance) — the SLA credit is not among
them.

## What is pinned, and what is recomputed

| Pinned at checkout, never recomputed | Recomputed on every sweep |
|---|---|
| the `Breakdown` the customer agreed to | `orders.sla_credit` |
| `rate_snapshot_id` (a `RESTRICT` foreign key to the immutable rate bundle) | the queue position shown in the cabinet |
| `engine_version` | the promise's urgency on the floor boards |
| `promised_at` and the decay policy **code** | |

The right-hand column is deliberate: recomputing means a pass that runs twice, or a
process that dies mid-sweep, cannot double-count. The left-hand column is ADR-0020:
without a persisted rate snapshot, "we can reproduce this quote" is a claim nobody can
check.

**One known gap, stated plainly:** the order stores the policy *code*, not its numbers.
`POLICIES` holds the rates and they are re-read on every sweep, so editing `standard`
re-prices every promise not yet shipped. That is exactly what ADR-0020 exists to
prevent, surviving here because an unshipped order has no pinned breakdown to protect
it. Not fixed. See [SLA and Variance](SLA-and-Variance).

## Related

- Machine-level states: [Job Lifecycle](Job-Lifecycle)
- The money attached to each state: [Pricing](Pricing), [Payments](Payments)
- Where each state appears on screen: [Console Guide](Console-Guide)
