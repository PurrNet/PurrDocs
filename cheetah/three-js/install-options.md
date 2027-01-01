---
description: Add Cheetah to a Vite project you already have, upgrade its packages, or install it with a coding agent.
---

# Upgrade, and other ways to install

You don't need this page to start a new game. [Installation](installation.md) is the usual way.

## Upgrade

Update all the packages together:

```
npm install @purrnet/cheetah@latest @purrnet/three@latest
npm install -D @purrnet/vite@latest
```

If you use another framework, replace `@purrnet/three` with its package.

## Add Cheetah to a Vite project you have

You need Node.js 24.22.1 or newer here too.

1. Install the packages. These are for Three.js:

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

3. Run `npm run dev`. The plugin builds the game as it starts, each time you save, and before `vite build`.

For [React Three Fiber](react-three-fiber.md), [Babylon.js](babylon-js.md), [Phaser](phaser.md) or [PixiJS](pixijs.md), its own page has the lines to use.

Your game's [settings](../multiplayer/settings.md), such as its tick rate, are options of `purr()`.

## With a coding agent

Give your agent `https://purrnet.dev/api/mcp?engine=three-js` and ask it to install Cheetah. That page has the steps as commands and file edits. It needs no account.

The address is also an [MCP server](../../services/ai-assistants.md), so the agent can search these docs.

## The folder the build writes

The build writes your match into `src/game`, as `game.js` and `game.d.ts`. Your page imports the game from there.

Don't edit that folder: the build writes it again. It is kept out of git. On a fresh checkout, run `npm run dev` or `vite build` once before `tsc`, so the types are there.

## Use your own purr

The plugin downloads the `purr` that matches its version, and keeps it under your local application data (`PurrNet/Cheetah/purr/`). To use another one:

| What | In `vite.config.ts` | On a build server |
|---|---|---|
| `purr` | `purr({ purr: "<path to bin/purr>" })` | `PURR_COMMAND` |
| The folder for downloads | | `PURR_TOOLCHAINS` |

It must match the packages' version.
