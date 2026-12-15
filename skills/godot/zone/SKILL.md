---
name: godot-zone
description: Battle-royale zone that warns first, then damages, never hides or sticks the player.
---

# Safe Zone (Godot 4.8)

Battle-royale zone that warns first, then damages, never hides or sticks the player.

## Use when
- Building a mobile 3D game in Godot 4.8 (Mobile renderer).
- You need this system working in a real game, not a demo.

## Core ideas
- Boundary margin, warning tick, damage tick, visible watchdog.
- Test headless first, then on a real phone.
- Keep graphics strong; adjust resolution/FPS, never visibly drop quality.

## Checklist
- [ ] Works in a headless test (fails=0)
- [ ] Screenshot proof from inside the game
- [ ] Phone playtest: smooth, no stuck, no crash
- [ ] One latest build only, clearly named
