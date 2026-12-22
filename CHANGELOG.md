# Changelog — Meridian Exchange

## 2.1.0-falconhub.1 — 2026-12-21
- Guard `ensureG` against missing `stats`/`opt`/`perks` in corrupt saves; `load()` requires object `stocks`.

## 2.0.0-falconhub.1 — 2026-12-21
- Save export/import JSON (download + file/paste import, validated, reloads after import) for `mx-save-v1` + `mx-blitz-best`; export includes the seed
- Seed: a seed is stored (`fh2-seed-meridian`), displayed in the FalconHub bar, included in exports, and settable via the Seed button (resets the session counter and reloads). `Math.random` is replaced before the game script runs with a mulberry32 stream derived from seed + session counter, so the same seed + same session number reproduces the same random sequence

### Deferred
- Full run reproducibility also depends on player actions/timing and the existing saved market state; seed alone does not replay a run

## v1 — original upload

- As uploaded; see README for the original description.
