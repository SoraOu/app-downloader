# App Downloads

Free download page for Android APKs, hosted on GitHub Pages.

## One-time setup
1. Create a public repo and upload `index.html`, `apps.json`, and this README.
2. **Settings > Pages** > Source: *Deploy from a branch* > `main` / root > Save.
3. Your site: `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## Add a new app
1. **Releases > Create a new release.** Tag = the app's slug (e.g. `waterworks`). Upload the APK, named `<slug>.apk`. Publish.
2. Add an entry to `apps.json`:
```json
{
  "slug": "waterworks",
  "name": "Mogpog Waterworks",
  "description_en": "Meter reading app for waterworks staff.",
  "description_tl": "App para sa pagbasa ng metro ng waterworks.",
  "version": "1.0.0",
  "updated": "2026-12-01",
  "apk": "https://github.com/YOUR-USERNAME/YOUR-REPO/releases/download/waterworks/waterworks.apk"
}
```
3. Commit. The app appears on the home page automatically.

## Update an app
Edit the existing release, delete the old APK, upload the new one **with the same file name**. The link never changes. Optionally bump `version` and `updated` in `apps.json`.

## QR codes
- One QR per app: `https://YOUR-USERNAME.github.io/YOUR-REPO/#waterworks`
- One QR for all apps: `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## Notes
- Must be opened through the GitHub Pages URL (not by double-clicking the file), because the page loads `apps.json`.
- Keep the first deploy simple: test the full install on a real phone before printing QR codes.
"# app-downloader" 
