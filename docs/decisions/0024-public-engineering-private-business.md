# D-024: Engineering is public; business material is private

- Status: proposed
- Date: 2026-12-14
- Owner: founder

## Context

This repository is public. It now has to hold the company's engineering record, while some company material should not be public: accelerator and investor applications, pricing, dated personal goals, the names of people contacted, and anything about the founder beyond the name.

## Options

1. Everything in this repository, made private.
2. Everything public.
3. Engineering (code, design, safety, decisions, roadmap) public here; business material in a separate private repository.

## Decision

Option 3, proposed. A public engineering record shows real work to anyone evaluating the company, and a private repository keeps sensitive material out of public view.

## Consequences

- Before any commit, check it against the "never commit" list in SECURITY.md.
- Files already in this repository's history stay public even if deleted later; anything sensitive must be kept out before the commit, not removed after.
- Business decisions are logged in the private repository; this log records engineering and scope decisions only.
