# Alidade

Job-specific software stacks for smart glasses. Each stack connects to equipment the user already owns, shows the few numbers that matter in their line of sight, and speaks up when something needs attention.

The first two stacks are for people whose eyes have to stay off a screen:

| Stack | Who it's for | Reads from | Develop against |
|---|---|---|---|
| Drone | Drone pilots who must keep the aircraft in sight | MAVLink, via MAVSDK | PX4 SITL simulator |
| Astro | Astrophotographers working at the telescope in the dark | ASCOM Alpaca, via alpyca | ASCOM Alpaca simulators |

Both run on one shared core. A new job is a new adapter, a field layout and a set of alert rules, not a new product.

## Status

**Pre-product.** This repository holds the design and decision record. No code is in it yet; code lands here with tests, following the no-stubs rule in [D-016](docs/decisions/legacy-log-D001-D019.md).

The project changed scope in December 2026, from a Raspberry Pi box at the telescope to software stacks for many jobs. [docs/TRANSITION.md](docs/TRANSITION.md) explains what changed, what was retired and what carried over.

## Read next

| Document | What it covers |
|---|---|
| [docs/TRANSITION.md](docs/TRANSITION.md) | The move from the November "scope-side box" to job stacks |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Shared core, stack anatomy, data contract, quality targets |
| [docs/SAFETY.md](docs/SAFETY.md) | The read-first rule, and the guard any control path must go through |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Phases and the evidence that ends each one |
| [docs/decisions/](docs/decisions/) | Architecture decision records (MADR format) |
| [docs/devlog/](docs/devlog/) | Weekly engineering log |
| [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) | How work is done here, and what never goes in this repo |

## Planned layout

Folders appear when working code and tests land; none of these exist yet.

| Path | Holds |
|---|---|
| `src/alidade/core/` | Adapter interface, field mapping, alert engine, WebSocket server |
| `src/alidade/stacks/drone/` | MAVLink adapter, drone layout and alert rules |
| `src/alidade/stacks/astro/` | Alpaca adapter, astro layout and alert rules |
| `hud/` | Web heads-up display and text-to-speech, sized for display glasses and for a phone in landscape |
| `tests/` | Simulator integration tests, alert-rule tests, latency harness |

## Safety rule

Version 1 stacks only read from equipment. Nothing on the glasses, no voice command and no language model sends commands to a drone or a mount. If a stack ever gains a control path, every command goes through a deterministic guard first. See [docs/SAFETY.md](docs/SAFETY.md).

## License

Not chosen yet (D-011 is still open). Until a LICENSE file is added, all rights are reserved.
