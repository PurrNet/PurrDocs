---
description: Upgrade Cheetah for Godot, stay on one version, or install it by hand or with a coding agent.
---

# Upgrade, and other ways to install

You don't need this page to start. [Installation](installation.md) is the usual way.

## Upgrade

When a new version is out, the **Cheetah** panel says so. Press **Update**, then **Restart**.

To do it by hand:

1. Close Godot.
2. Delete `addons/purr` and `addons/purrnet`.
3. Copy the new version's two folders in their place, and open the project.

Don't copy the new folders over the old ones: old files would stay behind.

**From a version before 0.57.0?** Old scripts call `Simulated.on(tick, _move)` instead of using `#@simulate`. That still works, but shows a warning. **Project > Tools > Cheetah: Update Scripts** updates them all for you.

## Stay on one version

The zip on the Installation page is always the newest. For one release, copy the addon of its tag:

```
git clone --depth 1 --branch v0.58.0 https://github.com/PurrNet/Cheetah-Godot.git
cp -R Cheetah-Godot/addons/purr Cheetah-Godot/addons/purrnet <your project>/addons/
```

## Install by hand

1. Copy the zip's `addons/purr` and `addons/purrnet` folders into your project's `addons` folder.
2. Continue with [Turn it on](installation.md#2-turn-it-on).

Keep only one copy. A folder one level too deep, such as `addons/purr/purr/`, makes Godot load the addon twice.

On a machine that never opens the editor, set the plugin up in `project.godot`. See [Test your game](../testing/README.md).

## With a coding agent

Give your agent `https://purrnet.dev/api/mcp?engine=godot` and ask it to install Cheetah. That page has the same steps as commands and file edits. It needs no account.

The address is also an [MCP server](../../services/ai-assistants.md), so the agent can search these docs.

## Use your own purr

The addon downloads the `purr` that matches its version, and keeps it under your local application data (`PurrNet/Cheetah/purr/`). To use another one:

| What | In the editor | On a build server |
|---|---|---|
| `purr` | **Editor Settings > Cheetah > Purr Path** | `PURR` |
| The folder for downloads | | `PURR_TOOLCHAINS` |

It must match the addon's version.

The built game is in `.godot/purr`. Don't edit anything there.
