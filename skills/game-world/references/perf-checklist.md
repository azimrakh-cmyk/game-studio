# Performance checklist

## Fixed test positions
Define 4–6 camera positions once (base, densest forest, water, worst-case fight) and reuse them every time.

| ID | Place | Coordinates / bookmark |
|----|-------|------------------------|

## Measuring
- **UE5:** `stat fps`, `stat unit`, `stat gpu`, `stat streaming`, `profilegpu`; Unreal Insights for deep dives.
- **Unity:** Stats window, Profiler, Frame Debugger.
- **Godot:** Debugger → Monitors, Visual Profiler.

## Record
FPS and frame time per position, before and after, for both quality presets, plus VRAM use.
