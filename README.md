# Treehouse Arcade

Last updated: 2026-11-11 · See CHANGELOG.md for what changed and when.

An offline games app for the kids' iPad. One icon on the home screen opens a hub of games. Once it has been opened online once, it works with no internet.

## What's inside

```
index.html              the hub (game tiles)
games.js                the list of games + version number   <- edit when adding a game
sw.js                   offline saving (service worker)
manifest.webmanifest    app name and icons for "Add to Home Screen"
icons/                  app icon (treehouse)
shared/fonts.css        fonts, stored locally so they work offline
shared/fonts/
games/snack-snakes/     index.html (game), look.js (snake drawing + decorations), icon.png
tools/make-icons.js     redraws the PNG icons:  node tools/make-icons.js  (needs Playwright)
```

## Putting it on the iPad

The app has to be served from an https web address once so the iPad can save it. Free option: GitHub Pages.

1. Make a GitHub repository (e.g. `treehouse-arcade`), upload everything in this folder, then Settings > Pages > Deploy from branch `main` / root.
2. On the iPad, open the Pages address in **Safari** (e.g. `https://yourname.github.io/treehouse-arcade/`).
3. Tap Share > **Add to Home Screen**. Name it, tap Add.
4. Open it once from the new icon while online, so it can save everything. After that it works offline.

Progress (coins, outfits, wins) is saved on that iPad inside the app. Apps added to the Home Screen keep their data; deleting the icon erases it.
