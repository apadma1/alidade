# D-023: Version 1 stacks are read-only

- Status: accepted
- Date: 2026-12-14
- Tightens: D-005
- Owner: founder

## Context

The November design let voice commands move a telescope mount through a safety guard. The new stacks are about showing data, and a drone in flight is a much higher-stakes device than a mount.

## Options

1. Allow commands through the guard from the start.
2. Read-only in v1; control only after its own decision and a passing unsafe-command suite.

## Decision

Option 2. Adapters expose read methods only. The guard design from November is kept for a future astro control path.

## Consequences

- The worst v1 failure is a wrong or stale number, so the HUD must show data age and alert when the stream stops (see SAFETY.md).
- Some demo value (voice "go to M51") is given up for now.
