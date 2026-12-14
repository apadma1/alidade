# D-020: Alidade is a software company selling job stacks

- Status: accepted
- Date: 2026-12-07 (recorded 2026-12-14)
- Supersedes: D-001
- Owner: founder

## Context

The November scope was a hardware product for one niche: a Raspberry Pi box that ran a telescope by voice and drew a display in tethered glasses. Hardware purchases were on hold, the display path depended on one glasses brand, and hobby astrophotography is small and seasonal.

## Options

1. Keep the scope-side box and wait for hardware.
2. A general assistant for smart glasses.
3. Software stacks for specific jobs where the user's eyes must stay off a screen, each reading equipment they already own.

## Decision

Option 3. Alidade is a software company that sells job-specific stacks for smart glasses. The first two stacks are drone pilots and astrophotography, chosen with a weighted matrix (build time, existing market, integration cost, founder fit, demo quality, buyer and risk) in which they scored highest.

Option 2 was rejected because glasses makers already ship general assistants for free.

## Consequences

- The work is software-only until the display-glasses test.
- Both stacks must share one core, or the company is two unrelated products.
- "Platform" is not claimed until someone other than the founder builds a stack.
- November hardware documents move to `docs/archive/`.
