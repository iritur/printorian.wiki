# Roles and permissions

The matrix is **data, not scattered `if role == ...` checks**, so "who may do what" is
answerable by reading one table and testable exhaustively —
`contexts/identity/policies.py`.

An earlier version of this system hid financial data by omitting UI bindings, which is
not a security boundary. Here **permissions are enforced in the API layer** and the UI
merely reflects them.

---

## The five roles

| Role | Who |
|---|---|
| `customer` | A registered person or company placing orders |
| `operator` | The shop floor |
| `engineer` | Operator, plus slicing and the shop window |
| `manager` | Engineer, plus the order desk, inventory, fleet and money |
| `owner` | Everything, including users and settings |

Each role is a strict superset of the one before it, except `customer`, which is
disjoint from all of them. Staff roles are `operator`, `engineer`, `manager`, `owner`:
staff see the farm, customers only ever see their own orders.

## The matrix

| Permission | customer | operator | engineer | manager | owner |
|---|:--:|:--:|:--:|:--:|:--:|
| `place_order` | ✓ | | | | ✓ |
| `view_own_orders` | ✓ | | | | ✓ |
| `view_production` | | ✓ | ✓ | ✓ | ✓ |
| `operate_printer` | | ✓ | ✓ | ✓ | ✓ |
| `advance_postproduction` | | ✓ | ✓ | ✓ | ✓ |
| `record_qc` | | ✓ | ✓ | ✓ | ✓ |
| `pack_order` | | ✓ | ✓ | ✓ | ✓ |
| `prepare_plate` | | | ✓ | ✓ | ✓ |
| `manage_library` | | | ✓ | ✓ | ✓ |
| `manage_journal` | | | ✓ | ✓ | ✓ |
| `view_all_orders` | | | | ✓ | ✓ |
| `manage_order` | | | | ✓ | ✓ |
| `manage_inventory` | | | | ✓ | ✓ |
| `manage_fleet` | | | | ✓ | ✓ |
| `view_financials` | | | | ✓ | ✓ |
| `view_audit_log` | | | | ✓ | ✓ |
| `manage_pricing` | | | | | ✓ |
| `issue_refund` | | | | | ✓ |
| `manage_users` | | | | | ✓ |
| `manage_settings` | | | | | ✓ |

`owner` holds every permission by construction — it is `frozenset(Permission)`, so a
permission added tomorrow is the owner's without anybody remembering to grant it.

## Four separations worth understanding

**1. Money is separate from production.** `view_financials`, `manage_pricing` and
`issue_refund` are deliberately kept apart from every production permission. An operator
entitled to walk the fleet screen is not thereby entitled to the farm's finances. This is
why the console dashboard needs `view_all_orders` rather than `view_production` — it
carries revenue, spend and margin beside the machine states — and why `payment.settled`
has its amount stripped on the event relay.

**2. QC is separate from doing the work.** `record_qc` is its own permission, so a farm
can say that whoever sanded the part is not whoever signs it off.

**3. Packing is its own post.** `pack_order` is not folded into
`advance_postproduction`, because the packing bench is a post like any other and a farm
that hires somebody only to pack should be able to say so.

**4. The journal sits with the library, not with management.** `manage_journal` is an
engineer's permission because both are the shop window, and the reports are engineering
write-ups of the farm's own working — the people who can publish a model are the people
who can publish the report explaining it.

## `CustomerKind` is not a role

| Kind | Means |
|---|---|
| `person` | Orders as themselves — pays by card |
| `company` | Orders on behalf of a company — is invoiced, and the invoice must carry the company's name |

A role says what somebody may *do on the farm*. This says which payment methods and
which documents apply to them. Conflating the two would put "is a company" into the
authorization matrix, where it does not belong.

## How it is enforced

**Server side.** `api/deps.py` resolves the session cookie to an `Actor` carrying the
role's resolved permission set, and routers declare `Depends(requires(Permission.X))`.
A route with no such dependency is public by inspection, which is the point.

**Client side.** Both apps render navigation **by permission, not by role**. Roles are a
shorthand for a permission set and the set is what the API enforces, so a nav driven by
role names would drift from what the server actually allows the moment a role's contents
change.

Hiding a control is presentation. The boundary is the API.

## Sessions

Session cookie, same-origin with the API for both apps — the storefront behind its
tunnel, the console on the LAN. No CORS, no bearer token.

| Setting | Default |
|---|---|
| `session_ttl_hours` | 12 |
| `session_retention_days` | 7 (how long expired rows are kept before the maintenance sweep drops them) |
| `signin_max_attempts` | 10 |
| `signin_lockout_minutes` | 15 |
| `auth_rate_per_minute` | 20 |

Customers can list and revoke their own sessions from the account screen — individually
or all at once.

## Creating accounts

There is exactly one point in the system's life where an account is created without an
authenticated person behind it: **first boot**.

```bash
python tools/provision_owner.py --email owner@yourfarm.ru
```

It prompts for the password twice and never takes it as an argument — a password on a
command line is in the shell history, in `ps` output, and in the container's process
list for as long as the command runs. It refuses if an owner already exists:
provisioning is a first-boot step, not a password reset, and the two want opposite
behaviour.

Everywhere else: **staff are created by an owner** through the console, and **customers
by registering**.

## Reserved accounts

The API **refuses to start in production** while any account sits in a domain reserved
for documentation (`contexts/identity/reserved.py`). Restoring a developer dump into a
real farm is a container that will not come up, rather than a published owner password
serving a live farm.

## Endpoints

| Endpoint | Permission |
|---|---|
| `GET /users` | `manage_users` |
| `POST /users` | `manage_users` |
| `GET /users/{id}` | `manage_users` |
| `PUT /users/{id}/role` | `manage_users` |
| `PUT /users/{id}/active` | `manage_users` |
| `GET /auth/me` | any authenticated actor — returns the resolved permission set |

`GET /auth/me` is what both SPAs build their navigation from.
