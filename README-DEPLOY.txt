ANNUAL EXAMINATION COMPANION — RELEASE 2026.11.16.3

FILES TO UPLOAD
- index.html
- version.json

GITHUB PAGES UPDATE
1. Sign in to GitHub and open stignatiussschool-ship-it/sundayschoolexamprep.
2. Go to Code, then Add file > Upload files (or edit/replace the existing files).
3. Upload index.html and version.json to the repository root (same folder as existing index.html).
4. Commit changes to the branch that GitHub Pages deploys (normally main).
5. Open Actions and wait for the Pages deployment to finish.
6. Open https://stignatiussschool-ship-it.github.io/sundayschoolexamprep/ and refresh.
7. Verify that Version 2026.11.16.3 appears, and test START, registration, and existing student progress.

UPDATES AND PROGRESS
- Students on an older version that already supports version checking can receive the Update Now prompt.
- Original versions without version checking must refresh/reopen the site to receive this functionality.
- Check for Updates on the welcome screen allows a manual check.
- Progress is stored locally in each browser; do not clear browser/site data or change the storage schema/key.
- Before rollout, test with a device that already has saved student progress.

SHARING
- Use Share Link on the welcome screen to open the phone's share sheet or copy the URL.
- The existing URL is the shortest link under your current GitHub Pages domain; a truly shorter URL requires a short-link service or custom domain. This release does not create a third-party shortened URL.

FOR FUTURE RELEASES
- Change APP_VERSION in index.html and version in version.json to the SAME new value.
- Publish both files together.
- Test on a phone and an existing-student browser before notifying everyone.
