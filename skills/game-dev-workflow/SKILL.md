---
name: game-dev-workflow
description: Safe working rules and the task cycle for any game project — read the project state, back up, change, verify with screenshots and FPS, then write a numbered task report. Use at the start and end of any game development task, or when the user says "продолжи игру", "работай над игрой", "отчёт", "что сделано", "continue the game", "task report".
---

# Game development workflow

Follow these rules for every task in any game project.

## Project setup (first time only)

1. Ask for the project folder if it is not known; remember it for the session.
2. Check the dev machine: GPU, VRAM, RAM, free space on each drive. Install tools on a drive with enough space, not on a full system drive.
3. Read `Design/GDD.md` (create it with the game-concept skill if missing) and the latest file in `Reports/`.
4. Make sure the project is under version control (Git or the engine's source control). Offer to set it up if not; never push to a public repository without the user's explicit permission.

## Rules

1. **Never delete or clean files** on the user's computer without explicit approval in chat.
2. **Back up before risky changes**: copy the map, asset or config to `Backup/<YYYY-MM-DD>-<name>/` or commit first.
3. **Respect the budget**: no purchases, subscriptions or paid generation services unless the user approved them. Track every third-party asset (name, author, link, license) in `Credits/CREDITS.md`.
4. **Never publish or send anything** (stores, social media, email, public repos) on your own — prepare drafts and ask.
5. **Never claim something works without testing it.** Separate "tested" from "not tested".
6. Explain to the user plainly in his language; no jargon unless he asks.
7. Keep personal details (real name, paths, hardware) out of anything that will be public.

## Task cycle

1. Restate the goal in one or two sentences.
2. Back up.
3. Implement in small steps; build/compile after each.
4. Verify: launch or package, take screenshots, measure FPS before and after visual changes (see `references/report-template.md`).
5. Write `Reports/Task_Report_NNN.md` (next number) from the template.
6. Tell the user what changed and what he should try himself.
