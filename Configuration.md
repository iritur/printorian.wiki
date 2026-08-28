# Configuration

Two layers, and the difference matters:

| Layer | What it is | Who changes it | When it takes effect |
|---|---|---|---|
| **Environment** | `PRINTORIAN_*` variables read by `core/config.py` | whoever deploys | restart |
| **Farm settings** | 102 parameters in the console's settings screen, stored in the database | the owner, at runtime | next use, audited |

Environment configures the *deployment*. Settings configure the *business*. A rate
belongs in settings; a database URL does not.

---

## Part 1 — environment variables

All are prefixed `PRINTORIAN_`. Defaults below are what the code ships.

### Core

| Variable | Default |
|---|---|
| `ENVIRONMENT` | `local` |
| `DEBUG` | `false` |
| `DATABASE_URL` | `postgresql+asyncpg://printorian:printorian@localhost:5433/printorian` |
| `REDIS_URL` | `redis://localhost:6380/0` |
| `SECRET_KEY` | `dev-only-not-a-real-secret` — **must be replaced in production** |

Postgres on 5433 and Redis on 6380 are deliberate: off the default ports so a locally
installed Postgres does not shadow the project's.

### Connection pool and server-side guards

| Variable | Default | Why it exists |
|---|---|---|
| `DB_POOL_SIZE` | 10 | The telemetry poller alone wants eight at once |
| `DB_MAX_OVERFLOW` | 20 | Burst above the pool, discarded when returned |
| `DB_POOL_TIMEOUT_SECONDS` | 30 | Failing is better than queueing behind a pool that will not free up |
| `DB_POOL_RECYCLE_SECONDS` | 1800 | Recycle ahead of the network dropping a long-idle connection |
| `DB_STATEMENT_TIMEOUT_MS` | 30 000 | A runaway query releases its connection instead of holding it all day |
| `DB_LOCK_TIMEOUT_MS` | 10 000 | Kept well under the statement timeout, so a migration blocked behind a transaction fails fast and names the problem |
| `DB_IDLE_IN_TRANSACTION_TIMEOUT_MS` | 60 000 | Kills transactions left open with no work in flight — the failure mode that blocks `VACUUM` and lets bloat grow unbounded |

### Blocking work and limits

| Variable | Default | |
|---|---|---|
| `CPU_WORKERS` | 4 | How many mesh analyses may occupy a worker thread at once. Analysis is seconds of NumPy, so it runs off the event loop or the process stalls — and threads are not free either, so the pool is bounded |
| `QUOTE_RATE_PER_MINUTE` | 30 | `POST /pricing/quote` takes an *optional* actor, so it is reachable without signing in and each call parses a mesh |
| `UPLOAD_RATE_PER_MINUTE` | 10 | |
| `AUTH_RATE_PER_MINUTE` | 20 | |
| `SIGNIN_MAX_ATTEMPTS` | 10 | |
| `SIGNIN_LOCKOUT_MINUTES` | 15 | |
| `MAX_UPLOAD_BYTES` | 200 MB | Refused **before** the body is buffered, at the ASGI layer |

Rate limiting and the sign-in lockout are **in-process**. Correct while there is one API
process; counters reset on restart, and a second replica would get its own allowance.

### Events

| Variable | Default | |
|---|---|---|
| `EVENTS_CHANNEL` | `printorian.events` | |
| `EVENTS_RELAY_ENABLED` | `true` | The cross-process hop. With it off, local events still reach local clients — only the API↔workers hop is missing |

### The farm

| Variable | Default |
|---|---|
| `FARM_TIMEZONE` | `Europe/Moscow` |
| `FARM_OPEN_HOUR` | 9 |
| `FARM_CLOSE_HOUR` | 21 |

UTC is used everywhere internally; the farm timezone is applied at presentation and in
open-hours rules.

### Worker intervals

| Variable | Default (s) |
|---|---|
| `INTAKE_SWEEP_SECONDS` | 30 |
| `SCHEDULER_TICK_SECONDS` | 30 |
| `TELEMETRY_POLL_SECONDS` | 5 |
| `SLA_SWEEP_SECONDS` | 300 |
| `POSTPRODUCTION_SWEEP_SECONDS` | 60 |
| `PACKAGING_SWEEP_SECONDS` | 60 |
| `MAINTENANCE_SWEEP_SECONDS` | 3600 |
| `WORKER_STALE_INTERVALS` | 4 |

`WORKER_STALE_INTERVALS` is a **multiple of each loop's own interval**, not a single
number: the maintenance sweep runs hourly and the telemetry poller every five seconds, so
one threshold that suits both does not exist.

### Storage and retention

