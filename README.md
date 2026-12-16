# Viet Study

Vietnamese flashcards and practice for the Join In 1 and Join In 2 lessons. It runs in the browser, installs to a phone or laptop, and works offline.

Your progress is stored on your own device. Sync between devices is optional and goes through a private GitHub repository that you own (`viet-study-data`); nothing is kept on any other server. Turn it on at the bottom of Home.

This repository holds the built web app that GitHub Pages serves.

- `index.html` is the whole app.
- `deck.json` holds the cards (Vietnamese, English, note, topic, part of speech).
- `sw.js` and `manifest.webmanifest` make it installable and available offline. `sw.js` carries a version string that changes whenever `index.html` or `deck.json` changes, so installed copies pick up updates.
