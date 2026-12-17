# Diet tracker (standalone web app)

A copy of the Diet tracker that runs as its own website, so it can use the phone camera for a live barcode scanner.

- **Today**: scan a barcode live, take a photo of one, type the number, or search by name. Nutrition comes from Open Food Facts (free, no account). Set the grams you had and it works out calories, protein, carbs, fat, fibre and processing level (from the NOVA group). Manual entry and quick-add chips still work.
- **Fasting**: timer with goal (16:8 default), streaks and history.
- **Weight**: stone and pounds, chart, goal.
- **Trends** and the **diet quality score /100** work as before.
- **Data** stays on the device (browser storage). Use Targets > Download backup now and then; Restore a backup brings it back.
- Works offline after the first visit, apart from food lookups. Installable to the home screen.

## Files
index.html (the app), sw.js (offline cache), manifest.webmanifest and icons (home-screen install), zxing.min.js (barcode reader for browsers without a built-in one, e.g. iPhone; Apache-2.0, see zxing-LICENSE.txt).

## Hosting
Any static https host works (the camera needs https). Two free options:
1. **GitHub Pages**: put these files at the root of a public repo, then Settings > Pages > Deploy from branch `main` / root. URL: `https://<user>.github.io/<repo>/`.
2. **Netlify Drop**: drag this folder onto app.netlify.com/drop.

When you change a file, bump `VERSION` in sw.js so phones pick up the new version.

## Install on a phone
- iPhone (Safari): open the URL, Share > Add to Home Screen. Note: the home-screen app keeps its own storage, separate from Safari, so log from the home-screen icon.
- Android (Chrome): open the URL, menu > Install app (or Add to Home screen).
