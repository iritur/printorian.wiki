# Farm workflow

What happens on the floor between a paid order and a parcel on the van, who does each
step, and which parts happen without anybody clicking anything.

The customer's view of the same pipeline is [Customer Workflow](Customer-Workflow).

---

## The spine

```mermaid
flowchart LR
    P[paid order] -->|intake sweep| J[jobs created]
    J -->|engineer slices| R[plate ready]
    R -->|scheduler| A[assigned]
    A -->|driver upload| D[printing]
    D -->|telemetry| F[succeeded]
    F -->|postproduction sweep| T[finishing tasks]
    T --> Q[QC]
    Q -->|passed| K[packing]
    K --> S[shipped]
```

Three of those arrows are **sweeps**, not buttons: intake, scheduling and the creation
of finishing tasks. Each is *reconciling* rather than reactive — it asks "what is in a
state that needs work?" rather than reacting to a message. A tick missed during a
restart costs latency and never an order.

---

## 1. Intake — a paid order becomes jobs

`workers/intake.py`, every 30 s by default.

It asks which paid orders have no jobs yet, and makes them. Two behaviours are
deliberate and surprise people:

- **A cached plate still routes through prep.** Attaching a plate writes an
  `EstimateVariance` whose `prepared_cost` is `NOT NULL`, and nothing prices a plate
  yet — a zero there would record "the estimate was perfect" for a variance nobody
  measured.
- **A line whose asset digest will not resolve refuses the whole order.** A job with an
  asset but no `model_hash` would slice, print and ship correctly, and then quietly
  send every repeat of that configuration back through an engineer for ever, because
  `plate_key` can never match it.

## 2. Prep — the human gate

Screen: **Prep queue** (`/PRODUCTION/PREP.QUEUE`). Permission: `prepare_plate`
(engineer and above).

An engineer downloads the model, slices it in the real slicer, and uploads the result.
That result is a **`PreparedPlate`** — the exact print minutes, the exact filament grams
per slot, the layer count, and provenance: who sliced it, when, with which slicer and
profile version.

The plate is cached under a content-addressed `plate_key` over
*(model, scale, material, printer profile, layout)*. **This is the single most important
structural idea in the system**: first order of a configuration is manual, every later
order of the same configuration dispatches automatically. Without it, human-in-the-loop
scales linearly with order volume and the farm stops being a farm.

If the sliced truth costs more than the quote by more than the tolerance (default 15 %),
the job goes `on_hold` and the order goes to `price_review` instead of `queued`. Nothing
dispatches until somebody decides. See [SLA and Variance](SLA-and-Variance).

## 3. Scheduling and dispatch — no person in the path

`workers/scheduler.py`, every 30 s, and additionally woken by `job.ready`,
`printer.became_free` and fleet state changes, so a machine that finishes a second after
a tick does not idle for the rest of it.

The planner filters on hard constraints, orders the ready work, scores the eligible
machines, and either assigns or wait-lists with a reason. Every decision writes an
`AssignmentDecision` — the candidates, why each was rejected, the winning score
components — so "why did job #4127 go to P1S-03?" is answerable from the database.

Dispatch then uploads the plate to the machine and starts it. `dispatching` is its own
state on purpose: an upload that dies halfway must not look like either "queued" or
"printing".

Full detail: [Scheduling and Dispatch](Scheduling-and-Dispatch).

## 4. Printing — watched, never assumed

`workers/telemetry.py`, every 5 s, asks every reachable machine what it is doing. The
two printer-touching loops share a **driver pool** that keeps connections alive between
passes; rebuilding a driver per tick would reconnect per tick, and on a fifty-machine
farm that is a reconnect storm.

An unreachable machine is **recorded offline and raises an alert**. It is never left
showing a stale happy state, and no value is ever invented to fill the gap. That is
ADR-0007, and it is the rule most worth defending: a system that fails into fiction can
hide a non-functional core indefinitely.

A failed print is not the end of the order — a remake re-enters the queue.

## 5. Post-production — the floor's own board

