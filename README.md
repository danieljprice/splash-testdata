# splash-testdata

Contains files and data for command line interface and render regression tests of [SPLASH](https://github.com/danieljprice/splash).

Github actions running on the SPLASH repo clone this repository at **latest `main`**. The repo should contain only small data files.

## Layout

| Path | Purpose |
|------|---------|
| `config/render_testing.{defaults,limits,units}` | Splash prefix files for deterministic CLI renders |
| `control_images/*.png` | Reference PNGs   |
| `expected_hashes.json` | Source of truth: `imagehash.phash` hex strings + Hamming tolerances |

## Updating reference images

1. Best to re-render on **Linux** rather than Mac as default fonts differ.
2. Replace files under `control_images/` as needed.
3. Recompute hashes with `imagehash.phash` and update `expected_hashes.json`.
4. Commit and push to `main`. Splash github actions will pick up the change on the next run.

## Negative control

`control_images/bad_plot.png` is an intentionally dissimilar image used to ensure the matcher is not vacuously soft.
