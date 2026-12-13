---
name: game-world
description: Builds game worlds, maps and levels — layout and blockout, terrain, foliage and nature, buildings and props, lighting, fog and atmosphere, water — in phases with before/after screenshots and FPS checks that keep gameplay intact. Use when the user says "карта", "уровень", "мир", "лес", "природа", "освещение", "графика красивее", "map", "level", "environment", "lighting", "world".
---

# Game world and levels

Follow the game-dev-workflow rules. Read the GDD for setting and mood.

## 1. Gameplay first
Blockout the playable space with simple shapes (paths, lanes, cover, sight lines, spawn points), test it, then dress it. Once art starts, do not change playable distances or paths without the user's approval.

## 2. Mood board
For each region write 3–5 lines: mood, colors, light, weather, signature props. Collect 2–3 reference images and confirm with the user.

## 3. Build in phases
For each phase: back up → measure FPS at fixed test positions → change one area → measure again → before/after screenshots from the same camera → show the user. Roll out a look to the whole map only after approval.

## 4. Tools (pick what fits the engine)
- **UE5:** Landscape, PCG for scattering, Megascans/Fab, Nanite, Lumen, Water plugin, exponential height fog + volumetric fog + local fog volumes, Niagara for ambience.
- **Unity:** Terrain, URP/HDRP volumes, Asset Store / free packs.
- **Godot:** Terrain3D or heightmaps, MultiMesh foliage, WorldEnvironment fog.
- Mood tricks: a gloomy area needs fog, cold desaturated light and darker values with local light sources — not just lower exposure.

## 5. Performance
Keep two quality presets: **beauty** (trailers, screenshots) and **playable** on the target hardware. Use LODs/HLOD, culling distances, foliage density scaling, texture streaming limits. Record FPS per preset in the task report using `references/perf-checklist.md`.
