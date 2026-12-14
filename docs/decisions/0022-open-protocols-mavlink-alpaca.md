# D-022: Open protocols: MAVLink and ASCOM Alpaca

- Status: accepted
- Date: 2026-12-07 (recorded 2026-12-14)
- Owner: founder

## Context

Each stack has to read live data from equipment the user already owns, across brands, without a partnership with each maker. Both target jobs have open protocols with free simulators.

## Options

1. Vendor SDKs (for example DJI's).
2. Open protocols: MAVLink for drones (via MAVSDK, simulated with PX4 SITL) and ASCOM Alpaca for telescopes (via alpyca, simulated with the Alpaca simulators).

## Decision

Option 2.

## Consequences

- One adapter per protocol, not per brand.
- New foreign-made drone models, DJI's included, can no longer be sold in the US, and support for existing ones is uncertain, so not depending on DJI's SDK removes that risk. Drones that don't speak MAVLink are out of scope for now.
- Which US-sold drones speak MAVLink still has to be checked before user interviews.
