---
description: The parts of a game world that live inside the match, from input and scenes to physics, animation, AI and streamed worlds.
---

# The world

The pages in this section cover everything your game world is made of, as far as the match is concerned: what the
players press, which scenes are loaded, how bodies move and collide, the animations that decide when a hit lands, how
AI thinks and finds its way, and how a world too big to load at once is streamed to the players near each part.

Everything here works the same way as the rest of your simulated code. It runs inside the match, gives the same answer
on every machine, and is rolled back and replayed along with everything else. You mostly write the engine calls you
already know, and Cheetah makes them part of the match.

If you haven't written a simulated script yet, start with [Simulated scripts](../simulated-code/simulated-scripts.md).

## Players and scenes

- [Input](input/README.md): how simulated code reads each player's keys, buttons, sticks and pointer, and whose input
  a method reads. Its sub-pages cover [keys, buttons and actions](input/keys-and-buttons.md),
  [the camera, the pointer and touch](input/camera-and-pointer.md), [your own input type](input/your-own-input.md),
  and [taps, holds and late input](input/presses-and-holds.md).
- [Which scenes a match plays](scenes.md): the scenes a match starts with, menus before and over the match, starting a
  round over, and putting one object under another.
- [Restarting, the next level, and scenes side by side](scene-loads.md): loading a scene from simulated code, on every
  machine at the same tick, with each player joining it, and keeping objects across loads.

## Bodies and motion

- [Physics](physics/README.md): bodies, colliders, joints, queries and characters in 3D, the same on every machine.
- [2D physics](physics-2d/README.md): the same for 2D games.
- [Animation the match depends on](animation.md): an animation state machine inside the match, for hits on a certain
  frame, bones that carry hitboxes and clip events every machine agrees on.

## AI and the shape of the world

- [Behavior trees](behavior-trees.md): AI that decides the same way on every machine, with steps written as your own
  methods.
- [Navigation](navigation.md): paths over walkable ground, rays along it, and the nearest walkable point.
- [Procedural geometry](geometry.md): meshes built in code, and colliders made from them.
- [Endless worlds](endless-worlds.md): a world cut into chunks that load around each player and are sent only to the
  players near them. It also compares chunks with scenes, rooms and visibility groups, to help you pick the right tool.
