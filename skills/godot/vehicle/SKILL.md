---
name: godot-vehicle
description: Enter, drive and exit car/bike without character or world disappearing.
---

# Vehicle System (Godot 4.8)

Enter, drive and exit car/bike without character or world disappearing.

## Use when
- Building a mobile 3D game in Godot 4.8 (Mobile renderer).
- You need this system working in a real game, not a demo.

## Core ideas
- Camera follow, seat anchor, steering, speedometer, exit placement.
- Test headless first, then on a real phone.
- Keep graphics strong; adjust resolution/FPS, never visibly drop quality.

## Checklist
- [ ] Works in a headless test (fails=0)
- [ ] Screenshot proof from inside the game
- [ ] Phone playtest: smooth, no stuck, no crash
- [ ] One latest build only, clearly named
