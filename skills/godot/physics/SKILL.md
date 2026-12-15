---
name: godot-physics
description: "No object pass-through: walls, sofa, table, bed, vehicles and props stay solid."
---

# Solid Physics (Godot 4.8)

No object pass-through: walls, sofa, table, bed, vehicles and props stay solid.

## Use when
- Building a mobile 3D game in Godot 4.8 (Mobile renderer).
- You need this system working in a real game, not a demo.

## Core ideas
- Collision layers/masks, StaticBody3D boxes, raycast tests, safe margin.
- Test headless first, then on a real phone.
- Keep graphics strong; adjust resolution/FPS, never visibly drop quality.

## Checklist
- [ ] Works in a headless test (fails=0)
- [ ] Screenshot proof from inside the game
- [ ] Phone playtest: smooth, no stuck, no crash
- [ ] One latest build only, clearly named
