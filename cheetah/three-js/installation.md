---
description: Start a Cheetah web game with npm create purr, or add Cheetah to a Vite project you already have.
---

# Installation

Cheetah for the web is a set of npm packages and a Vite plugin. The quickest start is a new project with everything set up.

## Install with a coding agent

The current setup steps, as commands and file edits, are at `https://purrnet.dev/api/mcp?engine=three-js`. Read that page before installing.

It needs no account. The address is also an [MCP server](../../services/ai-assistants.md), for searching the docs.

## Install Cheetah in a new project

1. Install [Node.js](https://nodejs.org) 24.
2. Run these in a terminal:

```
npm create purr my-game
cd my-game
npm install
npm run dev
```

3. Open the address that `npm run dev` prints (`http://localhost:5173`). A small example game is running, made with Vite and Three.js. Cheetah is installed.

Keep `npm run dev` running while you work. It builds the game each time you save, and shows a mistake over the page, at its line.

Next, make [your first game](../getting-started/your-first-game.md).

The rest of this page is for later. Read it when you need it.

## Phaser, PixiJS, Babylon.js or React Three Fiber

The starter game above uses Three.js. For another framework, add `--renderer`:

| Drawn with | Package | Starter game |
|---|---|---|
| Three.js | `@purrnet/three` | `npm create purr my-game` |
| [React Three Fiber](react-three-fiber.md) | `@purrnet/r3f` | `npm create purr my-game -- --renderer r3f` |
| [Babylon.js](babylon-js.md) | `@purrnet/babylon` | `npm create purr my-game -- --renderer babylon` |
| [Phaser](phaser.md) (2D) | `@purrnet/phaser` | `npm create purr my-game -- --renderer phaser` |
| [PixiJS](pixijs.md) (2D) | `@purrnet/pixi` | `npm create purr my-game -- --renderer pixi` |

## Add Cheetah to a Vite project you have

You need Node.js 24 here too.

1. Install the packages. These are for Three.js, and the pages above have the ones for other frameworks:

```
npm install @purrnet/cheetah @purrnet/three three
npm install -D @purrnet/vite
```

2. Add the plugin to `vite.config.ts`, beside any plugins you already have:

```ts
import { defineConfig } from "vite";
import purr from "@purrnet/vite";

export default defineConfig({ plugins: [purr()] });
```

The plugin builds the game when the dev server starts, on each save, and before `vite build`. Your game's [settings](../multiplayer/settings.md), such as its tick rate, are options of `purr()` here.

## The purr download

`purr` is the program that builds your game. The plugin downloads it (about 70 MB) the first time a build needs it. A build that starts before the download is done waits for it.

Each version of the packages has its own matching `purr`. Each `purr` is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`). Projects on different versions don't get in each other's way.

## Upgrade

Move the packages to the new version together:

```
npm install @purrnet/cheetah@latest @purrnet/three@latest
npm install -D @purrnet/vite@latest
```

If you use another framework, replace `@purrnet/three` with its package.

## What the build writes

The build writes the game's module and its types into `src/game`: `game.js` and `game.d.ts`. Your page imports the game from there.

Don't edit that folder: the build writes it again as your game changes. It is kept out of git. On a fresh checkout, run `npm run dev` or `vite build` once before `tsc`, so the types are there.

## Use a purr of your own

You can use a `purr` you built yourself, or one from your own cache on a build server. Give its path with `purr({ purr: "<path to bin/purr>" })` in `vite.config.ts`, or in the `PURR_COMMAND` environment variable. It must match the packages' version.

To change where the plugin keeps its downloads, set the `PURR_TOOLCHAINS` environment variable to a folder.

## Next

* [Your first game](../getting-started/your-first-game.md): two scripts, a page that draws them, and a second player.
