# The Lost Things Archive — PWA prototype

A mobile-first, offline-capable quest tracker.

## Included
- 27 missions across Historical, Legendary, Mythological and Folklore categories.
- Mission dossiers with origin, objective, clues, evidence status and research links.
- Start mission (+10 XP), complete mission (mission reward XP), levels and ranks.
- Explorer profile, progress journal, field notes, checklist, artifact/discovery inventory and badges.
- Local browser storage; JSON export/import backup.
- PWA manifest and service worker for offline use after first visit.

## Run locally
Open `index.html` in a modern browser. Local storage works in most browsers, but service-worker offline installation requires HTTPS or localhost.

## Install on iPhone
1. Publish the folder to an HTTPS host (GitHub Pages works).
2. Open the site in Safari.
3. Tap Share → Add to Home Screen.
4. Launch from the Home Screen. Visit once while online so the app shell can be cached.

## Data and evidence
Mission completion is self-reported and is not independently verified. XP is a gamification mechanic, not a measure of historical accuracy. The supplied sources are research starting points, not a complete bibliography. Some source links lead to institutional homepages or search pages where a precise public article URL was not confidently available.

## Privacy
No account or server is used. Profile, progress and notes are stored in the browser's localStorage on that device/browser. Clearing browser data can erase progress. Export the JSON backup periodically. Data does not automatically sync across devices.
