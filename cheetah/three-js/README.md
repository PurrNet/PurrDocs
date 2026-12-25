---
description: What Cheetah needs in a TypeScript web game with Three.js, and what is special about it on the web.
---

# About Cheetah for Three.js

On the web, you write the match in TypeScript, and Three.js draws it. A class is part of the match when it extends `Simulated`. A Vite plugin builds your simulated code into the game each time you save.

New here? [Install Cheetah](installation.md), then make [your first game](../getting-started/your-first-game.md).

## What you need

* [Node.js](https://nodejs.org) 24.
* A Vite project, or a new one made with `npm create purr`.

## The packages

| Package | What it does |
|---|---|
| `@purrnet/cheetah` | Runs the match |
| `@purrnet/three` | Draws it with Three.js |
| `@purrnet/vite` | The Vite plugin that builds the game |

## Your code

* **There is no scene editor.** Your code spawns the objects of the match, and the page draws a model for each.
* **Decorators mark what a method does.**
  * `@simulate` runs every tick, a fixed step of the match's time.
  * `@on(...)` runs on an event.
  * `@command` is a request from a button or menu.
  * `@view` and `@local` are for this machine only.
* **Input is a class.** A class that extends `Input` says what a player presses. Its `sample(devices)` runs once a tick on the player's own machine, and the match reads the result ([Player input](../world/input/README.md)).
* **Code for the whole match** goes in `static` methods and fields of a simulated class, because there is no scene object to put it on.
* **Settings** are options of `purr()` in `vite.config.ts` ([Match settings](../multiplayer/settings.md)).

## Connecting players

Cheetah needs no other networking library. Players connect through rooms on PurrNet's relay ([Host, join and leave](../multiplayer/where-a-match-is-played.md)).
