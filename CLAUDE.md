# CLAUDE.md: rules for AI coding sessions on Alidade

Read this before writing or changing anything in this repo.

## Project in one line
Job-specific software stacks for smart glasses: read live data from equipment the user owns, show a few fields in a web HUD, speak alerts. First stacks: drone (MAVLink via MAVSDK, PX4 SITL) and astro (ASCOM Alpaca via alpyca, Alpaca simulators). Details: `docs/ARCHITECTURE.md`. History: `docs/TRANSITION.md`.

## Current stage
Pre-product, no code yet. Check `CHANGELOG.md` and the latest `docs/devlog/` entry for what exists. Never describe planned features as built.

## Hard rules
1. **Read-only v1:** adapters expose read methods only. No code path writes to a device (D-023, `docs/SAFETY.md`).
2. **Language models never command hardware.** If control is ever added, it goes through a deterministic guard.
3. **Offline first:** the read, alert and display loop works with no internet.
4. **Astro display is red-only.** No asset or style may produce green or blue light in night mode.
5. **No stubs:** no empty files, placeholder functions or `TODO` bodies. A file appears when it works and has a test.
6. **Measure, don't guess:** latency and reliability claims need a test or benchmark in `tests/`.
7. **Public repo:** never write secrets, personal information, pricing, application text or names of people contacted into any file. See `SECURITY.md`.
8. **Archive is history:** don't build from `docs/archive/`.

## Layout (grows as code lands)
- Python 3.12 package in `src/alidade/` (`core`, `stacks/drone`, `stacks/astro`)
- Web HUD in `hud/` (plain HTML and JavaScript)
- Tests in `tests/`

## Working style
- Small PRs, one topic each, using the commit format in `CONTRIBUTING.md`.
- Scope or architecture changes add a record in `docs/decisions/`.
- Test against PX4 SITL and the ASCOM Alpaca simulators before real equipment.
- Explain changes in plain language in the PR description; the founder reviews every PR.
