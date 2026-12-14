# Working conventions

## Commits
[Conventional Commits](https://www.conventionalcommits.org/), scoped by component:

```
<type>(<scope>): <what changed, imperative, ≤ 72 chars>

<why, and any measured numbers>
Refs: D-020 / phase 2
```

Types: `feat`, `fix`, `test`, `perf`, `docs`, `build`, `ci`, `refactor`, `chore`, `exp` (experiment result).
Scopes: `core`, `alerts`, `stream`, `hud`, `drone`, `astro`, `sim`, `docs`.

Examples:
- `feat(drone): read battery and height from PX4 SITL over MAVSDK`
- `test(alerts): battery rule fires at 30% and 20%, clears on recovery`
- `perf(stream): device-to-HUD p95 210 ms on local Wi-Fi (200 samples)`

Set the template once: `git config commit.template .gitmessage`

## Branches
`main` always runs against the simulators. Work on `feat/<thing>`, `docs/<thing>` or `exp/<thing>` and merge with a pull request, even solo, so each change has a written record.

## Decisions
Anything that changes scope, architecture, interfaces, safety or what goes public gets a record in `docs/decisions/` in the same pull request. See [docs/decisions/README.md](docs/decisions/README.md).

## Never commit
See [SECURITY.md](SECURITY.md). In short: no secrets, no personal information, no application or pitch text, no pricing, no names of people contacted.
