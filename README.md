# splash-testdata

Fixtures for [SPLASH](https://github.com/danieljprice/splash) CLI / render regression tests.

SPLASH CI clones this repository at **latest `main`** (no pinned release). Keep dumps small (a few MB). Do not add 100 MB science snapshots here.

## Layout

| Path | Purpose |
|------|---------|
| `datafiles/binary_00000` | Small Phantom dump (~3 MB; 42255 gas, 2 sinks) used by CI |
| `config/render_testing.{defaults,limits,units}` | Splash prefix files for this dump |
| `control_images/*.png` | Reference PNGs for perceptual-hash comparison |
| `expected_hashes.json` | Source of truth: `imagehash.phash` hex strings + Hamming tolerances |

## Updating goldens

1. Re-render on **Linux** (`ubuntu-latest` or similar), never treat macOS splash output as goldens (fonts/cairo differ).
2. Replace files under `control_images/` as needed.
3. Recompute hashes with `imagehash.phash` and update `expected_hashes.json`.
4. Commit and push to `main`. Splash CI picks up the change on the next run.

Current `control_images/` (except `badplot.png`) were rendered from `datafiles/binary_00000` with the prefix files in `config/`. macOS and Linux splash/cairo output can differ, so if CI on `ubuntu-latest` fails the hashes, re-render those PNGs on Linux and update this file.

## Negative control

`control_images/bad_plot.png` is an intentionally dissimilar image used to ensure the matcher is not vacuously soft.
