# FORM — Personal Gym Tracker V2

A mobile-first, installable PWA for logging Push/Pull sessions by the workout you actually perform, not by weekday. Interface labels are Vietnamese; exercise names and gym terminology remain in English where appropriate.

## What's included

- Four editable templates: Push A, Pull A, Push B, Pull B.
- Start a Push or Pull session on any date. Skipping Thursday and training Friday does not break the cycle.
- Smart suggestion for A/B based on the most recent completed session, with the option to choose the other template.
- Exercise library imported from the `Exercises` sheet only: 46 populated rows, consolidated to 45 unique exercise names (the duplicate Seated Cable Row entry is consolidated).
- The latest recorded workbook load/value and date are shown for each exercise.
- Supports free-form loads such as `22.5kg`, `15kg/b`, `Mức 4`, `BW`, or `Assisted 20kg`.
- Per-set load, reps, RIR and completion tick; add/remove sets; add/remove/reorder template exercises.
- Session date can be changed. Session drafts auto-save while entering set data.
- Session history, category-level logged-set overview, JSON backup/restore and CSV export.
- Local storage and offline shell caching. No account, paid API, subscription or server database.

## Workbook data and limitations

- Only the `Exercises` sheet was used. The other two sheets were intentionally ignored.
- The workbook contains exercise names and date-stamped load/level values, but does not contain reliable set-by-set reps, RIR, or a definitive Push A/Pull A/Push B/Pull B assignment. V2 imports the last value/date as a reference; it does not invent historical reps or RIR.
- The last record is selected by the maximum actual date in the header, not simply the rightmost non-empty cell. The workbook contains one out-of-sequence date header.
- The default four templates and set/rep targets are editable starting points. They are not claimed to be a reconstruction of undocumented daily splits in Excel. Review the templates before your first real workout.
- Some muscle-description cells in the workbook appear inconsistent with exercise names (for example, triceps isolation rows labelled as upper trapezius). V2 classifies exercises by their names for navigation and does not treat those percentage descriptions as validated scientific stimulus data.
- Values such as `Mức 13` remain text machine-level labels; they are not converted to kilograms. `Yes` records are shown as historical entries but are not inserted into the load input.

## Deploy V2 to your existing GitHub Pages site

1. Download and unzip `personal-gym-tracker-v2.zip`.
2. Open your existing GitHub repository `personal-gym-tracker`.
3. Replace the old app files with **all files from inside** the unzipped `personal-gym-tracker-v2` folder. Keep `index.html` at repository root.
4. On GitHub, use **Add file → Upload files**, drag in the V2 files, and commit the changes. If GitHub shows old files that are not in V2, remove old app assets (`app.js`, `styles.css`, `sw.js`, old manifest/icons) so there is no ambiguity. Do not delete repository settings.
5. Keep GitHub Pages configured as `Deploy from a branch` → `main` → `/(root)`.
6. Wait for the Pages deployment to finish, then open the same `github.io` URL.
7. On iPhone Safari, reload the page. If the previous version remains cached, close the installed web app, open the URL in Safari and reload once. V2 uses a new service-worker cache name and replaces the old shell after activation.
8. If you already logged real workouts in V1, open V1 first and use Settings → Export backup. After V2 is published, open V2 → Settings → Import backup and select the V1 JSON file. V2 includes a migration path for the V1 export format; mapped exercise names are matched to the new library and unmatched old exercises are retained as custom exercises.
9. Add to Home Screen again if the old app name/icon remains: Safari Share → Add to Home Screen.

## Use

- Today → Push or Pull → accept the suggested A/B template or choose the alternative.
- The app suggests the next matching session in the four-workout cycle based on your last completed session. It does not force a weekday.
- The latest exercise record appears above each exercise. The load field is prefilled where the previous value is a usable load/level.
- Enter actual load, reps and RIR for each set. The load field accepts free text so dumbbell-per-hand and machine-level notation both work.
- Tick the checkmark when a set is completed. Add or remove sets as needed.
- Edit split on the home screen to add, remove or reorder exercises in each template.
- Settings → Export backup to download JSON. Import backup replaces the current local log after confirmation. CSV exports one row per set for Excel.

## Data storage

Workout records are stored in local browser/app storage on the device, not in GitHub. Export JSON regularly, especially before clearing Safari website data, changing phones, or reinstalling the web app. Depending on iOS behavior, Safari and an installed Home Screen web app can maintain separate website data stores; export the backup from the same app context where you log workouts. V1 uses IndexedDB and V2 uses localStorage; use the V1 JSON export/import migration above if you need to carry old sessions forward.

## Technical checks

- `app.js` passes JavaScript syntax validation.
- `exercises.json` and `manifest.webmanifest` are valid JSON.
- All default template exercise names match entries in the imported library.
- HTTPS is provided automatically by GitHub Pages; service worker/PWA installation requires HTTPS or localhost.
