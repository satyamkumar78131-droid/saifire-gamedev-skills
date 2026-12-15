---
name: godot-movement
description: Walk, run, sprint, jump, crouch, prone, crawl and gun-carry movement with human physics.
---

# Character Movement (Godot 4.8)

Walk, run, sprint, jump, crouch, prone, crawl and gun-carry movement with human physics.

## Use when
- Building a mobile 3D game in Godot 4.8 (Mobile renderer).
- You need this system working in a real game, not a demo.

## Core ideas
- CharacterBody3D, gravity, coyote time, jump buffer, momentum, foot IK, animation blend.
- Test headless first, then on a real phone.
- Keep graphics strong; adjust resolution/FPS, never visibly drop quality.

## Checklist
- [ ] Works in a headless test (fails=0)
- [ ] Screenshot proof from inside the game
- [ ] Phone playtest: smooth, no stuck, no crash
- [ ] One latest build only, clearly named
