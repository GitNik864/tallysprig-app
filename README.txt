Tallysprig V9.1 — nightly Sleep Log and clearer calculated adult energy context.
Includes all V9.0 features and data compatibility; new privacy v2.2 / wellness agreement v1.1 are required.

Tallysprig V9.1 — Health Improvement (cumulative from V8.3.9)

- Optional local-only Health Improvement profile and consent
- Age-appropriate movement, hydration and sleep guidance
- Drink journal, weekly workout snapshot, and optional adult maintenance-energy context
- EVERYTHING full JSON backup includes the new wellness profile and fluid entries
- All V8.3.9 nutrition, Fitness, Workout Bank, comments, and navigation remain.
- Upload FILES INSIDE this ZIP to GitHub repo ROOT, not the ZIP or enclosing folder.
- Back up before deploying; do not clear existing app storage.

TALLYSPRIG V8.3.9 — FITNESS NAVIGATION VISIBILITY FIX

On Fitness, Workout Bank / History / Exercises each have a Back button ABOVE the section tabs. In V8.3.8, changing sections retained scroll position and sometimes hid the button offscreen. Now all Fitness screen transitions (including saving to Workout Bank) scroll to the section header, so the Back button is visible at the top. The Workout Bank tabs are still present as shortcuts; no back buttons were removed. Styling and data are unchanged.

Cumulative update from V8.3.8. All Workout Bank selective comment retention and original data preservation behavior stays intact. No change to keys, JSON backups, workouts, comments, or any data. Service-worker cache version updated.

DEPLOY: First export an EVERYTHING JSON backup. Extract this ZIP and upload all files to the existing GitHub Pages repository root, replacing matching files. Reopen Tallysprig online and verify Settings says Current build: V8.3.9. Do not clear storage or uninstall.

--- PREVIOUS RELEASE NOTES ---

TALLYSPRIG V8.3.8 — KEEP SELECTED COMMENTS IN WORKOUT BANK

Cumulative update from V8.3.7. When a workout contains set/interval comments and a user selects Save to Workout Bank, a review dialog now presents each comment with an independent checkbox (plus Select all / Clear all). Selected notes go into the new template; unselected notes are excluded from the template ONLY. Original workouts, workout history, unfinished drafts and all their comments/results are preserved unchanged. Previously an unfinished draft could be removed automatically by saving to Bank; this no longer happens. A user may delete the original workout manually if desired.

When starting or scheduling a workout from the Workout Bank, the comments saved in the template are now copied as reusable notes; actual weights/reps, minutes/miles and completion states always start blank. Directly copying an ordinary non-bank workout still starts with blank comments as before. Existing Bank templates with no comments stay empty. Existing Bank templates whose notes were previously saved by manual editing now preserve them when reused. This is intentional and improves compatibility.

No localStorage key changes, data migrations, re-acknowledgment, or change to backup JSON schema. Existing profiles, sessions, Workout Bank templates, health settings, food logs, workout comments and all three display modes are retained. The service worker cache is refreshed.

DEPLOY: Download an EVERYTHING JSON backup first. Unzip and upload ALL files to the GitHub Pages repository root, replacing matching files. Commit and reopen online; verify Settings shows Current build: V8.3.8. Keep backups private. Do not uninstall the existing PWA or clear its storage.

--- PRIOR RELEASE NOTES ---

TALLYSPRIG V8.3.7 — CONSISTENT BACK NAVIGATION AND CENTERED ARROWS

Cumulative update on V8.3.6. Adds back navigation to Fitness Workout Bank, Workout History, and Exercise Library, plus each secondary main tab. The Workout Editor now returns to its actual starting page (Fitness Overview, Workout Bank, or History); the Exercise Library returns to the editor when opened from a workout. Back buttons show the destination and use a consistently vertically centered vector arrow. Arrow glyphs in other buttons are wrapped for alignment on mobile and desktop.

No changes to localStorage keys, saved records, Fitness data, privacy, backups, activity-energy logging, sounds, or nutrition behavior. All three display modes supported. Back-navigation history exists only while the app is open; after reload the main page has a safe Today/Fitness Overview fallback.

DEPLOY: Export EVERYTHING JSON backup. Unzip and upload all files to the existing GitHub Pages repository root, replacing matching files. Commit, reopen online, confirm Current build: V8.3.7. Do not uninstall or clear browser storage.

