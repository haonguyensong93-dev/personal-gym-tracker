# FORM — Personal Training Log V3

## What changed in V3

- Completion is now tracked **once per exercise**, not once per set.
- Set count is intentionally not managed by the app. You decide whether to do 2, 3, 4 or another number of sets.
- Each exercise has a single summary entry for load, reps (free text such as `12 / 10 / 9`), RIR and optional note.
- The previous-session recommendation remains: the app pre-fills the last recorded load/reps/RIR for that exercise.
- Exercise cards have category icons and a visual muscle-group overview.
- Analytics show completed exercise counts by primary muscle category. This is a coverage overview, not a physiological estimate of direct/indirect stimulus.
- Existing V2 local data is migrated automatically on first V3 load where the browser retains the same origin storage.

## Deploy V3 to the existing GitHub Pages repository

1. Download and unzip `personal-gym-tracker-v3.zip`.
2. Open the existing repository `haonguyensong93-dev/personal-gym-tracker`.
3. Upload **all files inside** the `personal-gym-tracker-v3` folder to the repository root, replacing the old files. Keep `index.html` at root.
4. Commit the upload.
5. Keep GitHub Pages set to `main` and `/(root)`.
6. Wait for the green `github-pages` deployment check.
7. Open the existing website URL in Safari. Reload it. V3 uses a new service-worker cache name (`form-pwa-v3`).
8. If an installed Home Screen app still shows V2, close it, open the website in Safari, refresh, then launch the Home Screen app again.

## Important data note

V3 uses a new local data key and attempts to migrate V2 data automatically. Do not clear Safari website data or delete the old app data before opening V3 once. After V3 loads, open Settings → Export and save a JSON backup. The data remains on the device; GitHub Pages hosts only the app code.

## Logging a workout

1. Choose Push or Pull on any date.
2. Accept the suggested A/B template or choose the other one.
3. For each exercise, update the summary load, reps and RIR if desired.
4. Tap the large circle/check button once to mark that exercise complete.
5. The number of sets is not requested or tracked.
6. Finish the workout to save it to history.

The load field accepts free text, for example `25kg`, `12.5kg/bên`, `Mức 4`, `BW` or `Assisted 20kg`.

## Technical

- Static HTML/CSS/JavaScript PWA.
- Indexed only by browser localStorage for workout records; no account, server database or paid API.
- Service worker caches the app shell for offline access after the first successful load.
- Exercise library is based on the workbook's `Exercises` sheet only.
