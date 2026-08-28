# Operations

Running the farm day to day: what to look at, what each signal means, and what to do
when one goes red.

---

## 1. The three health endpoints

They answer three different questions, and a deployment that conflates them makes bad
decisions. All three are unauthenticated — which is what a container runtime and a
monitoring probe need. They carry no farm data, but they **do** describe the shape of the
deployment, so the storefront's edge should not forward `/health/*` when it is built. The
console's proxy is on the LAN and may.

### `GET /health` — liveness

Is this process up? Touches nothing. This is what a container restart policy reads.

### `GET /health/ready` — readiness

Can this process *serve*? Names each dependency separately, so an outage names its own
cause.

| Check | `failed` possible? | Means |
|---|---|---|
| `database` | **yes → 503** | The only check that can fail the endpoint |
| `telemetry_partitions` | no | Telemetry rows that could not be routed to a month. Always zero when partition provisioning is healthy, and silently unbounded when it is not: the rows still arrive, into a partition retention cannot drop and queries cannot prune |
| `assignment_records` | no | The table ADR-0018 deliberately left unpartitioned, measured against its 10 M-row / 20 GiB trigger |
| `printers_listing` | no | The printers listing has outgrown its unpaged shape |
| `materials_listing` | no | Likewise for materials |
| `wal_archiving` | no | Whether ADR-0019's guarantee is actually holding |
| `event_relay` | no | Present **only where a relay is configured** — with no relay the key is absent rather than `ok` |

**Only `database` returns 503.** Everything else reports `degraded` at 200, because a
broken backup, a quiet live board or a table that has outgrown its shape must not be
turned into a broken farm.

Three of these behave differently from each other on purpose, and the difference is worth
carrying:

- **`wal_archiving` clears on its own.** It compares watermarks, so a fault that has
  passed stops showing red.
- **`assignment_records` does not.** It reports a *threshold crossed once*, so it stays
  lit until the table is split. Serving is unaffected today — what is affected is the
  cost of the fix, because converting a large table to a partitioned one means copying it
  with writes stopped, and that price only goes up.
- **`printers_listing` and `materials_listing` do clear**, because they are a live reading
  of a set that can shrink: retire enough printers and the listing is inside its bounds
  again.

Two notes on `assignment_records` that read wrong at first: the row figure is
`pg_class.reltuples`, an estimate that is **absent** — stored as `-1` — until something
analyses the table, and it is reported as **unknown rather than as zero**, so the exact
byte figure decides alone in that state. Both halves are two catalogue columns, so the
probe costs nothing; a `count(*)` over ten million rows on a path a container runtime
calls every few seconds would have made the check the outage.

**Drivers are deliberately not here.** The pool of live printer connections belongs to
the *worker* process, so the API has no connection state to report and a check here would
have to invent one.

### `GET /health/workers` — is the background work still happening?

Covers the seven sweeps by name, from a beat each loop records **at the end** of a pass —
so it distinguishes a loop that is *working* from one that is merely *running*.

**Deliberately not part of readiness.** A wedged sweep is a reason to alert, not to take
the API out of rotation or roll a release back. It returns 503 so an alert can key on it.

The worker container's own healthcheck reads the same beats:

```bash
docker compose -f deploy/compose.prod.yml exec workers python -m printorian.workers --check
```

Exit `0` every loop is beating, `1` at least one is not. A process check that cannot tell
working from wedged is worse than none.

## 2. The seven loops

| Loop | Default | What it does |
|---|---|---|
| `intake` | 30 s | Paid orders become jobs |
| `scheduler` | 30 s + event-woken | Plans and dispatches |
| `telemetry` | 5 s | Polls every reachable machine |
| `sla` | 300 s | Recomputes lateness credits |
| `postproduction` | 60 s | Finished prints become floor work; ends drying timers |
| `packaging` | 60 s | Keeps the packing board fed |
| `maintenance` | 3600 s | Partitions, retention, expired sessions |

Each opens its own session per pass, so a transaction never spans the life of the process
— which would read a snapshot older than the orders it is meant to notice.

A loop counts as **stale** after `worker_stale_intervals` (default 4) times **its own**
interval. One absolute threshold could not suit both a 5-second poller and an hourly
sweep.