| Variable | Default | |
|---|---|---|
| `STORAGE_ROOT` | `./var/storage` | Must **not** be inside the container's writable layer, or a rebuild takes every model with it |
| `CUSTOMER_STORAGE_QUOTA_BYTES` | 2 GB | **Displayed, not enforced.** Refusing a quote mid-configuration is the wrong UX; growth is bounded by retention instead |
| `MODEL_RETENTION_DAYS` | 180 | Counted from `last_used_at`, not from upload, so a model reprinted monthly is never collected while last year's experiment is. Zero disables. Models referenced by an order line are protected by a `RESTRICT` foreign key regardless |
| `TELEMETRY_RETENTION_DAYS` | 90 | See below |
| `TELEMETRY_PARTITION_MONTHS_AHEAD` | 2 | So the job can fail silently for weeks before an insert has nowhere to go |
| `ROLLUP_GAP_INTERVALS` | 3 | |
| `ROLLUP_MAX_BUCKETS_PER_SWEEP` | 24 | |
| `SESSION_TTL_HOURS` | 12 | |
| `SESSION_RETENTION_DAYS` | 7 | |

**Ninety days of telemetry, read as "a quarter, at least".** The floor is forensic: raw
samples are the only per-second record, and a quarter covers "since the last service" for
a machine on a 500-hour interval. The ceiling is disk: roughly 130–150 bytes a row with
its index is some 45–55 GB a year at fifty printers, where 90 days is about 12 GB — and
about 1.5 GB at six machines. Partitions are dropped whole, so the real window is 90 days
*plus* up to a month.

**`ROLLUP_GAP_INTERVALS` is the rule from the top of the repository made mechanical.** A
sample speaks for the time until the next one, but no longer than
`telemetry_poll_seconds × this` — three polls, 15 s by default. Beyond it the seconds are
attributed to **no state at all**, which is what keeps an unpolled hour from reading as
an idle one.

### Payments and site

| Variable | Default | |
|---|---|---|
| `PAYMENT_PROVIDER` | `mock` | `manual` / `mock` / `yookassa`. `mock` refuses to load in production |
| `YOOKASSA_SHOP_ID` | `""` | |
| `YOOKASSA_SECRET_KEY` | `""` | a `SecretStr` |
| `PAYMENT_RETURN_URL` | dev storefront | |
| `SITE_URL` | `http://localhost:5173` | |
| `CORS_ORIGINS` | `""` | Empty means same-origin only, which is the intended arrangement for both apps |
| `PRICE_VARIANCE_TOLERANCE` | `0.15` | |

---

## Part 2 — farm settings

Console → Settings, permission `manage_settings` (owner). **102 parameters across
fourteen sections**, served from `contexts/settings`, validated against a typed
catalogue, and audited on every save.

| Section | Covers |
|---|---|
| `general` | Farm name, timezone, open/close hour, unattended printing, default locale, units |
| `pricing` | Every scalar `RateSnapshot` field — labour rates, electricity, depreciation, overhead, failure buffer, rush, margin |
| `discounts` | The volume ladder, the cliff guard, customer tiers |
| `scheduling` | Planner weights (capability waste 3, material headroom 4, amortization 1, load balance 2) and the tick interval |
| `sla` | Promise buffer 40 %, min lead 24 h, rush lead 18 h, 5 %/day, cap 30 %, sweep 300 s, auto-refund, variance tolerance 15 %, review role |
| `inventory` | Low stock 400 g, critical 150 g, auto-reorder, lead days 5, drying required, dry validity 72 h, write-off below 30 g |
| `service` | Driver timeout 30 s, send retries 3, pause on HMS error, allow mock driver (default **false**) |
| `postprocess` | Require QC, photo before packing |
| `logistics` | Volumetric divisor 5000, free-shipping threshold 15 000 |
| `finance` | VAT 20 %, prices include tax, payment provider, YooKassa credentials, prepayment percent |
| `notify` | Notification channels |
| `security` | Access policy |
| `integrations` | External services |
| `maintenance` | Retention and sweep intervals |

### Three rules about settings

**Secrets are write-only.** A `Kind.SECRET` field is encrypted at rest, can be set and
cleared, and is never read back into the screen.

**Every save is audited.** A «было · стало» record per change, in `settings_audit`,
readable at `GET /settings/history` behind `view_audit_log`.

**A rate change affects future quotes only.** An order already placed holds a `RESTRICT`
foreign key to the rate snapshot it was quoted under (ADR-0020), so the row cannot be
deleted or edited out from under it.

### The one exception to that last rule

**SLA policies are re-read on every sweep.** The order stores the policy *code*, not its
numbers, so editing `standard` re-prices every promise not yet shipped. That is precisely
the trap ADR-0020 exists to prevent, and it is not fixed — see
[SLA and Variance](SLA-and-Variance).

### Defaults are not your farm's numbers

Until somebody changes one, every rate is the default compiled into the settings
catalogue. Those are sensible numbers, but they are not this farm's — and quotes issued
before you fix them are honest quotes at the wrong price that **do not silently correct
themselves later**. Setting the real rates is step one of first boot.

## Related

- [Deployment](Deployment) — where these variables actually live on a host
- [Pricing](Pricing) — what each rate does
- [Operations](Operations) — the intervals in practice
