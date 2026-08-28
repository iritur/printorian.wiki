# Job lifecycle

A **`Job`** is one plate on one printer — the atomic unit of machine work, and a
different thing from the customer's `Order`. An order has one or more jobs; a job that
fails is remade without the order going anywhere.

---

## The states

```mermaid
stateDiagram-v2
    direction LR
    [*] --> pending
    pending --> on_hold: over tolerance
    pending --> ready: plate attached
    on_hold --> ready: price settled
    ready --> assigned
    assigned --> ready: re-plan
    assigned --> dispatching
    dispatching --> ready: upload failed
    dispatching --> printing
    printing --> succeeded
    printing --> failed
    failed --> ready: remake
    succeeded --> [*]
```

| State | Means |
|---|---|
| `pending` | Created, waiting for an engineer to prepare a plate (ADR-0006) |
| `on_hold` | Sliced, but the truth cost more than the quote by more than the farm will absorb. Deliberately **not** `pending`: nothing is waiting to be sliced, somebody has to decide about money |
| `ready` | A plate exists. From here the scheduler may pick it up |
| `assigned` | The planner chose a machine; nothing has been sent yet |
| `dispatching` | Uploading and starting. Its own state because an upload that dies halfway must not look like either "queued" or "printing" |
| `printing` | The machine has confirmed it is running this job |
| `succeeded` | Off the bed, good |
| `failed` | Off the bed, not good — a remake returns to `ready` |
| `cancelled` | Terminal |

Two properties the rest of the system reads off the state:

- **`is_terminal`** — `succeeded`, `cancelled`.
- **`occupies_printer`** — `assigned`, `dispatching`, `printing`. This is what "the
  machine must be released from this job" means, and it includes `assigned`, because a
  plan that reserved a machine has to be undone if it is abandoned.

## Transitions worth explaining

| Transition | Why it exists |
|---|---|
| `on_hold → ready` | Released once the price is settled, or dropped. **It never goes back to `pending`** — the plate exists, and re-slicing it would not be the fix |
| `assigned → ready` | Re-planning. An assignment is a plan, not a commitment, until something has actually been sent to a machine |
| `dispatching → ready` | A failed dispatch. It is not a failed *print* — nothing was printed and no material was spent, so another machine can simply be tried |
| `failed → ready` | A remake. The order stays where it is; the job goes round again |

---

## Prepared plates, and why repeat orders are free of humans

Slicing is human-gated (ADR-0006) because no headless slicer the farm trusts produces
plate layouts an engineer would sign off. The cost of that decision is a person in the
path of every order — unless the output is cached.

```
PreparedPlate
  key:        (model digest, scale, material spec, printer profile, plate layout hash)
  file:       3MF / gcode blob in the object store
  truth:      exact print minutes, exact filament grams per slot, layer count
  provenance: sliced_by, sliced_at, slicer version, profile version
  status:     valid | stale (model or profile changed) | rejected
```

`plate_key` is content-addressed and carries a **unique constraint**, so two engineers
slicing the same configuration collapse to one row rather than racing. Because the model
half of the key is the file's SHA-256 rather than its name, two customers who upload the
same part under different names share one plate.

The consequence is the whole scaling argument of the system:

| | |
|---|---|
| First order of a configuration | prep queue → engineer slices → plate cached |
| Every later order of that configuration | fully automatic dispatch |

A plate goes **stale** when the model or the profile it was built against changes.
Stale is a status, not a deletion: what was printed from it stays explicable.

## Estimate sources

A job's numbers get better as truth arrives:

```
MeshHeuristic  →  PreparedPlate  →  Measured (actual telemetry)
```

Every step records an `EstimateVariance`, so the mesh heuristic can be calibrated
against real slicer output and the estimator gets measurably better over time. The
variance is also what decides `on_hold` versus `ready` — see
[SLA and Variance](SLA-and-Variance).

## Job history

`job_events` records every status move with an explicit **`sequence`** column, and that
column is not decoration. Job ids are UUIDv7 and order only to the millisecond, and a
job routinely passes three statuses inside one — `ready → assigned → dispatching`. A
sort on the id alone would show them in an arbitrary order. The same applies to
`order_events`.

Elsewhere in the codebase the rule is: a sort under a `LIMIT` decides *membership*, so
it needs a second term; a sort that returns a whole set for a screen to render decides
only presentation, and a second term there is churn. The idiom and the argument live in
`core/pagination.py`.

## API surface

| Endpoint | Purpose | Permission |
|---|---|---|
| `GET /jobs/prep-queue` | What is waiting for an engineer | `view_production` |
| `GET /jobs/wait-list` | Jobs with no eligible machine, and why | `view_production` |
| `GET /jobs/plates/find` | Look up a cached plate by key | `view_production` |
| `GET /jobs/{id}` | One job | `view_production` |
| `GET /jobs/{id}/decisions` | Every assignment decision, winners and losers | `view_production` |
| `POST /jobs/{id}/plate` | Attach a prepared plate | `prepare_plate` |
| `POST /jobs/{id}/release` | Release a job held in price review | `manage_order` |

## Related

- How a `ready` job becomes an `assigned` one: [Scheduling and Dispatch](Scheduling-and-Dispatch)
- What happens after `succeeded`: [Post-Production and Packing](Post-Production-and-Packing)
- The machine side: [Fleet and Drivers](Fleet-and-Drivers)
