---
name: godot-prompt-model
description: "One prompt makes a GLB model: car, house, tree, chair and more, with LODs."
---

# Prompt to Model (Godot 4.8)

One prompt makes a GLB model: car, house, tree, chair and more, with LODs.

## Use when
- Building a mobile 3D game in Godot 4.8 (Mobile renderer).
- You need this system working in a real game, not a demo.

## Core ideas
- Blender procedural build, PBR materials, LOD0/1/2, colliders.json.
- Test headless first, then on a real phone.
- Keep graphics strong; adjust resolution/FPS, never visibly drop quality.

## Checklist
- [ ] Works in a headless test (fails=0)
- [ ] Screenshot proof from inside the game
- [ ] Phone playtest: smooth, no stuck, no crash
- [ ] One latest build only, clearly named
