# Architecture overview — capa-tracker

Concise map. Detail lives in [README.md](README.md), [docs/rca-heuristics.md](docs/rca-heuristics.md) and [docs/closure-evidence-schema.md](docs/closure-evidence-schema.md).

## Purpose
A CAPA / nonconformance workflow modelled on 21 CFR 820.100: intake, root cause analysis, corrective action, scheduled effectiveness check, closure. Closure is only possible after an `effective` check. An "Explainer" helper structures the RCA with a confidence band but never decides the root cause or the effectiveness result. Portfolio project, not a validated QMS.

## Module map
| Path | Role |
|---|---|
| `schemas/models.py` | Pydantic v2 models (`extra="forbid"`): nonconformance, RCA, CAPA, effectiveness check, closure, `ClosureEvidence` |
| `app/workflow.py` | `TRANSITIONS` table, `transition`, `apply_effectiveness`, `close` (closure gate) |
| `app/rca.py` | 5-why prompts and root/symptom flag; fishbone keyword categorizer with three-band routing |
| `app/scheduler.py` | `schedule_effectiveness_check` (due date + `CAPA_EFFECTIVENESS_INTERVAL_DAYS`, default 30) |
| `app/store.py` | `CapaStore` protocol and in-memory store (test double) |
| `app/sqlite_store.py` | `SqliteStore` on stdlib `sqlite3`; path from `CAPA_DB_PATH` |
| `app/report.py`, `app/export.py` | ReportLab closure PDF; `build_closure_bundle`, JSON export and schema generator |
| `app/main.py` | FastAPI routes; store injected via `Depends` |
| `dashboard/` | React / TypeScript / Vite CAPA board; seed mode when the API is unreachable or `VITE_BASE` is non-root |
| `tests/` | API, RCA, scheduler, schemas, workflow, SQLite store and integration |

## Data flow
```
POST /nonconformance  -> open
POST /rca             -> rca_in_progress   (suggestion + band stored with RCA)
POST /capa            -> effectiveness_pending (pending check scheduled)
POST /effectiveness-check: effective -> stays pending; not_effective -> capa_assigned (reopen)
POST /close           -> closed (409 unless check is effective for the same CAPA)
closure evidence: store -> build_closure_bundle -> ClosureEvidence -> PDF and JSON
```

## Key decisions
- **State machine with one loop**: invalid transitions raise `InvalidTransition`, surfaced as HTTP 409.
- **One bundle, two renderings**: PDF and JSON are both rendered from `ClosureEvidence`, and a test checks the committed JSON schema against the model (per README).
- **Persistence behind a protocol**: `CapaStore` extracted first (2026-09-22), then SQLite added; stdlib `sqlite3` only, no ORM or migrations (`CLAUDE.md`).
- **Keyword heuristic, not a classifier**: bands bound the cost of a wrong guess; the upgrade path is named in the code (`# ponytail:`).
- **Config via `os.getenv`**, read at call time for the effectiveness interval.
- **Coverage gate**: `fail_under = 100` in `pyproject.toml`; CI runs ruff, mypy, pytest with branch coverage on Python 3.12 and 3.13, and dashboard `tsc` plus build.

## Constraints
See `CLAUDE.md`: Pydantic v2, `pathlib.Path`, `os.getenv`, stdlib persistence, 21 CFR 820.100 language.

## Known limitations
- One CAPA per nonconformance; the reopen path replaces the ineffective action.
- Fishbone categorization is whole-word keyword matching: no synonyms or negation.
- `closed_by` is free text; no authentication or e-signature.
- SQLite file with no migrations framework.

## Planned, not built
`traceability-matrix-dhf` `from_capa_closure` adapter; 21 CFR Part 11 e-signature module. The portfolio roadmap lists further work on this repo (P09 Playwright E2E tests and P11 TypeScript agent service, planned for later in 2027); none exists in this repo today.

## Regulatory framing
21 CFR 820.100(a)(1)-(7) and (b) mapped to states in the README; the README states nothing here claims Part 11 compliance.