Screen: **Post-production** (`/PRODUCTION/POSTPROCESS`). Permissions: `view_production`
to see it, `advance_postproduction` to move a task, `record_qc` to pass or fail one.
Nothing financial appears on it, and that is deliberate.

`workers/postproduction.py` (60 s) asks which succeeded prints have no task yet and
creates them, and ends the drying timers.

Columns are the task states, and each exists because collapsing it into a neighbour
loses information the floor needs:

| Column | Means |
|---|---|
| `waiting` | Off the bed, nobody has picked it up |
| `in_progress` | An operator is on it and the clock is running |
| `paused` | Still theirs, and so is the time already spent |
| `curing` | Standing under a fan. Waiting on chemistry is not idle work and must not be picked up by the next free operator |
| `for_qc` | Work finished, awaiting inspection |
| `returned` | QC rejected it — its own column, because the reason matters and the operator who did it should see it come back |
| `done` / `cancelled` | Terminal |

Card urgency (`late` / `soon` / `ok`) is **derived from the order's promise and nothing
else**. A priority somebody sets by hand becomes a priority everybody sets by hand, and
then the board is sorted by who complained most recently rather than by what is due.

## 6. Quality control

A pass sends the task to `done`; a return sends it back to the same task rather than
creating a second one, so the attempts stay attached to the batch the customer ordered.
At the order level, a QC failure can also send the work back to be reprinted.

## 7. Packing and shipping

Screen: **Packing** (`/PRODUCTION/PACKING/QUEUE`). Permission: `pack_order` — its own
permission rather than part of post-production, because the packing bench is a post like
any other and a farm that hires somebody only to pack should be able to say so.

`workers/packaging.py` (60 s) keeps the board fed. The parcel moves
`checked → packing → ready → shipped`, with `held` reachable from anywhere short of
shipped, because the invoice can go unpaid at any moment before the van leaves.

Hold reasons are codes the client renders: `invoice_unpaid`, `waybill_missing`,
`address_incomplete`, `item_missing`. Clearing a hold returns the parcel to `checked`,
never straight to `packing` — whoever cleared it is rarely the packer, and the parcel
goes back in the queue to be picked up.

Tara (packing stock) is bags, boxes, wrap and filler. Boxes and bags *enclose* and can
be chosen for a parcel; a roll of film is stocked and consumed like the rest but is
never the answer to "which box".

Detail: [Post-Production and Packing](Post-Production-and-Packing).

---

## Who does what

| Step | Role that can do it | Permission |
|---|---|---|
| Slice a plate | engineer, manager, owner | `prepare_plate` |
| Curate the catalogue and journal | engineer and above | `manage_library`, `manage_journal` |
| Advance a finishing task | operator and above | `advance_postproduction` |
| Pass or fail QC | operator and above | `record_qc` |
| Make up a parcel | operator and above | `pack_order` |
| Operate a printer directly | operator and above | `operate_printer` |
| Move an order, refund, release a price review | manager, owner | `manage_order`, `issue_refund` |
| See money at all | manager, owner | `view_financials` |
| Change rates and settings | owner | `manage_settings` |

Full matrix: [Roles and Permissions](Roles-and-Permissions).

## The seven loops, in one table

| Loop | Default interval | What it does |
|---|---|---|
| `intake` | 30 s | Paid orders become jobs |
| `scheduler` | 30 s (+ event-woken) | Plans ready work onto machines and dispatches it |
| `telemetry` | 5 s | Asks every reachable machine what it is doing |
| `sla` | 300 s | Recomputes lateness credits |
| `postproduction` | 60 s | Finished prints become floor work; ends drying timers |
| `packaging` | 60 s | Keeps the packing board fed |
| `maintenance` | 3600 s | Partitions, retention, expired sessions |

Each records a heartbeat **at the end** of a pass, so a loop that starts a pass and
hangs stops reporting healthy. `python -m printorian.workers --check` is the container's
healthcheck and reads exactly those beats — a process check that cannot tell working
from wedged is worse than none. See [Operations](Operations).
