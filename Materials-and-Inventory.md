# Materials and inventory

The separation this context is built on: **a product the shop sells is not a physical
reel on a shelf.** Conflating them into one `Spool` entity cannot express the materials
table the farm actually needs, where status and location belong to the reel and price
belongs to the product.

---

## 1. Spec versus lot

| `MaterialSpec` — catalogue level | `MaterialLot` — physical level |
|---|---|
| PLA Matte / Bambu / Black `#101010` | this specific spool, 743 g remaining |
| properties, density, temperatures, TDS link | location: `stock:shelf-B3` or `printer:P1S-02:ams-A:slot-3` |
| **buy price per 1000 m** | lot number, opened-at, dryness, humidity |
| **sell price per cm³** | supplier, purchase order, actual price paid |

One spec has many lots. `material_lots` cascades from `material_specs`, and an AMS slot
points at a lot with `SET NULL` — unmounting a spool must not delete the slot.

## 2. The four status tags

The scenario asks for status counters above the materials table. They are a **derived
rollup over lots** per spec, which is exactly why the counters work naturally: they are
`COUNT(*) GROUP BY derived_status`.

| Status | Means |
|---|---|
| `stock` | Held, on a shelf, not mounted |
| `in_printer` | Mounted in a machine's AMS |
| `ordered` | On a purchase order, not yet received |
| `none` | Known to the catalogue, used before, none held and none on order |

`none` is not "deleted". A material the farm has used before stays in the catalogue so
its history, its prices and the models configured against it remain explicable.

## 3. Location

A lot's location is structured, never prose. The client renders it from the parts; the
backend never composes a display string (ADR-0012).

| `LocationKind` | Fields |
|---|---|
| `stock` | `shelf` |
| `printer` | `printer` + `ams_unit` + `ams_slot` |
| `dryer` | the drying cabinet |
| `consumed` | spent |

`dryer` is its own kind rather than a flag because a spool under heat is neither on the
shelf nor in a machine, and the scheduler must not count it as mounted.

## 4. What the scheduler needs from this context

Eligibility (see [Scheduling and Dispatch](Scheduling-and-Dispatch)) asks three
questions of inventory, and each has its own rejection code:

| Question | Code if the answer is no |
|---|---|
| Is the required material *type* mounted on this machine? | `reject.material_not_loaded` |
| Is every requested colour present in a mounted slot? | `reject.colour_not_loaded` |
| Is there enough remaining mass for this plate? | `reject.insufficient_material` |

All three are **material rejections**, which is why a job blocked only by them gets a
wait-list entry with **no predicted start**. Nothing in the system knows when a person
will walk over with a spool, and inventing a time would be the queue's version of a
driver inventing telemetry.

Material headroom is also a *soft* term in the scorer, weighted 4 — the heaviest of the
four. A spool that only just covers the plate is a worse choice than one with room to
spare, because the first failure mid-print costs the whole plate.

## 5. Mounting and consumption

Mounting a lot into an AMS slot raises `material.mounted`, which is one of the events
that wakes the planner: a job wait-listed for filament should start as soon as the
filament exists, not on the next thirty-second tick.

Consumption is booked against the lot from the plate's per-slot gram figures. A lot that
falls below the low-stock threshold raises `material.low`.

## 6. Inventory settings

Console → Settings → Inventory:

| Setting | Default | |
|---|---|---|
| `inventory.low_stock_grams` | 400 | raises `material.low` |
| `inventory.critical_stock_grams` | 150 | |
| `inventory.auto_reorder` | true | |
| `inventory.default_lead_days` | 5 | |
| `inventory.require_drying` | true | |
| `inventory.drying_valid_hours` | 72 | how long a dried spool counts as dry |
| `inventory.writeoff_below_grams` | 30 | a remnant too small to plan against |
| `inventory.track_lots` | true | |

## 7. On screen

**Console → Materials** (`/INVENTORY/MATERIALS`). Permission: `view_production` to see,
`manage_inventory` to change.

Built on the shared `DataTable`: sortable headers, status-count chips above the table, a
detail drawer, and per-user saved views. The same component serves materials, printers,
orders and service operations — building it four times is how each one becomes 500 lines
and how the four end up behaving differently.

**Known gap:** `GET /materials/{code}`, the detail popup's own endpoint, has no consumer
yet ([#38](https://github.com/iritur/printorian/issues/38)).

## 8. What is not built

Two screens from the design kit are specified and unbuilt, and both belong to this area:

- **`purchasing`** — supplier orders, receiving, lead times. Reorder thresholds and lead
  days already exist as settings; the screen does not.
- **`store`** — the warehouse cell map. Receiving a purchase order is what puts a batch
  in a cell, which is why it is sequenced after purchasing.

Specifications for both are in
[`docs/DESIGN-KIT.md`](https://github.com/iritur/printorian/blob/main/docs/DESIGN-KIT.md)
§2.3 and §2.4 — for the unbuilt screens the kit *is* the spec.

## Related

- [Fleet and Drivers](Fleet-and-Drivers) — AMS slots on the machine side
- [Scheduling and Dispatch](Scheduling-and-Dispatch) — how material decides eligibility
- [Console Guide](Console-Guide) — the screen
