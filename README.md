# 💶 Tip Ledger

A tip counter for my phone. I work reception at a resort, and tips come in as notes and coins all shift. Writing them down was a chore, so now I just tap the note.

**Open it: https://diogosalvador09.github.io/gorjetas/**

## What it does

- **Tap a real euro note or coin** to log a tip. 5 to 500 € notes plus 1 € and 2 € coins, drawn from clean scans of the real thing. Undo is one tap away.
- **Knows my shifts.** A live clock counts down the current shift, and the totals split per shift.
- **Analytics** for the month: best day, average per shift, month pace, this month vs last, which notes the money came from, which weekdays and hours pay best.
- **Saves itself.** Every month archives on its own at the turn of the month, and the history keeps every past month.
- **Works offline** and installs to the home screen like an app.

## How it's built

One `index.html`, no framework, no build step. Note images are embedded, data lives in the phone's `localStorage`, and a service worker (`sw.js`) caches everything for offline use. Hosted on GitHub Pages.

Data never leaves the device. There is no server and no account.

## Run it

Open `index.html` in a browser, or serve the folder with any static server. To ship an update, bump the cache version in `sw.js` so phones pick up the new file.
