# SLA and variance

Two rules about the gap between what was quoted and what turns out to be true. One is
about **time** — the farm was late, so the customer pays less. The other is about
**cost** — the sliced truth exceeded the estimate, so somebody decides before anything
prints.

Both exist because slicing happens *after* checkout, and both are designed rather than
handled case by case.

---

## Part 1 — the estimate-to-actual variance

Because slicing is human-gated and happens after payment, the price is quoted from a
mesh heuristic and the truth arrives later:

```
EstimateSource:  MeshHeuristic  →  PreparedPlate  →  Measured (actual telemetry)
```

**The rule.** When the prepared plate's cost exceeds the quoted cost by more than
`price_variance_tolerance` (default **15 %**), the job does **not** dispatch. It routes
to `price_review` with the delta shown.

| Case | What happens |
|---|---|
| Within tolerance | The quote is binding. The farm absorbs the difference and the job dispatches |
| Over tolerance | Job → `on_hold`, order → `price_review`. A manager releases it or refunds |

Within tolerance the quote is binding *in both directions* — the farm does not
retroactively charge more, and it does not quietly hand back a windfall either.

**Every variance is recorded** as an `EstimateVariance` row, which is what lets the mesh
heuristic be calibrated against real slicer output. The estimator gets measurably better
over time instead of being tuned by opinion.

Two honest notes on this path:

- A **cache hit still routes through prep**, even though nothing needs slicing. Attaching
  a plate writes an `EstimateVariance` whose `prepared_cost` is `NOT NULL`, and nothing
  prices a plate yet — writing a zero would record "the estimate was perfect" for a
  variance nobody measured.
- `EstimateVariance` is **persisted and not yet served** to any screen
  ([#39](https://github.com/iritur/printorian/issues/39)). The data is being collected;
  the calibration view is not built.

**Releasing a review.** `POST /jobs/{id}/release` requires `manage_order`. The setting
`sla.price_review_role` names which role the farm expects to do it — manager by default,
owner or engineer if the farm prefers.

---

## Part 2 — the delivery promise, and what being late costs

The scenario asks that a customer kept waiting gets a cheaper model. Expressing that as
a **named, capped policy** means the discount is predictable and cannot quietly grow
without bound on one badly stuck order.

The promise lives on the order itself — `promised_at` plus a decay policy *code*. It is
three columns, not an aggregate: an order has at most one promise and one credit figure,
so a second table buys no cardinality, and it would cost the ceiling —
`sla_credit <= total` is a CHECK constraint PostgreSQL enforces only because the credit
sits on the same row as the total.

### The policies

| Policy | Grace | Per full day late | Cap |
|---|---|---|---|
| `standard` | 12 h | 5 % of the total | 30 % |
| `strict` | 2 h | 10 % | 50 % |
| `none` | — | 0 % | 0 % |

Nothing accrues inside the grace window — a few hours late is not a discount. The cap
exists because without one a stalled order eventually costs more than it earns.

### How it is computed

`workers/sla.py` sweeps every 300 s. It finds each order past its promise that still
owes work — `counts_against_sla`, meaning paid and not yet shipped, completed or
refunded — and **recomputes** `orders.sla_credit` from the promise, the policy and the
total.

**Recomputed rather than accumulated**, so a pass that runs twice or a process that
restarts mid-sweep cannot double-count. There is no accrual ledger, and there is nothing
to reconcile.

**The clock stops when the parcel leaves.** The credit is frozen on the transition to
`shipped`, and no later sweep touches it.

### Where the credit settles

The credit is **not** a line item in the breakdown and cannot be one: the breakdown is
pinned at checkout and never recomputed (ADR-0002, ADR-0020), so a figure that grows
*after* payment has nowhere to live inside it. It settles in two places instead:

- **Revenue reads net it off** — `Order.total - Order.sla_credit`, in
  `ordering/finance.py`.
- **Where the order is already paid**, `PaymentsService.refund_sla_credit` returns
  exactly the outstanding amount through the payment provider.

Predictable and capped, rather than an ad-hoc discount somebody applies by hand.

### Two gaps, stated plainly

The word "audited" is avoided here deliberately, and one paragraph of the architecture
document once claimed the opposite. Both of these are real and neither is fixed:

**1. The SLA credit is not audited.** The sweep overwrites `orders.sla_credit` in place.
`refresh_sla_credit` writes no `order_events` row — the only two writers of that table
are placement and status transition — and the `SlaCreditAccrued` event it publishes on a
change goes to the in-process bus, whose sinks persist nothing. **No prior value of the
credit survives anywhere.** On a money path that is a gap, not a design.

**2. The order does not pin the terms it was sold under.** Only the policy *code* is
stored. `POLICIES` holds the rates and `_credit_for` re-reads them on every sweep, so
editing `standard` re-prices every promise not yet shipped, at the new rate, on the next
pass. That is precisely the trap ADR-0020 was written about, surviving here because an
unshipped order has no pinned breakdown to protect it. Persisting the parameters
alongside the code is the fix, and it is not done.

If you are changing an SLA policy on a running farm, know that it applies retroactively
to every order still in flight.

---

## Configuration

Console → Settings → SLA:

| Setting | Default |
|---|---|
| `sla.promise_buffer_percent` | 40 |
| `sla.min_lead_hours` | 24 |
| `sla.rush_lead_hours` | 18 |
| `sla.percent_per_day` | 5 |
| `sla.max_percent` | 30 |
| `sla.sla_sweep_seconds` | 300 |
| `sla.sla_auto_refund` | true |
| `sla.price_variance_tolerance` | 15 (%) |
| `sla.price_review_role` | `manager` |

## Related

- [Order Lifecycle](Order-Lifecycle) — where `price_review` sits and what it may become
- [Pricing](Pricing) — the breakdown the variance is measured against
- [Payments](Payments) — how a credit is actually returned