--- PRIOR RELEASE NOTES ---

TALLYSPRIG V8.3.6 — DARK DEFAULT ACTIVITY-ENERGY CONTRAST FIX

Cumulative patch on V8.3.5. Fixes unreadable light-colored form labels and headings in the Fitness > Overview > Activity energy journal in Dark Theme + Default Mode. The light gradient journal panel now has dark green labels, while its separate activity-summary toggle uses a light surface with readable dark text.

No behavior, data formats, backup/restore, permissions, or privacy practices have changed. Light Mode, Classic Mode, and Simple Mode are unchanged. All existing features, including activity-energy logging, are preserved. App shell cache updated for online deployments.

DEPLOY: Export EVERYTHING JSON backup, upload extracted ZIP files to the existing GitHub Pages repository root (replace matching files), commit, then reopen online and verify Settings shows Current build: V8.3.6. Do not uninstall or clear browser storage.

--- PRIOR RELEASE NOTES ---

TALLYSPRIG V8.3.5 — OPTIONAL ACTIVITY-ENERGY JOURNAL

Cumulative update on V8.3.4. All previous food, workout, Workout Bank, insights, and backup features retained.

- Fitness > Overview > Activity energy journal: optional manual estimates (date, kcal and source/activity), with edit and delete.
- Appearance and Fitness both include an independent setting to show an activity-energy summary on Today (OFF by default); works in Default, Classic and Simple, under the chart or summary cards.
- The activity display is separated from food logging and does NOT calculate calories remaining or a food allowance. Activity data do not modify macro/chart calculations.
- Workout storage and EVERYTHING JSON backup/restore (Replace and Merge) now include all activity records; backups from V8.3.4 and earlier remain supported.
- New Privacy Policy draft 2.0 requires acknowledgment. No accounts or server sync.

DEPLOY: Back up your current Tallysprig using EVERYTHING JSON, unzip, upload all files to repository root, commit, refresh online, check Current build: V8.3.5. Do not clear browser storage or uninstall the PWA. Test on the actual device.

TALLYSPRIG V8.3.5 — FOOD FAVORITES ALIGNMENT & LOUDER FITNESS SOUNDS

Cumulative update from V8.3.3. All previous Tallysprig features are included.

- On the Food Library screen, favorite stars and + buttons now share a centered action row, using matching round tap targets. They stay aligned for varying food-name and serving lengths, including on Android phones.
- Fitness personal-best and rest-timer chimes have about twice the prior signal amplitude. Existing independent opt-in sound toggles still apply. Final volume depends on the device/media volume and browser permissions; sounds are not guaranteed when the phone is locked or the app is backgrounded.
- No local data storage schema changes. Full JSON backup and restore fixes from V8.3.3 are retained.
- The app shell cache has a new version so deployed updates can be detected.

V8.3.3 BACKUP FIX (STILL INCLUDED)

Cumulative update from V8.3.2. Includes all previous Tallysprig features.

Settings > EVERYTHING backup · JSON:
- Backs up every meal on every date, custom foods and favorites, calorie references, all display preferences, Health Mode profile and macro references, workouts (draft/planned/complete), Workout Bank templates, custom and favorite exercises, fitness sound preferences, logging streaks, and cached barcode product records.
- Validates JSON before triggering download; file name begins tallysprig-EVERYTHING-backup-.
- Restore defaults to REPLACE to put back settings, health profile, all workouts and Bank templates. MERGE preserves existing settings and adds missing records INCLUDING Bank workouts. For a fresh install, MERGE also imports settings from the backup.
- Older V1 backups remain accepted. Missing sections in old backups no longer clear fitness or health on REPLACE.
- CSV is explicitly labeled MEALS ONLY and does not contain workouts, settings, Bank, or health profile.
- Legal acknowledgement and short-lived API rate-limiter counters intentionally remain device-specific and are not exported.
- Updated privacy draft to version 1.9 for inclusion of barcode cache and improved restore description; users must reacknowledge.

DEPLOY: Download a current full JSON backup first; extract this ZIP and upload ALL files to your existing GitHub Pages repository root, replacing matching files. Commit, reopen while online and confirm Current build: V8.3.5. Do not uninstall or clear data. Never upload personal JSON backups into the public repository.
