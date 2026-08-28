# Database maintenance

One PostgreSQL database, **42 tables across twelve contexts**, built by 21 Alembic
migrations on a single linear head. `pricing` and `scheduling` own no tables at all — both
are pure functions, and that absence is load-bearing.

Full analysis:
[`docs/DATABASE-REVIEW.md`](https://github.com/iritur/printorian/blob/main/docs/DATABASE-REVIEW.md).

---

## 1. Migrations are the only schema mechanism

ADR-0008: no hand-written upgraders, ever. Two mechanisms means no artefact answers "what
is the schema".

```bash
cd backend && .venv/Scripts/python -m alembic revision --autogenerate -m "add materials"
```

**Read the generated file before committing it.** Autogenerate is a first draft, not an
author. Every model module must be imported in `alembic/env.py`, or its tables will be
proposed for deletion.

`tests/test_migrations.py` asserts `upgrade head` from empty, `downgrade base`, and
`alembic check` for model/migration drift — against real PostgreSQL, on every CI run. The
third assertion is what makes the migrations authoritative rather than merely present.

### Four things autogenerate cannot see

| | Why it must be hand-written |
|---|---|
| **`USING` clauses** | A type change like `json → jsonb` needs one; without it the `ALTER` simply fails |
| **Partitioning** | `telemetry_samples` is created partitioned in raw SQL, and its child partitions are filtered out of the comparison in `env.py` — otherwise every month's partition reads as a table the models forgot |
| **Sequences** | `order_number_seq` is created explicitly |
| **`op.f()` on a drop** | `op.drop_constraint("ck_orders_total_non_negative", ...)` runs the name through the naming convention *again* and looks for `ck_orders_ck_orders_total_non_negative`. Wrap already-final names in `op.f()` |

### Widening an enum is a migration

Enum columns are `VARCHAR` **with a CHECK** — `core.db.enum_column` builds one named after
the **column**, and migration `0019_enum_check_constraints` put them on all twenty-three.
So adding a member is not just a code change: it needs a migration that drops the old
constraint and creates the new one, or the value the models now accept is one the database
still refuses.

> **Nothing catches this at the shape level.** `alembic check` matches CHECK constraints
> **by name**, so a widened enum and an unchanged constraint look identical to it —
> measured, not assumed. What catches it is
> `test_every_enum_column_is_checked_in_the_database`, which compares the permitted value
> sets against the migrated database.

The constraint is named after the column rather than the enum type on purpose. SQLAlchemy
names a generated enum constraint after the *type*, so `order_events.from_status` and
`to_status` — both `OrderStatus` — would produce two constraints with the same name and
the schema would not build. A column is unique within its table by definition, so the
twenty-fourth enum column is safe without anybody remembering anything.

### On a large table, never add a CHECK in one statement

A plain `ADD CONSTRAINT` takes `ACCESS EXCLUSIVE` and scans every row — seconds on
`orders`, minutes on `job_events`.

```sql
ALTER TABLE job_events ADD CONSTRAINT ck_job_events_x CHECK (...) NOT VALID;
ALTER TABLE job_events VALIDATE CONSTRAINT ck_job_events_x;
```

`NOT VALID` takes the strong lock only briefly and skips the scan; `VALIDATE` does the
scan under a weak lock readers and writers can work alongside. **Note this only helps
outside a migration**: Alembic runs each revision in one transaction, so the strong lock is
held to commit whichever form is used.

## 2. What the database itself guarantees

Application code is not the only writer a database ever has. These survive a service bug,
a manual `UPDATE` during an incident, and a future second writer.

**Twenty-eight foreign keys**, each with a deliberate delete rule:

- `CASCADE` where the child has no meaning without its parent — order lines, events,
  refunds, job history.
- `SET NULL` where the child outlives the reference. Removing a member of staff must not
  delete the record of what they did; decommissioning a printer must not destroy the jobs
  it ran.
- `RESTRICT` on `payments.order_id`, `orders.rate_snapshot_id`, and both references to
  `model_assets`. The last is load-bearing: it is the **whole** of what stops model
  retention collecting a mesh an open order still needs, which is why the sweep never has
  to ask `ordering` anything.

The **material ↔ AMS slot ↔ printer triangle** is fully constrained, and that matters more
than it looks: it is the exact data the scheduler's hard eligibility filter runs on, so a
dangling reference there would present the planner with filament that does not exist.

**Uniqueness that prevents specific disasters:**

| Constraint | Prevents |
|---|---|
| `uq_payments_idempotency_key` | A retried checkout charging twice |
| `uq_payment_notifications_provider_event_key` | A redelivered webhook settling twice |
| `uq_model_assets_sha256` | The same geometry stored twice, and two plates for one model |
| `uq_prepared_plates_key` | Two cached plates for one configuration, and a race over which later orders hit |
| `uq_ams_slots_printer_id_unit_index` | Presenting the scheduler with capacity that is not there |
| `uq_{order,job}_events_*_sequence` | Ambiguous ordering in the append-only histories |

**Forty-eight CHECK constraints.** Money and mass non-negative, `refunded_amount <= amount`,
`remaining_grams <= initial_grams`, positive quantities and scales, percentages in
`[0, 100]`, a job cannot finish before it started.

`refunded_amount <= amount` most earns its keep: without it, a bug in the refund path or
one hand-written `UPDATE` during an incident can return more money than was ever
collected, and nothing objects. `sla_credit <= total` is the same idea, and it is a CHECK
only because the credit sits on the same row as the total.

**Five schema rules enforced by CI** (`tests/test_schema_contracts.py`):

1. Every `*_id` column has a foreign key **or** a written reason in an exemption list.
2. Every `sequence` column is unique within its parent.
3. Every foreign key has an index leading on it — PostgreSQL does not create one, so
   without it every read through the key, and every cascading or `SET NULL` delete, is a
   sequential scan.
4. No column uses plain `JSON` instead of `JSONB`.
5. No exemption in the list is stale.

The point of rule 1 is not the foreign key. It is that **the choice has to be made and
written down** rather than made by omission.

## 3. Concurrency

**Planning is single-flight.** Passes overlap by design — a 30-second tick *plus* an
event-driven re-plan. `claim_ready_jobs` takes `pg_advisory_xact_lock` and selects with
`FOR UPDATE SKIP LOCKED`, bounded to 500 jobs. Two passes therefore cannot assign one job
to two machines — two plates on two beds for one order. The lock is transaction-scoped, so
a crashed pass releases it rather than leaving the farm unable to plan.

**Order numbers come from a PostgreSQL sequence.** Concurrent checkouts never collide, and
issuing number 50 000 costs what issuing number 1 costs. Gaps appear when a checkout rolls
back, which is the accepted trade: a gap is cosmetic, a collision is a failed payment.

**Rate snapshots upsert** — `ON CONFLICT DO NOTHING` on the content hash, so two orders
priced from identical rates race to insert the same row and the loser has nothing to
correct.

## 4. Partitioning and retention

`telemetry_samples` is **partitioned by month** (ADR-0018). The maintenance sweep
provisions partitions **two months ahead**, so the job can fail silently for weeks before
an insert has nowhere to go.

`/health/ready` reports `telemetry_partitions: degraded` when rows could not be routed to
a month. That is always zero when provisioning is healthy, and it is the one condition
that is silently unbounded when it is not: the rows still arrive, into a partition
retention cannot drop and queries cannot prune.

| | Default | |
|---|---|---|
| `telemetry_retention_days` | 90 | Partitions are dropped **whole**, so the real window is 90 days plus up to a month |
| `model_retention_days` | 180 | From `last_used_at`, not upload |
| `session_retention_days` | 7 | after expiry |

Rollups are written into `metric_rollups` **before** anything is dropped, and the drop
cutoff is **clamped to what has actually been summarised** — so the shape the dashboard
draws survives the samples it was drawn from.

`rollup_max_buckets_per_sweep` (24) exists so one pass cannot try to summarise a week over
fifty printers in a single statement. Catch-up after a restore is a deliberate script that
loops, never the sweep widening its own window.

### The table that is deliberately not partitioned

`assignment_records`. ADR-0018 left it alone because it is bounded by planning frequency
rather than by the clock — and said it would be *watched* instead. Nothing was watching it
until recently: the trigger was a row count in a document somebody had to remember to go
and measure.

Now `/health/ready` measures it against **10 million rows or 20 GiB** and reports
`degraded` once either half is past. Two `pg_class` columns, so the probe costs nothing —
a `count(*)` over ten million rows on a path called every few seconds would have made the
check the outage.

Two things about it that read wrong at first and are deliberate:

- The row figure is `pg_class.reltuples`, an **estimate that is absent** — stored as `-1`
  — until something analyses the table. It is reported as **unknown rather than zero**, so
  the byte figure decides alone in that state.
- **It does not clear on its own.** It marks a threshold crossed once and stays lit until
  the table is split — the opposite of `wal_archiving` beside it, which compares
  watermarks so a fault that has passed stops showing red.

[#44](https://github.com/iritur/printorian/issues/44) stays open until the trigger fires
and the work is done. That is what a `deferred` issue is for: an open issue with a written
trigger is a tripwire, and closing it as `wontfix` throws the trigger away.

## 5. Sorting, ties, and why it bit

`SettingsService.history` ordered by `changed_at DESC` and nothing else. Every row a test
writes shares one timestamp, so the sort tied and CI and a dev machine disagreed about the
same two rows.

**The tie is not a test artifact.** `Entity.created_at` is a `server_default` of `now()`,
and PostgreSQL's `now()` is the *transaction's* start — so every row one pass writes
carries the same timestamp in production too.

The rule, and where it applies:

- **A sort under a `LIMIT` decides membership.** A tie at the boundary moves rows in and
  out of the answer, so unchanged data reads differently twice. Add a second term.
- **A sort that returns a whole set for a screen to render decides only presentation.** A
  second term there is churn.

The second term is normally `id`: `core.ids.new_id` builds a UUIDv7 from `time.time_ns()`,
the real clock, so ids stay chronological where a frozen `changed_at` does not. The
exception is `JobEvent` and `OrderEvent`, which carry an explicit `sequence` — UUIDv7
orders only to the millisecond, and a job passes three statuses inside one.

The idiom lives in `core/pagination.py`, next to the argument.

## 6. Foundations worth knowing

| | |
|---|---|
| **UUIDv7 primary keys** | The leading 48 bits are a millisecond timestamp, so keys sort by creation time — B-tree insert locality on a telemetry-heavy write path, range-scannable "recent rows", and pagination that can seek on the primary key with no secondary sort column |
| **`MetaData` naming convention** | Every constraint and index has a derived, predictable name. This is what makes autogenerated migrations reviewable and `alembic check` trustworthy |
| **`UtcDateTime`** | Timezone-awareness enforced at the database boundary — a naive datetime raises rather than being stored ambiguously |
| **`Numeric` for money, mass and minutes** | No float anywhere near a price |
| **`JSONB`, never `JSON`** (ADR-0017) | Indexable, containment-queryable, parsed once |
| **Blobs out of the database** | Referenced by `storage_path` and hash. Keeps the dump small enough to restore quickly and the object store swappable |
| **`printorian/models.py`** | One list of every table-defining module, imported by both Alembic and the worker. SQLAlchemy resolves foreign keys by name at flush time, so a process that imported only its own context would work until the first cross-boundary write and then fail deep inside the unit of work |
| **Tests run on real PostgreSQL** (ADR-0021) | Isolated by `TRUNCATE`. There is no fast-but-different dialect, because a suite on another engine was quietly excusing partitioned telemetry, the order-number sequence and foreign keys from coverage altogether |

## Related

- [Operations](Operations) — the health checks these feed
- [Backup and Restore](Backup-and-Restore) — including the PostgreSQL settings for a real box
- [Development and Governance](Development-and-Governance) — the CI gates
