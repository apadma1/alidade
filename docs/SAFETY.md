# Safety

Status: rules defined, not yet implemented.

## The rule

**Version 1 stacks only read.** No code in Alidade v1 sends a command to a drone, mount, camera or any other device. Adapters expose read methods only. ([D-023](decisions/0023-read-only-v1-stacks.md))

This keeps a bug in Alidade from moving anything. The worst case in v1 is a wrong or late number on the display, so the display itself has to make staleness obvious.

## Display safety

| Rule | Why |
|---|---|
| Every field shows its age, and goes grey after 3 seconds without an update | A pilot must never trust a frozen number |
| "Stream lost" is a spoken alert | The most important alert is that the others stopped working |
| Alerts are short and repeat at a fixed interval until cleared | Spoken alerts have to be heard over wind and motors |
| Drone stack never covers the center of the view | The pilot's job is to see the aircraft |
| Astro stack renders red only, with no green or blue light | Protects night vision |

Alidade does not replace a pilot's own instruments or any rule they fly under. The drone stack's 400 ft alert is an aid, not a guarantee of compliance.

## If a control path is ever added

Control needs a new decision record first. Then the November 2026 law applies:

1. Voice, the HUD and any language model can only produce a typed intent. They never talk to a device.
2. A deterministic guard (plain code, no model, same input gives the same answer) approves or rejects every intent.
3. Abort skips every queue.
4. A suite of deliberately unsafe commands must be rejected 100% before the path ships, and stays in CI.

The astro rule table (Sun avoidance, horizon limit, meridian flip, mount limits, rate limit, low confidence, abort) is kept in [archive/SAFETY.md](archive/2026-11-scope-side-box/SAFETY.md) as the starting point.
