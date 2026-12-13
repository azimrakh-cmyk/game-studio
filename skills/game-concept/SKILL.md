---
name: game-concept
description: Turns a game idea into a clear concept and game design document (GDD) — genre, core loop, controls, characters, world, monetization, scope and a phased roadmap. Use when the user says "хочу сделать игру", "идея игры", "придумай игру", "дизайн-документ", "game idea", "new game", "GDD", "game design", or starts a new game project.
---

# Game concept and design document

Start every new game here. The other game-studio skills read the GDD this skill produces.

## 1. Interview (short)

Ask only what is missing, at most 4 questions at a time, with choices where possible:
- Genre and reference games ("like Dota", "like Hollow Knight").
- Platform (PC/Steam, mobile, console) and engine (default: Unreal Engine 5 for realistic 3D, Godot or Unity for 2D/small games).
- Camera and controls (third-person, top-down, first-person, 2D side view).
- Visual style (realistic, stylized, pixel art, low-poly).
- Team and budget: solo or team, free-only assets or paid allowed, programming skill of the user.
- Hardware the game will be developed on (GPU, VRAM, RAM, free disk space).

## 2. Write the GDD

Create `Design/GDD.md` in the project from `references/gdd-template.md`. Keep it concrete: numbers, lists, named examples. Mark anything undecided as **OPEN** instead of inventing it.

## 3. Scope check

Be honest about scope. A solo beginner cannot ship a AAA MOBA in months. Propose a **vertical slice** first: one level/map, 1–3 characters, the core loop playable end to end. Split the rest into phases in the roadmap.

## 4. Confirm

Summarize the concept to the user in a few sentences in his language and wait for approval before starting production. Then hand off to game-characters, game-world and game-dev-workflow.
