# Post-production and packing

Everything between "off the bed" and "on the van". Two boards, two permissions, two
sweeps — and a deliberate rule that neither board shows money.

---

## Part 1 — post-production

### The operations

A **closed set**, not free text. Every one carries its own time norm, its own
instruction and its own return rate, and an operation nobody named cannot be measured.
Adding a kind is a code change, which is correct: adding one means writing its
instruction.

`support_removal` · `sanding` · `priming` · `painting` · `polishing` · `assembly`

`priming` and `painting` are **cures** — parts have to stand and dry before anything
else touches them.

### The board

```mermaid
stateDiagram-v2
    direction LR
    [*] --> waiting
    waiting --> in_progress
    in_progress --> paused
    paused --> in_progress
    in_progress --> curing
    in_progress --> for_qc
    curing --> for_qc
    for_qc --> done
    for_qc --> returned
    returned --> in_progress
    done --> [*]
```

| Column | Means, and why it is not folded into a neighbour |
|---|---|
| `waiting` | Created when the print finished. Nobody has picked it up |
| `in_progress` | An operator is on it and the clock is running |
| `paused` | Distinct from `waiting`: the task is still **theirs**, and so is the elapsed time already spent |
| `curing` | Standing under a fan. A part *waiting on chemistry* is not idle work and must not be picked up by the next free operator |
| `for_qc` | Work finished, awaiting quality control |
| `returned` | QC rejected it. Not `waiting` — the reason matters, and the operator who did it should see it come back |
| `done` / `cancelled` | Terminal |

**Curing ends by the clock, not by a person**, and what follows is inspection. A rework
re-enters the **same** task rather than creating a second one, so the attempts stay
attached to the batch the customer ordered — the same rule production applies to a
failed print.

### Urgency

Card urgency is `late` / `soon` / `ok`, **derived from the order's promise and nothing
else**. Derived rather than assigned, because a priority somebody sets by hand becomes a
priority everybody sets by hand, and then the board is sorted by who complained most
recently rather than by what is actually due.

### The sweep

`workers/postproduction.py`, every 60 s. **Reconciling, not reactive**: it asks which
succeeded prints have no task yet, so a tick missed during a restart costs latency and
never a lost batch. It also ends the drying timers.

### Permissions

| Action | Permission |
|---|---|
| See the board | `view_production` |
| Start, pause, step, finish a task | `advance_postproduction` |
| Pass or return at QC | `record_qc` |

QC is a **separate permission from doing the work**, for the same reason inspection is
separate from production anywhere: the farm should be able to say that the person who
sanded the part is not the person who signs it off.

Nothing financial appears on this screen. The board is one request,
`GET /postproduction/board`, and it needs only `view_production` — an operator entitled
to walk the floor is not thereby entitled to the farm's finances.

### Endpoints

| Endpoint | |
|---|---|
| `GET /postproduction/board` | The whole board in one request |
| `POST /postproduction/tasks` | Create |
| `POST /postproduction/tasks/{id}/start` · `/pause` · `/steps` · `/finish` | Advance |
| `POST /postproduction/tasks/{id}/pass` · `/return` | QC |

---

## Part 2 — packing and shipping

### Tara

What a stocked packing item *is* decides how it is measured. A box has inner dimensions
and is consumed one per parcel; a roll of film has neither and is consumed by the metre.
One table with a nullable geometry and a `kind` beats two tables that would both need the
same consumption ledger.

| Kind | Encloses a parcel? |
|---|---|
| `bag` | ✓ |
| `box` | ✓ |
| `wrap` | — stocked and consumed like the rest, but never the answer to "which box" |
| `filler` | — |

### The board

```mermaid
stateDiagram-v2
    direction LR
    [*] --> checked
    checked --> packing
    packing --> ready
    ready --> shipped
    checked --> held
    packing --> held
    ready --> held
    held --> checked
    shipped --> [*]
```

| Status | Means |
|---|---|
| `checked` | Every finishing task passed QC. The parcel is the post's to make |
| `packing` | A packer is on it and the clock is running |
| `held` | Cannot be closed for a reason outside the post. Its own column rather than a flag, because it is the one column where the fix is somebody else's and staring at it does not help |
| `ready` | Sealed, weighed, labelled. Waiting for the van |
| `shipped` / `cancelled` | Terminal |

**A parcel can be held from anywhere short of shipped**, because the invoice can go
unpaid at any point before the van leaves. Clearing a hold returns it to `checked`, never
straight to `packing`: whoever cleared the hold is rarely the packer, and the parcel goes
back in the queue to be picked up.

### Hold reasons

Codes the client renders (ADR-0012), never prose from the backend:

`invoice_unpaid` · `waybill_missing` · `address_incomplete` · `item_missing`

### Permissions

`pack_order` — **its own permission** rather than part of `advance_postproduction`,
because the packing bench is a post like any other and a farm that hires somebody only
to pack should be able to say so.

A separate `manage_inventory`-style gate covers editing the tara catalogue and the
packing instructions.

### Endpoints

| Endpoint | |
|---|---|
| `GET /packaging/board` | The whole board |
| `POST /packaging/parcels` | Create |
| `.../start` `.../steps` `.../tara` `.../weight` `.../ready` `.../ship` | Advance |
| `.../hold` `.../release` `.../discrepancy` | Exceptions |
| `POST /packaging/tara`, `DELETE /packaging/tara/{id}` | The tara catalogue |
| `POST /packaging/instruction` | Packing instructions |

### The sweep

`workers/packaging.py`, every 60 s, keeps the board fed on the same reconciling basis as
post-production.

---

## Where the order is meanwhile

| Board state | Order state |
|---|---|
| tasks exist and are not all `done` | `post_production` |
| tasks at `for_qc` | `quality_check` |
| parcel `checked` / `packing` / `ready` | `packing` |
| parcel `shipped` | `shipped` — **and the SLA clock stops here** |

A QC return moves the order back to `post_production`; a QC failure severe enough to need
a new part sends it back to `queued` for a reprint. See [Order Lifecycle](Order-Lifecycle).

## What is not built

**`logistics`** — delivery zones and tariffs — is specified in the design kit and
unbuilt. It waits on the zones table
([#29](https://github.com/iritur/printorian/issues/29)) rather than on the screen.

## Related

- [Farm Workflow](Farm-Workflow) — where these boards sit in the day
- [Console Guide](Console-Guide) — the screens
- [Roles and Permissions](Roles-and-Permissions) — who may touch what
