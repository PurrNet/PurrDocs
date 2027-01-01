---
description: PurrNet Cheetah turns the gameplay code you write into a multiplayer match, with prediction and rollback done for you.
---

# Cheetah

Write your game as if it were single-player, and play it online. You don't send messages, sync variables or write rollback code.

{% embed url="https://youtu.be/K68FaBjMdlc" when="available" %}

## Start here

Pick your engine at the top of the page. Then:

{% tabs %}
{% tab title="Unity" %}
1. **[Install Cheetah](unity/installation.md)**.
{% endtab %}
{% tab title="Godot" %}
1. **[Install Cheetah](godot/installation.md)**.
{% endtab %}
{% tab title="Godot C#" %}
1. **[Install Cheetah](godot-csharp/installation.md)**.
{% endtab %}
{% tab title="Three.js" %}
1. **[Install Cheetah](three-js/installation.md)**.
{% endtab %}
{% tab title="Unreal" %}
1. **[Install Cheetah](unreal/installation.md)**.
{% endtab %}
{% endtabs %}

2. **[Make your first game](getting-started/your-first-game.md)**: two players in one match, in about ten minutes.
3. **[Read how Cheetah works](how-it-works.md)**: the few ideas every other page uses.
4. **Read The basics** in the menu, starting with [Simulated scripts](simulated-code/simulated-scripts.md). The other pages are there when you need them.

## How it works, in short

Every player's machine runs the same game code with the same inputs, so every machine gets the same result. That shared run of your game is the **match**.

```mermaid
flowchart LR
  A["Each player's keys"] --> B["The match: your game code, the same on every machine"]
  B --> C["Camera, HUD, sound: only on each player's own machine"]
```

* **Your moves show instantly.** Your machine doesn't wait for the server.
* **Wrong guesses fix themselves.** When another player does something unexpected, Cheetah goes back and replays with the right input.
* **Cheating is harder.** Players send only their inputs, so a modified game can't decide [how much health it has](multiplayer/cheating.md).

## Is it right for your game?

**Yes**, when players act on the same world and it has to feel fast: shooters, fighting and sports games, physics games, action co-op, and strategy with many units.

**Look at [PurrNet Lion](cheetah-or-lion.md) first**, in Unity, when your game is a big world where each player needs only a part of it.

## Engines

Unity, Godot (GDScript and C#), Three.js, React Three Fiber, Babylon.js, Phaser, PixiJS and Unreal. You can also [connect your own engine](custom-engine.md).

## Cheetah and Lion

PurrNet makes two networking libraries:

* **Cheetah** is for fast action, in any of the engines above.
* **Lion** is for bigger worlds, in Unity: it sends each player only what they need. Its package is still called `PurrNet`.

[Cheetah or Lion?](cheetah-or-lion.md) helps you choose.
