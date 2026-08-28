# Architecture

The shape of the system, and the reasons each part is shaped that way. The normative
version is
[`docs/ARCHITECTURE.md`](https://github.com/iritur/printorian/blob/main/docs/ARCHITECTURE.md);
this page is the tour.

---

## 1. Deployment shape

Everything server-side is **one codebase in one image**, run as two kinds of process:

| Process | What it is | Why separate |
|---|---|---|
| `api` | FastAPI, one process, serves both SPAs and the WebSocket hub | Requests |
| `workers` | `python -m printorian.workers`, seven sweep loops | A sweep holding a database session must not compete with request handling for the same event loop, and several API replicas would otherwise run one copy of every clock each |

Plus PostgreSQL 17, Redis, and a Caddy in front of each bundle.

```
                         ┌────────────────── farm LAN ──────────────────┐
  internet               │                                               │
     │                   │   ┌────────────┐   MQTT/TLS:8883  ┌────────┐  │
     ▼                   │   │  BACKEND   │◄────────────────►│ Bambu  │  │
┌─────────┐   HTTPS      │   │  FastAPI   │   FTPS:990       │ + AMS  │  │
│ reverse │──────────────┼──►│  + workers │─────────────────►└────────┘  │
│  proxy  │              │   │  Postgres  │                              │
└─────────┘              │   │  Redis     │◄── WS/HTTP ── CONSOLE SPA    │
     ▲                   │   └────────────┘                   (LAN)      │
 customer browser        └───────────────────────────────────────────────┘
```

**Redis is a transport, never a second source of truth.** Nothing is persisted in it,
nothing is replayed, and a dropped frame is covered by the client's resync-on-connect.
A relay that cannot reach Redis logs and keeps serving rather than failing the
operation that raised the event.

## 2. The backend — a modular monolith in vertical slices

```
backend/printorian/
  core/        config · db · Money · units · ids · clock · errors · events
               cpu (blocking work off the loop) · relay (events across processes)
               ratelimit · heartbeat · secrets · storage · pagination · logging
  contexts/    account · catalog · fleet · identity · inventory · journal
               ordering · packaging · payments · postproduction · pricing
               production · scheduling · settings
  drivers/     bambu · manual · mock — printer protocol adapters
  workers/     intake · scheduler · telemetry · sla · postproduction ·
               packaging · maintenance
  api/         thin HTTP layer; authorization enforced here
  tools/       governance gates, OpenAPI export, Bambu spike, provisioning
```

Each context is a package with a fixed shape:

```
contexts/<name>/
  __init__.py   # the PUBLIC interface — the only thing other contexts may import
  models.py     # SQLAlchemy ORM
  schemas.py    # Pydantic DTOs
  service.py    # use cases
  events.py     # events this context emits
  policies.py   # business rules worth naming — states, transitions, matrices
```

**Isolation is machine-enforced, not agreed:**

- A context may import `core` and other contexts' `__init__` only — never another
  context's `models` or `service` internals.
- `pricing` imports **only** `core`. No database, no clock, no `sqlalchemy`.
- `drivers` import only `core` and `fleet`'s public types.
- `api` and `workers` may import any context's public interface; contexts may not
  import `api`.

Enforced by `import-linter` contracts plus `tools/check_context_isolation.py`.
Cross-context queries go through the public interface; cross-context *reactions* go
through the event bus. That boundary is what makes the contexts real rather than a
folder layout.

## 3. The two things with no tables

`pricing` and `scheduling` own **no tables at all**. Both are pure functions:

```python
def price(spec: PriceSpec, rates: RateSnapshot) -> Breakdown: ...
def plan(jobs, printers, now, policy) -> list[Assignment | WaitListEntry]: ...
```

That absence is load-bearing. It is what makes a quote reproducible years later, what
makes "+120 ₽ labour, −260 ₽ material" honest arithmetic rather than a second
implementation in the UI, and what lets a planning decision be tested against fixtures
and replayed in the virtual farm. See [Pricing](Pricing) and
[Scheduling and Dispatch](Scheduling-and-Dispatch).

## 4. The database

One PostgreSQL database, **42 tables across twelve contexts**, built by 21 Alembic
migrations on a single linear head. Full analysis in
[`docs/DATABASE-REVIEW.md`](https://github.com/iritur/printorian/blob/main/docs/DATABASE-REVIEW.md);
operating it is [Database Maintenance](Database-Maintenance).

Three aggregates carry the ideas the rest rests on:

- **`model_assets`** — content-addressed by SHA-256. The bytes go to the object store
  under that digest; re-uploading a file the farm already has costs one hash and no
  disk. That digest is what `plate_key` is built from, so two customers uploading the
  same part under different names share one prepared plate. A filename could never do
  that job.
- **`prepared_plates`** — ADR-0006 made physical. `plate_key` is content-addressed over
  *(model, scale, material, printer profile, layout)* and carries a unique constraint,
  so two engineers slicing the same configuration collapse to one row rather than
  racing. That constraint is what stops human-gated slicing from scaling linearly with
  orders.
- **`assignment_records`** — answers "why did job #4127 go to P1S-03?", **including for
  jobs that were not assigned**: every candidate, its rejection reasons, its score
  components. A schema that could only explain the winners could not answer "why was my
  job skipped", which is the question a customer actually asks.

## 5. Events and real time

An in-process async bus inside each process; `core/relay.py` fans out across processes
over Redis; the API pushes to WebSocket clients.

```
printer.state_changed   job.progress      job.finished      job.failed
order.stage_changed     material.low      material.mounted  attention.raised
plate.prepared          sla.at_risk       payment.settled
```

Two rules that are easy to get wrong:

- **An event is an invalidation, not state** (ADR-0015). The console is told what went
  stale and refetches it. A dropped frame costs a request, never a divergence.
- **`payment.settled` is redacted on the relay.** Every holder of `VIEW_PRODUCTION` is
  entitled to the socket, while the REST API keeps `VIEW_FINANCIALS` deliberately
  separate from every production permission. The socket has no per-actor filtering, so
  the amount is stripped on the one path both sources share
  (`core.relay.REDACTED_FIELDS`). A screen that should show money asks the API, which
  checks the permission.

## 6. Cross-cutting decisions

| Concern | Decision |
|---|---|
| **Auth** | Session cookie; both apps are same-origin with the API. Role gates live in the API layer — hiding a control is not a security boundary |
| **Money** | `Decimal` plus an explicit `Money(amount, currency)`. Floats are banned in `pricing` by lint rule |
| **i18n** | RU and EN. The backend returns **codes and structured data**; clients render labels from message catalogues (ADR-0012). No user-facing strings in the backend |
| **Files** | Model assets and plates sit behind an `ObjectStore` interface; the database stores references and hashes only |
| **Time** | UTC internally; the farm timezone is applied at presentation and in open-hours rules |
| **Migrations** | Alembic only, one head (ADR-0008) |
| **Blocking work** | Nothing that computes for a second runs on the event loop — `core.cpu` runs it in a bounded thread pool. The API is one process, so a second spent parsing a mesh is a second in which it serves nothing |
| **Rate limits** | Ceilings on the endpoints whose *cost* is the problem, plus a sign-in lockout (`core.ratelimit`). In-process, which is correct while there is one API process |
| **Request bodies** | Refused by size at the ASGI layer, before anything buffers them — a check inside a handler runs after the whole body has already been parsed |
| **Observability** | Structured logs with a correlation id per request; three health endpoints (see [Operations](Operations)). **Metrics are stubbed** — there is no `/metrics` |

## 7. The locked decisions

Twenty-one ADRs, each recording the problem that motivated it, in
[`docs/adr/`](https://github.com/iritur/printorian/tree/main/docs/adr). Changing one
requires a new ADR that supersedes it, not a commit.

| ADR | Decision |
|---|---|
| 0001 | One backend, one database, one domain model |
| 0002 | The pricing engine is a pure function |
| 0003 | Backend runs on-premises on the farm LAN |
| 0004 | ~~Electron is the farm console~~ — superseded by 0016 |
| 0005 | Both clients consume a generated TypeScript API client |
| 0006 | Slicing is human-gated, and its output is cached |
| 0007 | Drivers never simulate silently |
| 0008 | Alembic is the only schema mechanism |
| 0009 | No runtime plugin loading |
| 0010 | Single-tenant now, tenant-safe seams |
| 0011 | The driver interface is brand-neutral |
| 0012 | The backend emits codes, never localized prose |
| 0013 | Quoted price is binding within a tolerance band |
| 0014 | Printer credentials are encrypted at rest, never in git |
| 0015 | Live events invalidate the client's view; they do not carry it |
| 0016 | Two web apps, no desktop app |
| 0017 | JSONB is the JSON storage type |
| 0018 | High-volume tables are time-partitioned, with explicit retention |
| 0019 | Backup is WAL-archived, off-site, and drilled |
| 0020 | Rate snapshots are persisted, not merely hashed |
| 0021 | The test suite runs on PostgreSQL, with no SQLite fallback |

## 8. Governance

Mess is not prevented by intention; it is prevented by CI failing. Six gates run before
a single backend test does, and two more run only in the release gate because they are
about the *deployment* rather than the source tree. See
[Development and Governance](Development-and-Governance).
