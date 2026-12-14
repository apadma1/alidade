# Architecture

Status: design only. Nothing below is built in this repository yet. Numbers are targets to measure, not results.

## Context

```
  Equipment the user owns            Alidade                         What the user sees
  ───────────────────────            ───────                         ──────────────────
  Drone (MAVLink over UDP)   ──►  adapter ─┐                      ┌─► Display glasses (web app)
                                           ├─► core ─► WebSocket ─┤
  Telescope rig (ASCOM       ──►  adapter ─┘   fields              └─► Phone in landscape
  Alpaca over HTTP)                            alerts                   + spoken alerts
```

The core runs on a computer the user already has next to the equipment: the drone's ground-control phone or laptop, or the telescope's capture computer. Heavy work (flight control, image capture and stacking) stays on the equipment. Alidade only reads, picks out a few numbers and shows them.

## Components

| Component | Responsibility | Notes |
|---|---|---|
| Adapter | Connects to one kind of device and emits raw readings | One per protocol. Read-only in v1 (D-023). |
| Field map | Turns raw readings into named, unit-tagged fields | Declared per stack, not coded |
| Alert engine | Evaluates rules on fields; raises, repeats and clears alerts | Deterministic, tested per rule |
| Stream server | Pushes fields and alerts to connected displays over WebSocket | Local network only by default |
| HUD | Draws the stack's layout and speaks alerts with text-to-speech | Plain HTML and JavaScript (D-021) |

## Anatomy of a stack

A stack is a manifest plus one adapter. Adding a job should not change the core.

| Part | Drone stack | Astro stack |
|---|---|---|
| Adapter | MAVSDK (Python) on MAVLink, UDP 14540 | alpyca on ASCOM Alpaca, HTTP 11111 |
| Simulator | PX4 SITL | ASCOM Alpaca simulators (camera, mount, focuser, weather) |
| Fields | Height above takeoff, battery %, distance home, ground speed, satellites, flight mode | Exposure progress and frame count, target and tracking state, focuser position, cloud cover, temperature and dew point |
| Alerts | Battery 30% and 20%; approaching 400 ft AGL; too far from home | Clouds rising; temperature near dew point; sequence finished |
| Display | High-contrast, large type | Red-only night mode |

## Data contract

The core sends one JSON message per update. Fields carry units so the HUD never guesses.

```json
{
  "v": 1,
  "stack": "drone",
  "ts": "2026-12-14T03:14:07.512Z",
  "fields": {
    "height_m":   {"value": 87.4, "unit": "m"},
    "battery_pct": {"value": 31, "unit": "%"},
    "home_dist_m": {"value": 412, "unit": "m"}
  },
  "alerts": [
    {"id": "battery_low_30", "level": "warn", "text": "Battery thirty percent", "active": true}
  ]
}
```

Rules for the contract:
- `v` changes only on a breaking change; additions are not breaking.
- Every field has a unit, or `null` for unitless values.
- Alerts are idempotent: the same `id` stays active until its condition clears, so a display that reconnects shows the right state.

## Quality targets

| Attribute | Target | How it will be checked |
|---|---|---|
| Freshness | Device reading to HUD update under 500 ms on a local network | Latency harness in `tests/` |
| Alert reliability | Every alert rule has a passing test at, above and below its threshold | Unit tests |
| Offline | Full read, alert and display loop with no internet | Simulator test with networking off |
| Safety | No code path writes to a device in v1 | Test that the adapters expose no write methods; code review |
| Privacy | No location, video or session logs leave the user's machine | Design rule; no telemetry in v1 |

## Display targets

- **Phone first.** A landscape phone shows the same HUD page during development and demos. Demos say plainly that it is the glasses layout running on a phone.
- **Display glasses next.** Meta's display glasses accept web apps, which is why the HUD is a web page. The device test is a phase gate in the [roadmap](ROADMAP.md).
- **No camera use in v1.** Neither stack needs the glasses camera, which keeps them on the most open developer path.

## Risks

| Risk | Mitigation |
|---|---|
| Glasses makers change or restrict developer access | Keep the HUD a plain web page; phone stays a supported display |
| A wrong or stale number misleads a pilot | Show data age on every field; alert when the stream stops |
| Protocol differences across drone and telescope brands | Open protocols only (D-022); one adapter per protocol, not per brand |
| Scope creep into control | Read-only v1 (D-023); control needs its own decision and the guard |
