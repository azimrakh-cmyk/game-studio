---
name: game-characters
description: Creates game characters, heroes, enemies and creatures end to end — character sheet, model from free or paid sources (Fab, MetaHuman, Mixamo, Sketchfab CC BY, Blender), rigging and retargeting, animations without foot sliding, abilities, VFX, sound and balance. Use when the user says "персонаж", "герой", "враг", "монстр", "анимация", "способности", "character", "hero", "enemy", "creature", "abilities".
---

# Game characters

Follow the game-dev-workflow rules. Read the GDD for style and roles.

## 1. Character sheet first
Write `Design/Characters/<Name>.md` from `references/character-sheet.md` and get the user's yes before building.

## 2. Get a model
Never fake quality with primitive shapes or script-generated clothing when a real asset exists. Search and show the user 2–3 options with screenshots:
- **Realistic (UE5):** Fab free assets, Quixel, MetaHuman Creator, CC BY scans on Sketchfab.
- **Stylized / any engine:** Fab, Sketchfab, OpenGameArt, Kenney (CC0), Blender modelling.
- **Animations:** engine sample projects (e.g. UE Game Animation Sample, Paragon packs), Mixamo.
Check license (commercial use, credit needed), polycount and texture size against the target hardware. Record credits.

## 3. Import and rig
- Correct scale, pivot at feet, forward axis.
- Retarget to the project's shared skeleton (UE: IK Retargeter; Unity: Humanoid Avatar; Godot: retarget via BoneMap).
- Collision capsule matches the body.

## 4. Animation
- Feet must stay planted: match locomotion play rate to movement speed or use root motion. Check in slow motion.
- Typical set: idle, walk, run, jump, attack or aim/fire, abilities, hit react, stun, death, victory/select pose.

## 5. Gameplay
- Abilities in the project's ability framework (UE: Gameplay Ability System or the project's own pattern — inspect existing code first).
- VFX readable from the game camera; clear hit feedback (who hit whom, damage numbers).
- Own sounds and voice per character (licensed, credited).
- Balance numbers in a data table, not hard-coded.

## 6. Variants and skins
Skins/evolutions that should feel new must change silhouette, animation or VFX — not just color. Paid cosmetics should not affect balance unless the GDD says otherwise.

## 7. Verify
Play as / against the character, screenshots of idle, run, each ability, close-up; FPS with many characters on screen. Write the task report.
