# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates are real commit dates; nothing is backdated.

## [Unreleased]

### Changed
- 2026-12-14: Scope changed from the Raspberry Pi scope-side box to job-specific software stacks for smart glasses (D-020). New `README.md`, `docs/TRANSITION.md`, `docs/ARCHITECTURE.md`, `docs/SAFETY.md`, `docs/ROADMAP.md`.
- 2026-12-14: November design (`ARCHITECTURE`, `BOM`, `SAFETY`) moved to `docs/archive/2026-11-scope-side-box/`.
- 2026-12-14: Decision log split: D-001 to D-019 kept as `docs/decisions/legacy-log-D001-D019.md`; new decisions one file each in MADR format (D-020 to D-024).
- 2026-12-14: `CLAUDE.md`, `CONTRIBUTING.md` and `.gitmessage` updated for the new scope.

### Added
- 2026-12-14: `SECURITY.md` (what never goes in this public repo, reporting, safeguards) and a pull request checklist.
- 2026-11-04: Repository created: README, changelog, decision log, devlog template, commit conventions.
- 2026-11-04: `docs/ARCHITECTURE.md`, `docs/SAFETY.md`, `docs/BOM.md`; decision D-016 (repo layout).
- 2026-11-04: `CLAUDE.md` rules for AI coding sessions.

### Changed
- 2026-11-07: Hardware docs synced with the verified hardware research: `docs/BOM.md` (≈ $623 VITURE v0 kit), display and power path in `docs/ARCHITECTURE.md`, README Phase 0 split into 0a/0b.
- 2026-11-07: Decision log synced: D-017, D-018 (hardware on hold, simulators first), D-019 (pending: v0 glasses).
- 2026-11-04: `.gitignore` merged with external review entries; PNG/JPG kept tracked for the red-only asset check.
- README layout now matches D-016 (Python package under `src/alidade/`).
