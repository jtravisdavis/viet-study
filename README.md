# Học Gì

Flashcards and practice for Vietnamese (the Join In 1 and Join In 2 lessons), Bahasa Indonesia, Thai and Filipino. It runs in the browser, installs to a phone or laptop, and works offline. The button next to the title switches language.

Your progress is stored on your own device. Sync between devices is optional and goes through a private GitHub repository that you own (`viet-study-data`); nothing is kept on any other server. Turn it on at the bottom of Home.

This repository holds the built web app that GitHub Pages serves.

- `index.html` is the whole app.
- `deck.json` holds the Vietnamese cards (Vietnamese, English, note, topic, part of speech). `deck-id.json`, `deck-th.json` and `deck-fil.json` hold the Bahasa Indonesia, Thai and Filipino cards.
- `sw.js` and `manifest.webmanifest` make it installable and available offline. `sw.js` carries a version string that changes whenever `index.html` or a deck changes, so installed copies pick up updates.
