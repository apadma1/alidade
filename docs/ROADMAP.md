# Roadmap

Phases end on evidence, not on dates. Each gate is something that can be shown to another person.

| Phase | Goal | Gate (evidence that ends the phase) |
|---|---|---|
| 1. Core | Shared core and HUD working end to end | Fake feed → field map → alert → HUD with spoken alert, all with tests |
| 2. Two stacks in simulation | Drone and astro stacks on the same core | Live PX4 SITL and Alpaca simulator data on the HUD; every alert rule tested; a short screen recording of both |
| 3. Real equipment | Both stacks on real gear | One full astrophotography session on a real mount and camera, and one real flight's telemetry, each with a written log of what broke |
| 4. Display glasses | The HUD on glasses | One layout running on display glasses or the maker's simulator, with measured latency |
| 5. Users | Learn what people need and would pay for | Interviews with drone pilots and astrophotographers, recorded as findings in the devlog |
| 6. Third stack | Prove the core is general | A third job added with no change to the core's interfaces |

## Not planned

- Commanding equipment (see [SAFETY.md](SAFETY.md)).
- Using the glasses camera.
- Running imaging, stacking or flight control on the glasses or phone.

Changes to this roadmap go through a decision record when they change scope.
