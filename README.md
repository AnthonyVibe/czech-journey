# Czech Journey — installation

A static, dependency-free progressive web app. No account, API key, or backend required.

## Install on iPhone (GitHub Pages)
1. Extract this ZIP. Sign in to https://github.com and create a public repository named `czech-journey`.
2. Upload the files inside this folder to the repository root (index.html must be at the root). Commit the files.
3. In repository Settings > Pages, select Deploy from a branch, main, / (root), then Save.
4. Open the published HTTPS URL shown in Pages on your iPhone using Safari.
5. Tap Share > Add to Home Screen. Enable Open as Web App if offered, then Add.
6. Open the icon while online once to allow offline caching. Test airplane mode afterwards.

## Local testing on a PC
Open index.html directly for a basic preview, or run `python -m http.server 8000` in this directory and open http://localhost:8000. Service workers require HTTPS or localhost, so a plain HTTP LAN address is not sufficient for full PWA functionality.

## Usage
- Today: change dates, mark activities complete, log actual minutes or use the timer, save notes and vocabulary counts.
- Planner: choose each weekday, edit durations and save with an effective date. Existing logged days preserve their original targets. Template history is retained.
- Roadmap: check 26 weeks of objectives.
- Stats: time by skill, heatmap, weekly totals, error journal.
- Exam: record five skill scores, track admission tasks, set an exam date in Settings.
- Settings: set your start/target dates and assessed CEFR level, export/import JSON backups.

Data is stored in localStorage on the device and browser origin, not the cloud. Back up regularly and before clearing website data or changing the hosting URL. iOS may evict site data; offline caching is not a backup. A running timer measures wall-clock time, including when the app is closed, until paused or saved. Checkboxes and actual minutes are deliberately independent. Vocabulary recall counts are events, not unique mastered words. Admission dates are provisional and must be independently verified. The app does not supply lessons or automatically assess language level.

Default plan: 180 minutes per day, 21 hours per week, 546 hours over 26 weeks. Start December 2, 2026; target June 1, 2027. Both dates editable.
