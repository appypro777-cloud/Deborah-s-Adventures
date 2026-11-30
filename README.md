# Deborah's Adventures — all-level finish-line fix

This package updates the existing GitHub Pages game without changing its URL or saved-progress key.

## Fixes in this update
- Uses the same finish-line completion check for all 24 levels.
- Detects taps by projecting onto path segments, so taps are not dependent on landing exactly on a sampled pixel.
- Adds a forgiving finish zone at the end of every route.
- Reaching the finish automatically starts the chest, Chocolate Key, and level-completion sequence.
- Preserves the existing save key (`deborahs_adventures_visual_v1_save`) and saved progress.
- Bumps the service-worker cache to v4 so the browser requests the new game files.

## Upload
Extract this ZIP and upload all six files inside to the root of the existing GitHub repository, replacing files with the same names. Do not upload the ZIP itself or place the files in a new folder. The repository URL and QR code stay the same.

## Progress
Do not use the in-game RESET PROGRESS button. The existing save key and data format are unchanged.
