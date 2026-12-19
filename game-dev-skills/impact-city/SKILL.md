---
name: impact-city-game-studio
description: Plan or verify a small Impact City game slice using the engine and skills already on the active branch. Use for game loops, input, assets and performance, not deployment.
---

# Impact City Game Studio

Read [project context](../../CONTEXT.md), then fingerprint the checked-out engine using `package.json`. Use the [existing library router](../README.md); this is its project adapter, not another skill library. Do not run vendored helper scripts by default.

| Intent | Read |
|---|---|
| 2D controls or HUD | [Input](../skills/disciplines/input-systems/SKILL.md) and, only if needed, [game UI](../skills/disciplines/game-ui-ux/SKILL.md) |
| 3D scene or frame rate | [Three.js scene setup](../skills/web-engines/threejs-scene-setup/SKILL.md) and [performance](../skills/disciplines/performance-optimization/SKILL.md) |
| Camera or capture | [Camera systems](../skills/disciplines/camera-systems/SKILL.md); capture only verified, cleared gameplay |

## First smoke slice: Rustgarden

Use the already-pushed `feat/3d-episode-1` branch, not a new engine. In a fresh browser profile, open `/play?play3d=1&quality=low`. Start Episode 1, move Thomas to the first marker, inspect it, observe feedback, and confirm that refresh resumes and New game resets progress. On a touch-size viewport verify the movement, Use, Ping and Clues controls, then verify `/game` still works. Keep fiction nonviolent; no new dependency, real data, model calls or external media are needed for this test.

With text access only, return a plan. With authorized build tools, record exact commit, dependency/install result, typecheck, tests and build, and browser/device receipts. A source walk or a mock does not prove the runtime. Stop on the first blocker and preserve the existing game; do not downgrade pins or route around release gates.

[Tool decisions](tools.md) distinguish what the game already uses from public discovery leads.
