# Impact City game route

1. Inspect the checked-out branch and `package.json`: Vite/React without Three is the 2D game; the existing [3D Episode 1 branch](https://github.com/executiveusa/impact-city-2026/tree/feat/3d-episode-1) adds React Three Fiber, Rapier and Spark.
2. Load [the Impact City Game Studio skill](game-dev-skills/impact-city/SKILL.md) and one specialist as needed. Do not replace the engine or duplicate the 77-skill pack.
3. For 3D, read the [project handoff](docs/specs/3d-game/00-HANDOFF.md) and [quality gates](docs/specs/3d-game/07-gauntlet-quality-gates.md). The 3D branch predates the spec-pack commit: if those files are absent on that branch, use the pinned [reference commit](https://github.com/executiveusa/impact-city-2026/tree/d12c89549ea0e9b19c5aeebb716352298d46caee/docs/specs/3d-game).

Keep `/game` as the fallback. 3D is not on `main`. Do not make a release claim without a fresh build, real playtest, and independent release decision.
