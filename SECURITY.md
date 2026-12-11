# Security policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.

Report privately through GitHub's *private vulnerability reporting*
(Repository -> Security -> "Report a vulnerability"). Maintainers: enable this feature in the
repository settings and, optionally, add a security contact email here.

Please include the affected version (`opendba --version`), a description, and reproduction steps
using **dummy** data. We aim to acknowledge reports within a few working days; this is a
volunteer-maintained project and no response-time SLA is promised.

## Supported versions

While the project is `0.x`, only the latest release receives fixes (see
[docs/versioning.md](docs/versioning.md)).

## Security model

OpenDBA is a monitoring client that you point at databases. Its security properties:

| Property | How it is achieved | Where verified |
|---|---|---|
| Cannot modify the monitored database | Server-side `BEGIN READ ONLY` transactions; client-side single-statement `SELECT/WITH/SHOW` guard; no write API on connectors | `tests/unit/test_security_helpers.py`, `tests/integration` (superuser write attempt fails with SQLSTATE 25006) |
| Does not hold credentials in files | `password`, `url`, `dsn`, `conninfo` keys are rejected; password read from the environment at connect time; config objects store only the variable *name* | `tests/unit/test_config.py` |
| Does not leak secrets into logs/errors | Driver errors are redacted before wrapping; logging formatters redact again; connection parameters are not logged | `tests/unit/test_security_helpers.py`, `test_runner.py` |
| Does not collect SQL text by default | `query` is not even selected unless `include_query_text: true`; then literal-redacted and truncated | `tests/unit/test_postgres_checks.py`, integration test |
| Bounded load on the server | `statement_timeout`, `lock_timeout`, rollback after each query, result caps, connect timeout | integration tests |
| Reports are not world-readable | Report files are created with mode `0600` | `tests/unit/test_cli_and_reporting.py` |
| Warns about unencrypted remote connections | Warning when a remote host is used without `require`/`verify-*` | `tests/unit/test_connector.py` |

### Limits - what OpenDBA does **not** protect you from

* **Redaction is best-effort.** SQL-literal redaction is heuristic; keep `include_query_text` off
  unless you need it. Reports and logs still describe your infrastructure (hostnames, database
  names, role names, application names, process IDs): treat them as internal.
* **The monitoring role is still a credential.** Use a dedicated role with `pg_monitor`, a
  connection limit, an IP-restricted `pg_hba.conf` rule, SCRAM, and `sslmode=verify-full`.
* **The SQL guard is defence in depth, not a sandbox.** The server-side read-only transaction is
  the primary control. A database administrator who grants the monitoring role write privileges
  does not change that (transactions stay read-only), but you should not grant them anyway.
* **Supply chain.** Dependencies are `psycopg[binary]` and `PyYAML` (read with `safe_load`
  only). Keep them updated; Dependabot is configured for pip and GitHub Actions. Dependency audit
  and signed releases are planned for Phase 5.
* **Alpha software.** It has not had an independent security review yet (planned: Phase 5).

## Features that need elevated privileges

Phase 1 requires **no** superuser privileges. Checks needing more than a plain login:

| Check | Needs | Without it |
|---|---|---|
| `connections` (state breakdown) | `pg_monitor` / `pg_read_all_stats` | total still correct; breakdown flagged incomplete |
| `long_running_queries` | `pg_monitor` / `pg_read_all_stats` | `UNKNOWN` if other users' sessions exist |
| `blocking_sessions` (timing, states) | `pg_monitor` / `pg_read_all_stats` | blocking still detected; reported at least `WARNING` |

Future checks will document their required privileges in the same way and in `required_privilege`
of every result.

## Hardening checklist for operators

- [ ] Dedicated `opendba_monitor` role: `pg_monitor`, `CONNECTION LIMIT`, no other grants
- [ ] `ALTER ROLE opendba_monitor SET default_transaction_read_only = on`
- [ ] `hostssl ... scram-sha-256` rule limited to the monitoring host
- [ ] `sslmode: verify-full` and `sslrootcert` configured for remote targets
- [ ] Password only via `password_env`/`PGPASSWORD`/`~/.pgpass` (mode `0600`), injected by a secret manager
- [ ] `include_query_text: false` (default)
- [ ] Report directory and logs readable by the monitoring user only
- [ ] OpenDBA run as an unprivileged OS user; config file not world-writable
