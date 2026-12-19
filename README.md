# Pocket Life

A retro handheld-style life counter for Magic: The Gathering, built as a single-page web app.

- Two-player mode with facing consoles: life, commander damage, monarch, initiative (with the Undercity dungeon), storm count, and Tarmogoyf/Nethergoyf trackers
- Solo mode: life, poison, commander damage from three opponents, mana pool, tokens and dice
- Match tools: best-of-three tracker, game log, dice and roll-off, a 50-minute round timer with five extra turns, and the 7 Point Highlander points list
- Works offline and can be installed to a phone's home screen

## Running it

Open `index.html` in a browser, or serve the folder with any static web server. On a phone, open the hosted page and choose "Add to Home Screen" (Safari) or "Install app" (Chrome).

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript)
- `manifest.webmanifest`: install settings and icons
- `sw.js`: service worker for offline use
- `icon-*.png`, `apple-touch-icon.png`: home-screen icons

The 7PH points list is built in, from the list on 7ph.com.au dated 3 October 2026.
