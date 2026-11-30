# Deborah's Adventures — endpoint and Level 5 fix

This package updates the existing GitHub Pages version without changing its URL or saved-progress key.

## Fixes in this update
- The path-point picker now checks every generated point, including the final endpoint.
- A tap within 42 CSS pixels of the visible route endpoint selects the exact endpoint.
- Reaching the endpoint reliably starts the chest, key, and completion sequence.
- Level 5's birthday screen now also confirms that the Chocolate Key was collected and shows the normal key message.
- The service-worker cache version is bumped so browsers can install the updated files.

## Upload
Upload the contents of this folder to the root of the existing GitHub repository, replacing the files with the same names. Keep the existing repository and GitHub Pages settings. The live URL and QR code do not change.

## Progress preservation
The existing localStorage key (`deborahs_adventures_visual_v1_save`) and save-data structure are unchanged. Do not press the in-game RESET PROGRESS button. As with any browser update, keep a backup of the current repository before replacing files.
