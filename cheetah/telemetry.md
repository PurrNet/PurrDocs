---
description: The anonymous usage data Cheetah sends from Unity, and how to turn it off.
---

# Telemetry

In Unity, Cheetah sends us anonymous usage data, so we know which Unity versions to support and what to work on. It's the same kind
that PurrNet Lion sends. In Godot, Unreal and Three.js, it sends nothing.

## What is sent

| When | What |
|---|---|
| You open the project in the editor | Cheetah's version, Unity's version and your operating system |
| You open a room, or are in a match with others | Cheetah's version, how it's connected (such as `Consensus` or `Direct`) and how many players are in it |

Each also says whether it came from the editor or a build, and has two random-looking IDs:

- **Installation**: a random ID made on each machine. PurrNet Lion uses the same one.
- **Project**: a hash of the ID that Unity gave your project. It can't be turned back into a name.

We never send names, room codes, file names, code or anything a player types. Our server doesn't store IP addresses with it.

Builds of your game send the second row too, from your players' machines. Mention it in your game's privacy policy, or turn it off.

## Turn it off

Untick **Project Settings > PurrNet Cheetah > Privacy > Send telemetry**, then build your game again. The setting is saved in the project,
so it's off for everyone who works on it.

If you use PurrNet Lion, **Tools > PurrNet > Misc > Disable Telemetry** turns off both.

## Never sent

- In batch mode (`-batchmode`), which includes dedicated servers
- Where the `CI` environment variable is `true`
- In web builds
- For a match you play alone
