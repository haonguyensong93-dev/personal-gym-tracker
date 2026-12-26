# FORM — Personal Training Log V4

## V4 changes
- Premium visual refresh with a high-detail front/back anatomy illustration.
- Per-exercise completion only: one Mark/Done action per exercise; no set checkboxes or set-count management.
- Per-exercise load input hints: bodyweight, assisted, machine level, free load / kg per side.
- Previous Performance now checks imported Excel history and new completed FORM sessions, sorted by actual date.
- 1,489 historical exercise/date records imported from the `Exercises` sheet as a separate private JSON file.
- Muscle coverage overview counts historical exercise records by primary muscle category. It does not pretend to calculate sets, direct/indirect stimulus or physiological activation.
- Existing V3 local workout data migrates automatically to the V4 storage key on first load where the browser retains the same origin data.

## IMPORTANT: keep the historical import file private
This repository is public. Do **not** upload `FORM_Historical_Import_2025-10-03_to_2026-12-24.json` to GitHub. It contains personal exercise history and load values.
Upload only the application files listed below. Import the private history JSON directly into FORM from Settings → Import Excel history.

## Deploy V4 to the existing GitHub Pages repository
1. Download and unzip `personal-gym-tracker-v4.zip`.
2. Open the existing GitHub repository `haonguyensong93-dev/personal-gym-tracker`.
3. Upload all app files from the V4 folder to the repository root, replacing old versions.
4. **Do not upload** `FORM_Historical_Import_2025-10-03_to_2026-12-24.json`.
5. Commit changes and keep GitHub Pages configured as `main` → `/(root)`.
6. Wait for the green `github-pages` deployment.
7. Open the existing website URL in Safari and refresh. V4 uses service-worker cache name `form-pwa-v4`.
8. Open FORM → Settings → Import Excel history → select the private JSON file.
9. Confirm the import. Check Home for the imported-record count and Overview for muscle-category coverage.
10. Immediately open Settings → Export backup and save a local copy. This backup now includes the historical records and new FORM logs.

## Historical data audit
- Source: `Gym Timetable(1).xlsx`, sheet `Exercises` only.
- Date range available in the workbook: 2025-10-03 through 2026-12-24.
- 1,489 unique exercise/date records after deduplicating the repeated Seated Cable Row row.
- 43 exercises have historical records; the exercise library contains 44 entries (T-Bar Row Machine has no historical value).
- Workbook does not provide reliable set-by-set reps or RIR. These fields are not invented.
- `Yes` cells for bodyweight movements are retained as raw values and mapped to `BW` as the load context for Chinup/Pullup, Hanging Leg Raise and Decline Sit-up.
- No Push/Pull session type is inferred for historical dates. Historical rows remain an archive, not fabricated workout sessions.
- The workbook contains no dated records from 2025-09-18 through 2025-10-02; no data is generated for this gap.

## Exercise logging
- Choose Push or Pull on any date and accept the A/B recommendation or choose the alternative.
- Update the load field as appropriate: `25kg`, `12.5kg/bên`, `Mức 4`, `BW`, `BW + 5kg`, `Assisted 20kg`.
- Enter reps as a free-form summary such as `12 / 10 / 9`; enter RIR if useful.
- Tap Mark once per exercise. You decide how many sets to perform.
- Finish the workout to save it. Previous Performance uses the most recent dated record from either the imported Excel archive or completed FORM sessions.

## Data storage
Workout records are stored locally on the device. GitHub Pages hosts only the application code. Export JSON backups regularly, especially before clearing Safari website data, reinstalling the PWA or changing phones.