## 3. Logs

Structured — JSON in production, plain text elsewhere. Every line carries the correlation
id of the request that produced it, taken from the caller's `X-Request-ID` when there is
one (so a trace begun at the proxy continues) and echoed back, so a person reporting a
problem can quote it.

One access line per request with its duration. That is the only signal here that can see
a slow *request* rather than a slow *query*.

```bash
docker compose -f deploy/compose.prod.yml logs -f api
docker compose -f deploy/compose.prod.yml logs -f workers
journalctl -u printorian.service -f
```

**Metrics are stubbed.** No exporter, no registry, nothing served at `/metrics`
([#20](https://github.com/iritur/printorian/issues/20)). Note the collision before
concluding otherwise: `GET /fleet/metrics` is the *farm's* measured occupancy behind
`view_production`, not an instrumentation scrape.

**There is no alerting.** The only monitor is a person looking at a screen
([#22](https://github.com/iritur/printorian/issues/22)).

## 4. The daily check, in four commands

```bash
curl -s localhost:8080/api/health/ready | jq
```

```bash
docker compose -f deploy/compose.prod.yml exec workers python -m printorian.workers --check
```

```bash
docker exec printorian-postgres psql -U printorian -d printorian -c "select archived_count, failed_count, last_failed_error from pg_stat_archiver;"
```

```bash
systemctl list-timers 'printorian-*'
```

`failed_count` must be **0** and `archived_count` must climb. If it does not, no backup
exists — see [Backup and Restore](Backup-and-Restore).

> **Do not use `systemctl is-active printorian.service` as a health signal.** `Type=oneshot`
> with `RemainAfterExit=yes` means "ExecStart returned 0 once", not "the farm is running",
> and the two have already come apart on a real host. The honest checks are
> `/health/ready` and the running container count.

## 5. Restarting things

```bash
sudo systemctl restart printorian.service
```

**`restart`, not `start`.** systemd believes the oneshot job is already done, so `start`
does nothing.

A single container:

```bash
docker compose -f deploy/compose.prod.yml restart api
```

Docker's `restart: unless-stopped` covers a crashed container — measured on the farm
host, SIGKILL to the API, healthy again in ten seconds. `printorian-ensure.timer` covers
containers that are **absent** rather than dead.

## 6. Live boards are quiet

The symptom is specific: boards load once and then sit still while the farm works.
Nothing fails, which is why it goes unnoticed.

The cause is almost always the relay. The API and the workers are separate containers with
an in-process bus each, so every event raised by a *sweep* rather than by a request is
published into the worker process and stops there unless Redis carries it across.

- `/health/ready` → `event_relay`.
- Confirm both containers share `PRINTORIAN_REDIS_URL` and `PRINTORIAN_EVENTS_CHANNEL`.
- `backend/tools/relay_probe.py` proves the hop in the arrangement that ships.

## 7. Retention and growth

The maintenance sweep provisions telemetry partitions two months ahead, applies retention,
and reaps expired sessions.

| What | Default | Behaviour |
|---|---|---|
| Telemetry samples | 90 days | Partitions dropped whole, so the real window is 90 days *plus* up to a month. Rollups are written before anything is dropped, and the drop cutoff is **clamped to what has actually been summarised** |
| Uploaded models | 180 days | From `last_used_at`, not from upload. A model referenced by an order line is protected by a `RESTRICT` foreign key regardless |
| Sessions | 7 days after expiry | |

Catch-up after a restore is a **deliberate script that loops**, never the sweep widening
its own window: `rollup_max_buckets_per_sweep` (24) exists so one pass cannot try to
summarise a week over fifty printers in a single statement.

## 8. Two rules for anyone operating this

**Report what happened, not what should have happened.** If a check did not run, say it
did not run. "Should work" is not a result.

**Never pipe a check into `tail`.** `cmd | tail` returns *tail's* exit code. Use
`cmd > /tmp/out.log 2>&1; echo "exit=$?"`.

## Related

- [Troubleshooting](Troubleshooting) — symptom-first
- [Backup and Restore](Backup-and-Restore)
- [Database Maintenance](Database-Maintenance)
