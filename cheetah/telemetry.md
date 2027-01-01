---
description: The anonymous usage data Cheetah sends from Unity, and how to turn it off.
---

# Telemetry

In Unity, Cheetah sends us anonymous usage data. It tells us which Unity versions to support and what to work on. In Godot, Unreal and Three.js, it sends nothing.

## What is sent

| When | What |
|---|---|
| You open the project in the editor | Cheetah's version, Unity's version and your operating system |
| You open a room, or play with others | Cheetah's version, how the match is connected (such as `Consensus` or `Direct`) and the number of players |

Both also say whether you were in the editor or a build, and include two IDs:

* **Installation:** a random ID for each computer. PurrNet Lion uses the same one.
* **Project:** a hash of the ID Unity gave your project. Nobody can turn it back into a name.

We never send names, room codes, file names, code or anything a player types. Our server doesn't store IP addresses with the data.

{% hint style="info" %}
**Builds of your game send the second row too,** from your players' computers. Mention it in your privacy policy, or turn it off.
{% endhint %}

## Turn it off

1. Untick **Project Settings > PurrNet Cheetah > Privacy > Send telemetry**.
2. Build your game again.

The setting is saved in the project, so it is off for everyone who works on it.

If you also use PurrNet Lion, **Tools > PurrNet > Misc > Disable Telemetry** turns off both.

## When nothing is sent

* In a match you play alone
* In web builds
* In batch mode (`-batchmode`), which includes dedicated servers
* On a build machine where the `CI` environment variable is `true`
