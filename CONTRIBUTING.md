# Contributing to OpenDBA Toolkit

Thanks for helping! This project is for DBAs, so the most valuable contributions come from people
who run databases. You do not need to be an expert to contribute: documentation fixes, bug
reports with redacted output, and "this check misled me on version X" reports are all useful.

## Ground rules (the project's non-negotiables)

1. **Read-only.** Nothing may modify a monitored database. All SQL must pass
   `connectors/base.py::ensure_read_only_sql`. Suggest actions in recommendations; never perform them.
2. **Honest results.** If a check cannot see something (privileges, missing extension, old server),
   it reports `UNKNOWN` or a blind-spot note, never a false `OK`.
3. **No secrets.** No credentials, real hostnames, or real SQL in code, tests, fixtures, docs,
   issues or logs. Do not add features that read passwords from config files.
4. **Do not claim what is not verified.** In particular: metadata is not a restore test, and docs
   must not describe unimplemented features as available.

## Development setup

```bash
git clone https://github.com/OWNER/opendba-toolkit.git && cd opendba-toolkit
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

## Checks to run before opening a pull request

```bash
ruff check src tests            # lint (rules: E,F,W,I,B,UP,SIM,C4,RUF,PT)
ruff format src tests           # formatting (CI runs `ruff format --check`)
mypy                            # strict type checking
pytest tests/unit               # no database needed; add --cov for coverage
```

Integration tests need a **disposable** PostgreSQL server and a superuser (see
[docs/postgresql.md](docs/postgresql.md#running-the-integration-tests)):

```bash
docker run --rm -d --name opendba-pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16
export OPENDBA_RUN_INTEGRATION=1 PGHOST=localhost PGUSER=postgres PGPASSWORD=postgres PGDATABASE=postgres
pytest tests/integration -v
```

CI runs the same on Python 3.11-3.13 and PostgreSQL 14-18.

## Adding a check

Follow [docs/architecture.md](docs/architecture.md#adding-a-check). A check PR should contain:

* the `Check` class and its registration,
* a unit test using `FakeConnector` for every status branch (OK/WARNING/CRITICAL/UNKNOWN paths),
* an integration test if it reads real catalog views - ideally one run as a `pg_monitor` role and
  one as a plain role, to prove the unprivileged behaviour,
* documentation in `docs/checks.md`, a threshold entry (if any) in `core/thresholds.py` and
  `config/opendba.example.yaml`,
* a `CHANGELOG.md` line under *Unreleased*.

Tip: write the SQL so that it works on the oldest PostgreSQL version in the CI matrix, or gate on
`server_version_num` and say so in the check's documentation.

## Code style

* Python 3.11+, full type hints (`mypy --strict` must pass), docstrings on public classes and
  functions explaining *purpose and behaviour*, not restating the code.
* Parameterise SQL (`%s`); never interpolate values. Constant SQL fragments may be concatenated.
* Keep functions small and testable; inject clocks and connectors instead of patching globals.
* Error messages must be actionable and must not contain secrets.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/), imperative mood, one logical
change per commit:

```
feat(postgresql): add replication lag check
fix(connections): count hidden sessions for unprivileged roles
docs(troubleshooting): explain UNKNOWN for long_running_queries
test(integration): cover blocking detection without pg_monitor
chore(ci): add PostgreSQL 18 to the integration matrix
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`.
Breaking changes: add `!` (e.g. `feat(config)!: rename threshold`) and describe it in the body
and in the changelog.

## Pull requests

* Branch from `main`; keep PRs focused and reasonably small.
* Fill in the PR template; link the issue.
* Be ready to explain what happens on a server where your SQL cannot see everything.
* A maintainer review is required; CI must be green.

## Reporting bugs, requesting features, security

* Bugs and features: use the issue templates. Redact credentials, hostnames and SQL.
* Vulnerabilities: **do not open a public issue** - see [SECURITY.md](SECURITY.md).

## Licensing

By contributing you agree that your contributions are licensed under the [MIT License](LICENSE).
