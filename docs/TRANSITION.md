# Transition: from the scope-side box to job stacks

Date: 2026-12-14 · Decision: [D-020](decisions/0020-job-stacks-software-company.md) · Status: accepted

## Summary

Until December 2026 this repository described one hardware product: a Raspberry Pi 5 box at the telescope that controlled the mount and camera by voice and drew a red display in tethered VITURE glasses. Alidade is now a software company. It sells job-specific stacks for smart glasses that read live data from equipment the user already owns, starting with drone pilots and astrophotographers.

This document is the bridge between the two. It records what was retired, what carried over, where the old material lives, and what has to be true before the new scope counts as working.

## Why the scope changed

| Problem with the November scope | How the new scope answers it |
|---|---|
| Hardware-first. The plan needed a Pi, glasses, a battery and a ~$623 kit before the first real test, and purchases were on hold (D-018). | Software-first. Both stacks develop against free simulators, and the display runs on a phone until glasses are available. |
| One niche. Hobby astrophotography is small, seasonal and weather-bound. | Several jobs on one core. Drone pilots are a larger market where people have already paid for heads-up displays. |
| Single display path. The design depended on one glasses brand's cable and closed sensor library (D-019). | Display glasses that take web apps, starting with Meta's, plus a phone. The HUD is a web page, so it isn't tied to one device. |
| The product moved real gear from day one, so the safety case had to be complete before anything shipped. | Version 1 stacks only read. Control is a later, separately gated step. |
| "Platform" was a claim with one use case behind it. | A shared core with two different stacks proves the claim in code. |

## What was retired

| Retired | Replaced by | Where the old version lives |
|---|---|---|
| Raspberry Pi 5 scope-side box and its services (`alidade-gateway`, `-state`, `-solve`, `-stack`, `-voice`) | One shared core that runs on the user's existing computer or phone | [archive/ARCHITECTURE.md](archive/2026-11-scope-side-box/ARCHITECTURE.md) |
| Tethered VITURE micro-OLED glasses as the only display (D-002, D-019) | Web HUD for display glasses (Meta first) and phones | same |
| C++ OpenGL ES compositor (D-006) | Plain HTML and JavaScript HUD | same |
| On-box plate solving and live stacking | Imaging stays on the telescope computer; the HUD gets numbers and a thumbnail | same |
| Bill of materials and the $1,000 hardware cap | No hardware needed to develop; glasses only for the device test | [archive/BOM.md](archive/2026-11-scope-side-box/BOM.md) |
| Voice as the main control surface | Spoken alerts out; voice input is a later feature | n/a |
| Astrophotography as the only market (D-001) | Drone pilots and astrophotographers first, other hands-busy jobs later | [legacy log](decisions/legacy-log-D001-D019.md) |

## What carried over

- **The safety law.** No language model or voice path commands hardware directly. It now reads: v1 stacks are read-only, and any future command passes a deterministic guard. The November rule table is kept as the starting point for an astro control path. See [SAFETY.md](SAFETY.md).
- **Offline first.** A stack's core loop (read device, map fields, alert, display) must work with no internet.
- **Night-safe display.** The astro layout stays red-only.
- **ASCOM Alpaca.** The astro adapter still speaks Alpaca, now through the `alpyca` client.
- **Decision discipline.** Decisions keep their numbering, now one file each in [MADR](https://adr.github.io/madr/) format starting at D-020.
- **The no-stubs rule (D-016).** Files appear when they work and have a test.
- **The name.** An alidade lines your eye up with a target. That fits a company that puts the right numbers where you're looking.

## Decisions affected

| Decision | New status |
|---|---|
| D-001 Vertical wedge: field astrophotography | Superseded by D-020 |
| D-002 Display path: micro-HDMI + DP-Alt adapter | Superseded by D-021 |
| D-003 3DoF sky registration in v0 | Deferred; not needed for v1 stacks |
| D-004 Offline-first voice | Carried over as "offline first"; voice input deferred |
| D-005 LLM never commands hardware | Carried over and tightened by D-023 |
| D-006 Native C++ compositor | Superseded by D-021 |
| D-010 Live stacking engine | Out of scope; imaging stays on the telescope computer |
| D-011 License | Still open |
| D-012 Meta as a secondary client | Reversed by D-021: Meta display glasses are the first target |
| D-016 Repository layout | Carried over |
| D-018 Hardware on hold, simulators first | Carried over in spirit; no hardware is needed to build v1 |
| D-019 v0 glasses choice | Superseded by D-021 |

New decisions: [D-020](decisions/0020-job-stacks-software-company.md) scope, [D-021](decisions/0021-web-hud-display-glasses-first.md) display target, [D-022](decisions/0022-open-protocols-mavlink-alpaca.md) device protocols, [D-023](decisions/0023-read-only-v1-stacks.md) read-only v1, [D-024](decisions/0024-public-engineering-private-business.md) what goes public.

## How the repository is organized now

The layout follows two common practices:

- **Docs as code, sorted by purpose.** Explanation (TRANSITION, ARCHITECTURE), reference (SAFETY rules, data contract), and records (decisions, devlog) sit apart so each answers one kind of question, as the [Diátaxis](https://diataxis.fr/) framework recommends. How-to guides come with the code.
- **One decision per file.** Each record states context, options, the decision and its consequences, using the [MADR](https://adr.github.io/madr/) template. Superseded records stay, marked and linked to their replacement.

Engineering material is public here. Business material (pricing, applications, investor and accelerator work, people contacted, dated personal goals) is kept in a separate private place, per D-024. See [SECURITY.md](../SECURITY.md).

## What "transition done" means

The transition is finished when all of these are true:

1. The shared core streams a fake data feed to the HUD with a spoken alert, with tests.
2. The drone stack shows live PX4 SITL telemetry and fires its battery and altitude alerts.
3. The astro stack shows live Alpaca simulator data and fires its cloud and dew alerts.
4. One HUD layout loads on a display-glasses target or its simulator.
5. No document in this repository still describes the scope-side box as the plan, outside `docs/archive/`.
