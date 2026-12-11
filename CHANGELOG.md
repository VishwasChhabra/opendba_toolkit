# Changelog

All notable changes are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](docs/versioning.md).

## [Unreleased]

## [0.1.0a1] - 2026-12-11

First alpha: Phase 1 (foundation and PostgreSQL basics).

### Added
- `opendba` CLI: `check`, `targets`, `validate-config`; exit codes 0/1/2/3/4; `--from-env` mode.
- YAML configuration with validation, `${VAR}` expansion, per-target threshold overrides and a
  hard refusal of `password`/`url`/`dsn` keys (credentials come from `password_env` or libpq).
- Read-only PostgreSQL connector (psycopg 3): server-side read-only transactions, per-query
  `statement_timeout`/`lock_timeout`, rollback after every query, client-side SQL guard.
- Seven PostgreSQL checks: `availability`, `server_info` (with end-of-support warning), `uptime`,
  `connections`, `database_size`, `long_running_queries`, `blocking_sessions`.
- Explicit handling of sessions hidden from unprivileged roles (`UNKNOWN` instead of a false `OK`).
- Console and JSON reports (owner-only file permissions), structured JSON logging on stderr,
  secret and SQL-literal redaction.
- Unit tests (fake connector) and opt-in integration tests against a live PostgreSQL server.
- CI (lint, mypy, unit matrix, integration matrix PostgreSQL 14-18, build), issue/PR templates,
  documentation set.

### Known limitations
- PostgreSQL only; Oracle, CSV/HTML reports, alerting, dashboard and history are not implemented.
- No OS-level CPU/memory/disk metrics; no database growth measurement (needs history).
- Developed and integration-tested on PostgreSQL 16; other versions are covered by the CI matrix
  but were not run during development.
