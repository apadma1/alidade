# D-021: Web HUD; display glasses (Meta first) and phones

- Status: accepted
- Date: 2026-12-07 (recorded 2026-12-14)
- Supersedes: D-002, D-006, D-019. Reverses D-012.
- Owner: founder

## Context

The November design rendered a native C++ HUD to tethered VITURE glasses through one vendor cable. Meta's display glasses now accept outside web apps, and a web page also runs on any phone.

## Options

1. Native compositor for tethered glasses (November plan).
2. A native app per glasses maker.
3. One web HUD page, shown on display glasses that take web apps and on phones.

## Decision

Option 3. The HUD is plain HTML and JavaScript. Meta's display glasses are the first glasses target; a phone in landscape is the development and demo display.

## Consequences

- No glasses are needed to build or demo; demos must say when they run on a phone.
- Rendering latency is the browser's, which is acceptable for numbers and alerts, not for sky-registered overlays (D-003 deferred).
- Glasses-specific features (camera, sensors) are out of v1.
