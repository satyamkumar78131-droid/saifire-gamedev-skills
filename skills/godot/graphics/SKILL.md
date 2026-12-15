---
name: godot-graphics
description: "Ultra-looking Godot Mobile graphics without dropping quality: PBR, sky, shadows, ACES."
---

# Mobile Graphics (Godot 4.8)

Ultra-looking Godot Mobile graphics without dropping quality: PBR, sky, shadows, ACES.

## Use when
- Building a mobile 3D game in Godot 4.8 (Mobile renderer).
- You need this system working in a real game, not a demo.

## Core ideas
- Mobile renderer, PBR clearcoat, MSAA, shadow distance, adaptive resolution.
- Test headless first, then on a real phone.
- Keep graphics strong; adjust resolution/FPS, never visibly drop quality.

## Checklist
- [ ] Works in a headless test (fails=0)
- [ ] Screenshot proof from inside the game
- [ ] Phone playtest: smooth, no stuck, no crash
- [ ] One latest build only, clearly named
