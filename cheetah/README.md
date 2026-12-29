---
description: PurrNet Cheetah turns the gameplay code you write into a multiplayer match, with prediction and rollback done for you.
---

# Cheetah

With PurrNet Cheetah, you write your game as if it were single-player, and it plays online. You don't send messages, sync variables or write rollback code.

{% embed url="https://youtu.be/K68FaBjMdlc" when="available" %}

## How it works, in short

Every player's machine runs the same gameplay code with the same inputs, so every machine gets the same result. That shared run of your game is called the **match**.

* **Your own moves show at once.** Your machine doesn't wait for the server.
* **Wrong guesses fix themselves.** When another player does something your machine didn't expect, Cheetah goes back and replays with the right input.
* **Cheating is harder.** Players send only their inputs, so a modified game can't decide where it is or how much health it has. See [what a cheater can and can't do](multiplayer/cheating.md).

You choose which classes are part of the match. Those are called **simulated**. Everything else (the camera, the HUD, sounds, menus) stays ordinary code that runs only on the player's own machine.

```mermaid
flowchart LR
  A["Each player's input"] --> B["The match: your simulated code, the same on every machine"]
  B --> C["Camera, HUD, sound: ordinary code, on each player's own machine"]
  C -- "commands (a button press, a menu choice)" --> B
```

## Start here

Pick your engine at the top of the page first. Every page then shows only that engine's code.

{% tabs %}
{% tab title="Unity" %}
1. [Install Cheetah](unity/installation.md).
{% endtab %}
{% tab title="Godot" %}
1. [Install Cheetah](godot/installation.md).
{% endtab %}
{% tab title="Godot C#" %}
1. [Install Cheetah](godot-csharp/installation.md).
{% endtab %}
{% tab title="Three.js" %}
1. [Install Cheetah](three-js/installation.md). It also works with [React Three Fiber](three-js/react-three-fiber.md), [Babylon.js](three-js/babylon-js.md), [Phaser](three-js/phaser.md) and [PixiJS](three-js/pixijs.md).
{% endtab %}
{% tab title="Unreal" %}
1. [Install Cheetah](unreal/installation.md).
{% endtab %}
{% endtabs %}

2. [Make your first game](getting-started/your-first-game.md). You get two players moving in one match, in about ten minutes.
3. Read [How Cheetah works](how-it-works.md). It explains the few ideas the other pages use.
4. Read the pages under **The basics** in the menu, in order. They cover what most games need.

After that, use the rest of the menu as you need it.

{% tabs %}
{% tab title="Unity" %}
**Already have a game?** [Convert the scripts you have](unity/making-scripts-simulated.md). The tool shows every change before it writes anything.

**Rather read a finished game?** Open the **Arena** sample: in **Window > Package Manager**, select **PurrNet Cheetah**, open **Samples** and import **Arena**. It is a small shooter for up to four players, with walls, a host and join menu, and every script commented. Open `Arena.unity` and press Play. Its HUD uses Unity UI, so in a minimal Unity 6 project install **Unity UI** (`com.unity.ugui` 2.0.0) by package name first.
{% endtab %}
{% endtabs %}

## Is it right for your game?

Cheetah suits games where players act on the same world and it has to feel responsive: shooters, fighting and sports games, physics games, action co-op, and strategy games with many units.

If your game is mostly menus and turns, or players rarely affect each other, [PurrNet Lion](#cheetah-and-lion) may be simpler. It is for Unity only.

## Engines

| Engine | You write | Status |
|---|---|---|
| [Unity](unity/README.md) | C# | Supported |
| [Godot](godot/README.md) | GDScript | Supported |
| [Godot C#](godot-csharp/README.md) | C# with Godot's .NET build | Supported |
| [Three.js](three-js/README.md) | TypeScript, built with Vite | Supported |
| [React Three Fiber](three-js/react-three-fiber.md) | TypeScript and React | Supported |
| [Babylon.js](three-js/babylon-js.md) | TypeScript, built with Vite | Supported |
| [Phaser](three-js/phaser.md) | TypeScript, built with Vite | Supported, for 2D games |
| [PixiJS](three-js/pixijs.md) | TypeScript, built with Vite | Supported, for 2D games |
| [Unreal](unreal/README.md) | C++ and Blueprints | Early: most of Cheetah works, and [this page](unreal/README.md#what-it-doesnt-do-yet) lists what doesn't yet |

For anything else, [connect your own engine](custom-engine.md).

## Cheetah and Lion

PurrNet has two networking libraries:

| | PurrNet Cheetah | PurrNet Lion |
|---|---|---|
| **What it does** | Runs your gameplay as one match, the same on every machine | Syncs the objects and values you choose |
| **What you write** | Ordinary gameplay code in simulated classes | `NetworkIdentity` classes with RPCs and SyncVars |
| **Prediction and rollback** | Done for you, for the whole match | Not included. [PurrDiction](../client-side-prediction/README.md) adds it to the objects you write it for |
| **Host migration** | [Built in](multiplayer/where-a-match-is-played/when-the-host-leaves.md), off until you turn it on | A separate package, [Host Migration for PurrNet Lion](../systems-and-modules/host-migration/README.md) |
| **Add-ons** | None of its own. In Unity, you can use Lion's [beside the match](#standalone-or-with-lion) | PurrDiction, [PurrVoice](../tools/purrvoice-voice-chat/README.md), [PurrLobby](../tools/purrlobby/README.md) and Host Migration |
| **Engines** | Unity, Godot, Unreal, Three.js, React Three Fiber, Babylon.js, Phaser and PixiJS | Unity |
| **Good for** | Players acting on the same world: action, physics, many units | Social, turn-based or slower games, and chat, lobbies and inventories |

Lion was known simply as PurrNet for a long time, so its package, menus and code still say `PurrNet`. In these docs, **Lion** means that library, and **PurrNet** means the whole family, including the relay both use. An add-on made for Lion says so on its page.

### Standalone or with Lion

Cheetah doesn't need Lion. What differs between the two setups is only who connects the players. Your simulated code
is the same in both.

* **Standalone**: Cheetah on its own. It connects the players itself, with room codes on PurrNet's relay, on your own
  network or through a dedicated server. In Godot, Three.js and Unreal, Cheetah always works this way.
* **With Lion** (Unity only): Lion's `NetworkManager` connects the players, and Cheetah's match runs over that
  connection. Your Lion transport, lobby, voice chat, RPCs and SyncVars keep working beside the match.

Start standalone for a new game. Choose Lion if your project already uses it, or if you want its RPCs and SyncVars
beside the match. You can add it later.

{% tabs %}
{% tab title="Unity" %}
[Installation for Unity](unity/installation.md) sets up either one. For how players then join, see
[Standalone with Session](multiplayer/where-a-match-is-played.md) or
[With Lion's NetworkManager](multiplayer/where-a-match-is-played/with-networkmanager.md).

[Consensus](multiplayer/consensus.md) is a way to play through the relay with no player acting as the server: every player is a client and the relay runs the clock. The **Consensus Sprint** sample is a two-player race that uses it.
{% endtab %}
{% endtabs %}
