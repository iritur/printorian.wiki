# Console guide

The farm console (`frontend/apps/console`) — the staff app. Served by the on-prem server
on the farm LAN, so like the storefront behind its tunnel it is **same-origin with the
API** and uses the same session cookie. No CORS, no bearer token.

Dev server: **http://localhost:5174** (`run_console.bat`), deliberately not the
storefront's 5173 so both can run at once.

**Screens are offered by permission, not by role.** Roles are a shorthand for a
permission set and the set is what the API enforces, so a nav driven by role names would
drift from what the server actually allows the moment a role's contents change.

---

## The eleven screens

| Screen | Path | Permission |
|---|---|---|
| Dashboard | `/DASHBOARD/FARM.OVERVIEW` | `view_all_orders` |
| Orders desk | `/ORDERS/DESK` | `view_all_orders` |
| Post-production | `/PRODUCTION/POSTPROCESS` | `view_production` |
| Packing | `/PRODUCTION/PACKING/QUEUE` | `view_production` |
| Prep queue | `/PRODUCTION/PREP.QUEUE` | `prepare_plate` |
| Library | `/CATALOG/CURATION` | `manage_library` |
| Journal editor | `/JOURNAL/EDITOR` | `manage_journal` |
| Fleet | `/FLEET/PRINTERS` | `view_production` |
| Materials | `/INVENTORY/MATERIALS` | `view_production` |
| Users | `/IDENTITY/USERS.DB` | `manage_users` |
| Settings | `/SYSTEM/SETTINGS/FARM.CONFIG` | `manage_settings` |

## Dashboard

One request — `GET /dashboard` — assembled across five contexts.

**Every panel is read against a single instant on purpose.** Nine concurrent requests
would let the KPI tiles and the status wall disagree by a few seconds, which on a screen
whose whole job is "what is happening right now" is worse than being a moment slower.

It needs **`view_all_orders`, not `view_production`**, because it carries revenue, spend
and margin beside the machine states — so an operator entitled to walk the fleet screen
is not thereby entitled to the farm's finances.

## Orders desk

The orders table, shared with the storefront as one `OrdersScreen` component: the
storefront composes it with a queue position, the console composes it with the desk that
advances and refunds. Copying that screen into two apps is how its three real
differences would quietly become ten.

`POST /orders/{id}/advance` needs `manage_order` and goes through the same transition
table as everything else — see [Order Lifecycle](Order-Lifecycle). There is also an
overdue view.

## Prep queue

Where paid orders wait for an engineer. Download the model, slice it in the real slicer,
upload the result as a `PreparedPlate` with its exact minutes and per-slot grams.

If the sliced truth exceeds the quote beyond tolerance the job goes `on_hold` and the
order to `price_review`. Releasing it needs `manage_order`.

The cache means this queue **shrinks with repetition**: the second order of a
configuration the farm has already sliced needs no work here. That is the whole scaling
argument — see [Job Lifecycle](Job-Lifecycle).

## Post-production and packing

Two boards, each one request (`GET /postproduction/board`, `GET /packaging/board`), both
needing only `view_production` to see. **Nothing financial appears on either**, and that
is deliberate.

Columns, transitions and the reasons each column exists:
[Post-Production and Packing](Post-Production-and-Packing).

## Fleet

Printers with state, ETA, amortization (idle and printing), total print time and next
service; a detail drawer per machine; service cards with operations and periodicity.

`manage_fleet` to add or change a machine; `operate_printer` to pause, resume or cancel.
Printer access codes are write-only — the console sets them, nothing reads them back
(ADR-0014).

See [Fleet and Drivers](Fleet-and-Drivers).

## Materials

The scenario's materials table: sortable headers, **status-count chips above the table**
(`stock` / `in_printer` / `ordered` / `none`), a detail drawer, and add/order actions.
`manage_inventory` to change.

See [Materials and Inventory](Materials-and-Inventory).

## Library and journal

**Library** — curate catalogue models: categories, suitability, size class, publish and
retire. `manage_library`.

**Journal** — write and publish the farm's public reports, which appear on the storefront
with an RSS feed. `manage_journal`, which sits with the library rather than with
management: both are the shop window.

## Users

Create staff accounts, change a role, deactivate an account. `manage_users` — owner only.

Customers are not created here; they register. First-boot owner provisioning is a
command-line step, not a screen — see [Deployment](Deployment).

## Settings

**102 parameters across fourteen sections**, served, validated and audited. `manage_settings`
— owner only.

| Section | Covers |
|---|---|
| `general` | Farm name, timezone, open hours, unattended printing, default locale, units |
| `pricing` | Every scalar rate the engine uses |
| `discounts` | The volume ladder, the cliff guard, customer tiers |
| `scheduling` | Planner weights and the tick interval |
| `sla` | Promise buffer, lead hours, decay percentages, variance tolerance, review role |
| `inventory` | Stock thresholds, reorder, drying, write-off |
| `service` | Driver timeouts and retries, pause-on-error, whether the mock driver is allowed |
| `postprocess` | Require QC, photo before packing |
| `logistics` | Volumetric divisor, free-shipping threshold |
| `finance` | VAT, prices include tax, payment provider and credentials, prepayment percent |
| `notify` | Notification channels |
| `security` | Access policy |
| `integrations` | External services |
| `maintenance` | Retention and sweep intervals |

**Two things about saving:**

- Secrets (`Kind.SECRET`) are **write-only and encrypted**. They can be set and cleared;
  they are never read back into the screen.
- Every save writes an audited **«было · стало»** record. `GET /settings/history`, behind
  `view_audit_log`.

Changing a rate affects **future** quotes only. Orders already placed hold a `RESTRICT`
foreign key to the rate snapshot they were quoted under (ADR-0020).

**What is still owed on this screen:** the table-valued settings (discount tiers,
delivery zones) and the diagnostics panel — [#29](https://github.com/iritur/printorian/issues/29).

## The kiosk wall

The console in a kiosk browser is the wall display:

```bash
chrome --kiosk http://farm-server:5174/
```

## Live updates

Both apps subscribe to one WebSocket stream. What crosses it is an **invalidation**, not
state: a board is told what went stale and refetches it. Boards refetch on an event and
on connect, **never on a timer**.

That is why the Redis relay matters: the API and the workers are separate containers with
an in-process bus each, so without the relay everything a sweep raises would die in the
worker and the boards would load once and then sit still while the farm worked. Nothing
would fail; the screens would simply be wrong.

## Four screens that are not built

`service`, `purchasing`, `store` and `logistics`. Every public screen ships; these four
are all control-realm, and for each the design kit **is** the specification —
[`docs/DESIGN-KIT.md`](https://github.com/iritur/printorian/blob/main/docs/DESIGN-KIT.md)
§2.2–§2.5.

Build order: `service` any time (it needs nothing the others produce) ·
`purchasing` → `store` (receiving is what puts a batch in a cell) · `logistics` waits on
the zones table.

## Related

- [Farm Workflow](Farm-Workflow) — what these screens are used for, in order
- [Roles and Permissions](Roles-and-Permissions) — the full matrix
- [Configuration](Configuration) — every setting and every environment variable
