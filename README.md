# Personal Gym Tracker PWA

A free, offline-capable, single-user workout logger for iPhone. No account, server database, analytics, ads, subscription, or third-party API.

## Preloaded routine

The V2 four-day split is included exactly as recovered from the user's 29 Nov 2026 program:

- Tuesday — Push A
  - Incline Dumbbell Press — 3 × 8–12
  - Vertical Chest Press — 3 × 8–12
  - Seated DB Lateral Raise — 3 × 10–20
  - Cable Lateral Raise — 3 × 10–20
  - Overhead Cable Triceps Extension — 3 × 10–15
  - Hack Squat — 3 × 8–12
- Thursday — Pull A
  - Pull-up / Chin-up — 3 × 8–12
  - Cable Lat Pulldown — 3 × 8–12
  - Seated Cable Row — 2 × 8–12
  - Chest-Supported Row — 2 × 8–12
  - Pec Deck Reverse — 3 × 12–20
  - Incline DB Curl — 3 × 8–12
  - Cable Crunch — 3 × 10–15
- Saturday — Push B
  - Incline Dumbbell Press — 3 × 8–12
  - Vertical Chest Press — 3 × 8–12
  - Seated DB Lateral Raise — 3 × 10–20
  - Cable Lateral Raise — 3 × 10–20
  - EZ-Bar Skull Crusher — 3 × 8–12
  - Cable Pushdown — 3 × 10–15
  - Lying Leg Curl — 3 × 10–15
- Sunday — Pull B
  - Pull-up / Chin-up — 3 × 8–12
  - Single-Arm Cable Lat Pulldown — 3 × 8–12
  - Chest-Supported Row — 2 × 8–12
  - Seated Cable Row — 2 × 8–12
  - Pec Deck Reverse — 3 × 12–20
  - Preacher Curl — 3 × 8–12
  - DB Hammer Curl — 3 × 8–12
  - Hanging Leg Raise — 3 × 8–15

RIR target: 1–3. Weight fields start blank because no verified working weights were available. For repeat exercises, the latest logged set weights are suggested automatically; reps are entered for the current session.

## Deploy free with GitHub Pages

1. On a computer or iPhone browser, sign in to GitHub and create a new **public** repository, e.g. `personal-gym-tracker`. Public repositories can use GitHub Pages on the free plan.
2. Upload the contents of this folder to the repository root. The root must contain `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `sw.js`, and both icon PNG files. Do not upload only the ZIP file.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to complete. Your URL will look like `https://YOUR-USERNAME.github.io/personal-gym-tracker/`.
7. Open that HTTPS URL in **Safari on iPhone**. Tap **Share → Add to Home Screen**. If offered, enable **Open as Web App**, then tap **Add**.
8. Launch the new Home Screen icon. Complete a test workout with dummy values, export a JSON backup, and verify the backup file is present. Delete the dummy workout only after confirming the backup.

## Data and backup

- Workouts and drafts are stored in IndexedDB in the browser's local site storage.
- Export JSON regularly using **Settings → Export backup**. This includes workouts and drafts.
- Import a JSON backup using **Settings → Import backup**. Records with matching IDs are replaced; other records remain.
- CSV export is for spreadsheet analysis; JSON is the full restore format.
- Do not clear Safari website data or delete the app before exporting a backup. Local data is not synced between devices.

## Updating the app

Upload changed app files to the same repository. The service worker cache version is `personal-gym-tracker-v1`; increment that string in `sw.js` when shipping a new version so installed copies refresh their cached assets.

## Notes

- This first version is intentionally local-only. GitHub Pages hosts the app code, not personal workout data.
- The app uses the browser's local date to determine the scheduled session.
- Rest days show the next scheduled workout; they do not create a workout record until started.
- Muscle volume counts completed logged sets by each exercise's primary muscle group. It does not estimate secondary-muscle overlap.
