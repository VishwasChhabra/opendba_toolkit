# OpenDBA Toolkit

**Read-only database health checks for DBAs.** OpenDBA connects to a database with a
least-privilege account, runs a set of well-understood diagnostic checks, and tells you what is
healthy, what needs attention and - just as importantly - what it **could not verify**.

> **Status: alpha (v0.1.0a1, Phase 1 of 5).** PostgreSQL health monitoring and the CLI work and
> are tested against a live server. Oracle, advanced PostgreSQL checks, CSV/HTML reports,
> alerting, the Streamlit dashboard and historical monitoring are **not implemented yet**; see
> the [roadmap](docs/roadmap.md). Nothing in this README describes a feature that does not exist
> without saying so.

## Why this exists

Database administration knowledge is usually taught as theory (what a lock is, what
`max_connections` means) and practised as folklore (a private folder of queries copied between
colleagues). Junior DBAs and students rarely get a tool that connects the two, and teams end up
with ad-hoc scripts that are unreviewed, unsafe to run on production, and silent about their own
blind spots.

OpenDBA aims to be that bridge: small, readable, tested checks that explain *why* something
matters and *what to look at next*, and that are safe enough to point at a production server.

Useful for: junior and experienced DBAs, database engineering teams, and students learning
database administration (the checks are written to be read).

## Key properties

* **Read-only by construction.** Sessions are opened as read-only transactions *at the server*,
  every statement also passes a client-side guard, and there is no write mode. OpenDBA never
  cancels, terminates, vacuums or alters anything; it only *suggests* actions for a human.
