# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `d14b46c`)
- Add SECURITY.md (2026-12-02, `9d3e3ba`)
- Add docs directory (2026-12-02, `84454ca`)
- Add CHANGELOG.md (2026-12-02, `3e0f936`)
- Add Wiki documentation link to README (2026-11-24, `f8d50a3`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `095d431`)
- Add a benchmark for the energy one effect run costs (2026-09-27, `82bd0ef`)
- Add aarch64 NEON paths to the fx engine (2026-09-27, `f4a1610`)
- Add the fx engine: every effect on flat primitives (2026-09-27, `1efd4b6`)

### Fixed

- normalize version to 0.1.0 (rolling release) (2026-11-27, `4909b26`)
- restore min/max clamp for NaN-safe golden parity (2026-11-26, `0ff5d61`)

### Changed

- Normalize license to GPL-3.0-or-later (2026-12-02, `a62e9cb`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `55a0382`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `032526d`)
- SigmaOS fork branding (2026-11-23, `a61e670`)
- Trim the circle optimisation write-up to its findings (2026-10-25, `9a399af`)
- Check that a run without a resize stays differential (2026-10-24, `744e25d`)
- Fall back to whole frames for control characters (2026-10-24, `5ea3461`)
- Repaint the whole frame after a resize that does not restart (2026-10-24, `275c9cc`)
- Only redraw changed terminal cells (2026-10-24, `68a5f8d`)
- Avoid redundant hashing in circle coordinate generation (2026-10-01, `afcf3c7`)
- Show each effect's speedup over Python TTE in the README (2026-09-28, `36c8e84`)
- Run each effect's oracle on tiny and negative terminals (2026-09-27, `9daa809`)
- Check the slots effects hand to the engine's entry points (2026-09-27, `0dc4bc7`)
- Check the batched step against the mirror bit instead (2026-09-27, `1971fce`)
- Index the RNG's batch plainly in fill_below (2026-09-27, `90cb9fd`)
