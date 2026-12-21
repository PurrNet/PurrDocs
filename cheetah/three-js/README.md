---
description: What you need to use PurrNet Cheetah in a TypeScript web game with Three.js, what is specific to the web, and where to start.
---

# Cheetah for Three.js

On the web, your game's TypeScript runs as the match, and Three.js draws it. A class is part of the match when it extends `Simulated`. A Vite plugin builds your simulated code into the game each time you save.

## What you need

* [Node.js](https://nodejs.org) 24.
* A Vite project, or a new one made with `npm create purr`.

## What's specific to the web

* **Three packages and a plugin.** `@purrnet/cheetah` is the simulation, `@purrnet/three` draws it with Three.js, and the `@purrnet/vite` plugin builds the game ([Installation](installation.md)).
* **No scene editor.** Your code spawns the match's entities, and the page draws a model for each.
* **Decorators mark the match's code**: `@simulate` for every tick, `@on(...)` for an event, `@command` for a button's request, `@view` and `@local` for this machine.
* **Input is a class.** A class that extends `Input` says what a player presses. Its `sample(devices)` runs on the player's own machine once a tick, and the match reads the result ([Input](../world/input/README.md)).
* **Code for the whole match** goes in `static` methods and fields of a simulated class, since there is no scene object to put it on.
* **It connects players itself.** Cheetah needs no other networking library, with rooms on PurrNet's relay ([Where a match is played](../multiplayer/where-a-match-is-played.md)).
* **Settings** are options of `purr()` in `vite.config.ts` ([A game's settings](../multiplayer/settings.md)).

## In this chapter

* [Installation](installation.md): a new project, or Cheetah in a Vite project you have.

## Start

1. [Install Cheetah](installation.md).
2. Make [your first game](../getting-started/your-first-game.md).