* **Honest about blind spots.** A check that cannot see something reports `UNKNOWN` with the
  reason, never a reassuring `OK`. See [docs/checks.md](docs/checks.md#visibility-and-privileges).
* **No secrets in files.** `password`, `url` and `dsn` keys are rejected. Passwords come from an
  environment variable you name, or from libpq (`PGPASSWORD`, `~/.pgpass`).
* **Failure-isolated.** One failing check never hides the others; a dead server is a
  `CRITICAL` result, not a stack trace.
* **Automation-friendly.** Meaningful exit codes, JSON output, logs on stderr only.

## Features

| Area | Status |
|---|---|
| PostgreSQL: availability and latency, server version/role/key settings, end-of-support warning, uptime, connections and utilisation, database sizes, long-running queries, blocking sessions and root blockers | **Implemented (Phase 1)** |
| Configurable warning/critical thresholds (global and per target) | **Implemented** |
| Console and JSON reports; structured (JSON) logging; secret/SQL-literal redaction | **Implemented** |
| PostgreSQL: replication and lag, WAL, deadlocks, cache hit ratio, slow queries, vacuum/analyze, tablespaces; CSV and HTML reports | Planned - Phase 2 |
| Oracle: instance, CDB/PDB, tablespaces, datafiles, sessions, invalid objects, archive logs, RMAN metadata, Data Guard | Planned - Phase 3 |
| Email alerts, Streamlit dashboard, historical monitoring (database growth) | Planned - Phase 4 |
| Backup and recovery *metadata* monitoring | Planned - Phases 2-3 (see below) |
| OS-level CPU/memory/disk of the database host | Not available through SQL; see [roadmap](docs/roadmap.md) |

**Backups, when they arrive:** a backup file or catalog entry existing is *metadata*. OpenDBA
will label such checks as metadata checks and will not claim a backup is recoverable unless a
restore was actually tested.

## Architecture

```
            +-------------------------------+
            |  opendba CLI  (cli.py)        |   exit codes 0/1/2/3/4
            +---------------+---------------+
                            |
            +---------------v---------------+       +-----------------------+
            | monitoring/runner.py          |------>| reporting/            |
            |  connect, run checks, isolate |       |  console, json        |
            |  failures, build HealthReport |       +-----------------------+
            +-------+---------------+-------+
                    |               |
        +-----------v----+   +------v------------------------+
        | connectors/    |   | monitoring/<engine>/          |
        |  base.py guard |   |  one Check class per concern  |
        |  postgresql/   |   |  (availability, connections,  |
        |  (psycopg 3)   |   |   activity, storage, server)  |
        +----------------+   +-------------------------------+
                    \               /
            +--------v-------------v--------+
            | core/  models, config,        |
            |        thresholds, errors     |
            +-------------------------------+
```

Dependencies point downwards only. Engines are pluggable through
`monitoring/registry.py`; adding Oracle means adding a connector, a set of checks and one
registry entry. Details: [docs/architecture.md](docs/architecture.md).

## Supported databases

| Engine | Driver | Status |
|---|---|---|
| PostgreSQL | psycopg 3 | Implemented. Developed and integration-tested against PostgreSQL 16; the CI matrix targets 14-18. SQL avoids features newer than PostgreSQL 12, but versions below 14 are not tested. |
| Oracle | python-oracledb | Planned (Phase 3) |

## Installation

Requires Python 3.11+. The package is not on PyPI yet; install from a clone:

```bash
git clone https://github.com/OWNER/opendba-toolkit.git
cd opendba-toolkit
python -m venv .venv && source .venv/bin/activate
pip install -e .            # add ".[dev]" for tests and linters
opendba --version
```

More detail, including offline and container notes: [docs/installation.md](docs/installation.md).

## Quick start

**1. Create a least-privilege monitoring role** (full guide: [docs/postgresql.md](docs/postgresql.md)):

```sql
CREATE ROLE opendba_monitor LOGIN PASSWORD '<generate-and-store-in-a-secret-manager>'
  CONNECTION LIMIT 5;
GRANT pg_monitor TO opendba_monitor;                       -- built-in, read-only statistics role
ALTER ROLE opendba_monitor SET default_transaction_read_only = on;
```

**2. Try it with no config file**, using standard libpq variables:

```bash
export PGHOST=db.example.internal PGDATABASE=postgres PGUSER=opendba_monitor
export PGPASSWORD="$(your-secret-manager get opendba)"   # or use ~/.pgpass
opendba check --from-env
```

**3. Or write a config file** (copy [config/opendba.example.yaml](config/opendba.example.yaml)):

```yaml
targets:
  - name: prod-pg-primary
    host: pg-primary.example.internal
    database: postgres
    user: opendba_monitor
    password_env: OPENDBA_PG_PRIMARY_PASSWORD   # the NAME of an environment variable
    sslmode: verify-full
```

```bash
export OPENDBA_PG_PRIMARY_PASSWORD='...'      # injected by your secret manager / systemd / CI
opendba validate-config --config opendba.yaml
opendba check --config opendba.yaml
```

### Example output

Real output from the test server used during development (PostgreSQL 16, three targets: a
properly privileged role, a role *without* `pg_monitor`, and a server that is down):

```
Target:  pg16-monitor (postgresql) 127.0.0.1:5432/opendba_test
Overall: OK  (7 checks: 7 ok, 0 warning, 0 critical, 0 unknown; 126 ms)

  [OK]       availability           Server is accepting connections (connect 11 ms, query 1 ms)
  [OK]       server_info            PostgreSQL 16.16 (primary)
  [OK]       uptime                 Up 2m 28s (since 2026-12-11 04:53:29 UTC)
  [OK]       connections            2 of 100 connections in use (2.0%): 2 active, 0 idle, 0 idle in transaction
  [OK]       database_size          2 database(s), 14.7 MB total; largest: opendba_test (7.4 MB)
  [OK]       long_running_queries   No active queries running longer than 5m 0s
  [OK]       blocking_sessions      No sessions are blocked by locks

Target:  pg16-limited-role (postgresql) 127.0.0.1:5432/opendba_test
Overall: UNKNOWN  (7 checks: 6 ok, 0 warning, 0 critical, 1 unknown; 26 ms)
  ...
  [UNKNOWN]  long_running_queries   Cannot confirm: no long-running queries among the sessions visible to this role, but 1 session(s) of other users are hidden from it
              -> Grant the monitoring role pg_monitor (or pg_read_all_stats) so it can see other users' sessions; see docs/postgresql.md.

Target:  pg16-down (postgresql) 127.0.0.1:5999
Overall: CRITICAL  (1 checks: 0 ok, 0 warning, 1 critical, 0 unknown; 1 ms)

  [CRITICAL] availability           Cannot connect to 'pg16-down': connection failed: ... Connection refused ...
              -> Verify the host, port and that the database server is running.
              ...
```

A complete JSON report is in [examples/sample-report.json](examples/sample-report.json).

## Usage

```text
opendba check            [-c FILE | --from-env] [-t NAME]... [-f console|json] [-o FILE] [--no-color]
opendba targets          [-c FILE | --from-env]     # list targets (never prints secrets)
opendba validate-config  [-c FILE | --from-env]
opendba --version | --log-level LEVEL | --log-format text|json
python -m opendba ...                              # equivalent to the opendba command
```

Config discovery: `--config` > `$OPENDBA_CONFIG` > `./opendba.yaml`.

| Exit code | Meaning |
|---|---|
| 0 | all checks OK |
| 1 | worst result is WARNING |
| 2 | worst result is CRITICAL |
| 3 | worst result is UNKNOWN (a check could not determine health) |
| 4 | usage or configuration error; nothing was checked |

Scheduling example (cron or a systemd timer): [examples/cron-check.sh](examples/cron-check.sh).
Report files are created with owner-only permissions (`0600`).

## Configuration

See [config/opendba.example.yaml](config/opendba.example.yaml) (fully commented) and
[docs/checks.md](docs/checks.md) for what each threshold means. Highlights:

* `thresholds` at the top level apply to every target; a target may override individual levels.
  Limits are inclusive; set a level to `null` to disable it.
* `include_query_text: false` (default) means SQL text is never collected. If you enable it, text
  is literal-redacted and truncated, which is a safety net rather than a guarantee.
* `${VAR}` and `${VAR:-default}` are expanded from the environment in string values.

## Dashboard

The Streamlit dashboard is planned for Phase 4. There are intentionally **no screenshots** yet,
because the dashboard does not exist; this section will gain real ones when it does.

## Security considerations

Read [SECURITY.md](SECURITY.md) for the model and for reporting vulnerabilities. In short:

* Use a dedicated, unprivileged login (`pg_monitor`), a connection limit, and `sslmode=verify-full`
  for remote servers. OpenDBA logs a warning when a remote connection does not enforce TLS.
* Keep credentials in the environment or `~/.pgpass`, never in the config file or the repository.
* Reports and logs describe your infrastructure: treat them as internal. Reports are written
  `0600`; logs go to stderr so you control where they land.
* Checks that need more than a default login say so (`required_privilege` in every result and
  in [docs/checks.md](docs/checks.md)). **Nothing in Phase 1 needs superuser.**
* Redaction of secrets and SQL literals is best-effort. The primary protection is not
  collecting that data in the first place.

## Roadmap

| Phase | Scope | State |
|---|---|---|
| 1 | Architecture, PostgreSQL connector, basic health checks, docs | **Done (this release)** |
| 2 | Advanced PostgreSQL monitoring, CSV/HTML reports | Next |
| 3 | Oracle connector and checks | Planned |
| 4 | Alerting (console, structured logs, email), dashboard, history | Planned |
| 5 | Security review, test hardening, docs and release preparation | Planned |

Details and non-goals: [docs/roadmap.md](docs/roadmap.md).

## Documentation

[Installation](docs/installation.md) · [PostgreSQL setup](docs/postgresql.md) ·
[Oracle setup (planned)](docs/oracle.md) · [Check reference](docs/checks.md) ·
[Troubleshooting](docs/troubleshooting.md) · [Architecture](docs/architecture.md) ·
[Roadmap](docs/roadmap.md) · [Versioning](docs/versioning.md) ·
[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

## Contributing

Contributions are welcome; start with [CONTRIBUTING.md](CONTRIBUTING.md). The quickest useful
contributions are new read-only checks (with an integration test), documentation fixes, and
reports of how the checks behave on PostgreSQL versions or managed services we have not tested.

## License

[MIT](LICENSE).
