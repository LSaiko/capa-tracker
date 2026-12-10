# Changelog — capa-tracker

Keep-a-Changelog style; dates are commit dates from `git log`. No tagged releases; `pyproject.toml` is the version source.

## [Unreleased]
- Docs: add `Changelog.md` and `overview_architecture.md` (branch `docs/standard-docs`).

## 2026-09-22
### Added
- `CapaStore` protocol extracted from the in-memory store (`app/store.py`).
- `SqliteStore` over stdlib `sqlite3` (`app/sqlite_store.py`) with unit and integration tests.
### Changed
- The API defaults to SQLite (database file from `CAPA_DB_PATH`); the store is injected as a FastAPI dependency.
- Coverage gate: `fail_under = 100` in `pyproject.toml`.
### Docs
- README: SQLite store, `CAPA_DB_PATH`, Known limitations.

## 2026-09-20
### Added
- Phase 1: scaffold (FastAPI health, CI and Pages workflows, Explainer `CLAUDE.md`).
- Phase 2: Pydantic v2 schemas (nonconformance, RCA with banded confidence, CAPA, effectiveness, closure).
- Phase 3: 5-why wizard, fishbone categorizer with three-band routing, effectiveness scheduler.
- Phase 4: nonconformance state machine and closure gate, ReportLab closure report, `ClosureEvidence` export and JSON schema.
- Phase 5: FastAPI workflow endpoints and React/TypeScript CAPA board dashboard.
- Phase 6: full-product transition tests (100% branch coverage per commit message), CI aligned with sibling repo, README, LICENSE, fresh screenshot.
- Phase 7: related projects, interview Q&A, `CLAUDE.md` summary refresh.
### Docs
- README badges (Pages, Python, Pydantic, coverage, 21 CFR 820.100); Part 11 hook pointed at `part11-audit-trail`.

## Not built (planned, per README and `CLAUDE.md`)
- `traceability-matrix-dhf` `from_capa_closure` adapter (not built on either side).
- 21 CFR Part 11 e-signature module hooking `ClosureRecord.closed_by` (today a free-text name).
- Multiple CAPAs per nonconformance (one per nonconformance today).
- Embedding / LLM-based fishbone classifier (today a keyword heuristic).
