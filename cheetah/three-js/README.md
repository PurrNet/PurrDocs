---
title: "Rollback netcode for Three.js: PurrNet Cheetah"
description: Free rollback netcode for Three.js games in TypeScript. What Cheetah needs, and what is special about it on the web.
---

# About Cheetah for Three.js

PurrNet Cheetah is a free, MIT-licensed set of npm packages that adds rollback netcode to a Three.js game. Every browser runs the same deterministic match. Your own input is predicted, and a wrong prediction is rolled back and replayed for you.

You write the match in TypeScript, and Three.js draws it. A class is part of the match when it extends `Simulated`. A Vite plugin builds your simulated code into the game each time you save.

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

## Other web frameworks

The match is the same code whatever draws it. Each of these has its own package and starter game:

| Drawn with | Package | Starter game |
|---|---|---|
| Three.js | `@purrnet/three` | `npm create purr my-game` |
| [React Three Fiber](react-three-fiber.md) | `@purrnet/r3f` | `npm create purr my-game -- --renderer r3f` |
| [Babylon.js](babylon-js.md) | `@purrnet/babylon` | `npm create purr my-game -- --renderer babylon` |
| [Phaser](phaser.md) (2D) | `@purrnet/phaser` | `npm create purr my-game -- --renderer phaser` |
| [PixiJS](pixijs.md) (2D) | `@purrnet/pixi` | `npm create purr my-game -- --renderer pixi` |

For another renderer, [use your own engine](../custom-engine.md#connect-a-browser-engine).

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

Cheetah needs no other networking library. Players connect with a room code through PurrNet's free relay ([Host, join and leave](../multiplayer/where-a-match-is-played.md)).

## Is it the right pick?

Cheetah suits games where players act on the same world and it has to feel responsive: fighting games, shooters, sports and physics games. Before you start, know that:

* only the code and objects that are part of the match are rolled back
* the match uses Cheetah's own physics, because Three.js has none ([Physics](../world/physics/README.md))

[Is it right for your game?](../README.md#is-it-right-for-your-game) says more.
