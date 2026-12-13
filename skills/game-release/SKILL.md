---
name: game-release
description: Prepares a game for release on Steam or other stores — release build, full playthrough checks, optimization and system requirements, credits and licenses, store page texts and image list, trailer and social media drafts, release checklist. Use when the user says "релиз", "выпустить игру", "Steam", "itch.io", "трейлер", "страница игры", "release", "ship the game", "store page".
---

# Game release

Follow the game-dev-workflow rules. Never upload, submit, publish or post anything — prepare drafts; the user presses the final button.

## 1. Release build
- Build in release/shipping mode; fix errors and important warnings.
- Play the full flow: start → menu → gameplay → win/lose → back to menu → quit. Log crashes, softlocks, missing or unreadable text.
- Settings menu: resolution, window mode, quality presets, key binding, audio volumes.

## 2. Performance and requirements
Measure on real hardware; write minimum and recommended specs from measurements, not guesses.

## 3. Legal
- `Credits/CREDITS.md` complete, with an in-game credits screen.
- Confirm each asset license allows commercial use and distribution; flag anything unclear.
- Age rating / content descriptors if the store asks.

## 4. Store page drafts
In `Release/StorePage/`: short description, long description, features, tags, system requirements, and the list of required capsule images, screenshots and trailer sizes. Look up the store's current requirements (e.g. Steamworks docs) with web search before writing sizes or fees.

## 5. Marketing drafts
Trailer shot list from gameplay captured on the beauty preset; short vertical clips for TikTok/Instagram/YouTube Shorts saved as files for the user to post himself.

## 6. Checklist
Write `Release/Release_Checklist.md`: every item above with status, plus what only the user can do (store account and fee, tax and bank details, pressing publish).
