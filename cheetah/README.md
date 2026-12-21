---
description: PurrNet Cheetah runs your game's code as a deterministic match, with prediction and rollback done for you, in your engine's own language.
---

# Cheetah

PurrNet Cheetah runs your game's code as a deterministic match. Every machine in a game runs the same match, tick by tick, with the same inputs, and gets the same result. Cheetah predicts your own moves so they show at once, rolls back and corrects when a guess about another player turns out wrong, and checks every tick that all machines still agree.

You write it in your engine's own language, the way you already write gameplay code: C# in Unity, GDScript or C# in Godot, TypeScript with Three.js, and C++ or Blueprints in Unreal. You mark which classes are part of the match. Cheetah builds them into the match and runs them on every machine. Everything else stays your ordinary code.

## Why Cheetah exists

Networked gameplay is usually written twice: once as the game, and again as the networking around it (what to send, who is in charge of it, what to do when it arrives late). Prediction makes that harder still, because every piece of gameplay then has to be saved, rewound and replayed correctly.

Cheetah takes that second layer away. Your gameplay code is the match. Since every machine runs the same match from the same inputs, there is no state to sync by hand, no RPC to send for each change, and no rollback code to write. The server stays in charge, so a modified client can't simply decide where it is, and your own input still feels instant.

## Who it's for

Cheetah suits games where players act on the same world and it has to feel responsive: action games, shooters, fighting and sports games, physics games, co-op with lots of moving parts, strategy games with many units. It is also a good fit if you want to write the game first and have multiplayer come with it, rather than designing the netcode up front.

If your game is mostly menus and turns, or players barely touch each other's state, plain PurrNet with RPCs and SyncVars may be all you need.

## The mental model

Your code lives in one of two places:

* **The match.** A *simulated* class is part of the match. Its fields are the match's state: the same on every machine, sent, rolled back with the match and checked every tick. Its simulated methods run once a *tick*, a fixed step of the match's time, on every machine.
* **This machine.** Everything else belongs to the machine it runs on: the camera, the HUD, sounds, particles, animation that only shows things. This code reads the match and shows it. It never changes the match directly. To change something (a button press, a menu choice), it sends a command to the match.

A simulated class can hold both: the match's fields and code, and beside them a *view* that shows this machine what the match is doing.

```mermaid
flowchart LR
  A["Each player's input"] --> B["The match: simulated code, once a tick, on every machine"]
  B --> C["Views, HUD, sound: this machine, every frame"]
  C -- "commands" --> B
```

[How Cheetah works](how-it-works.md) explains ticks, prediction, rollback and why the same code gives the same result everywhere.

## Cheetah, PurrNet and PurrDiction

Cheetah is part of PurrNet.

* **PurrNet**: in Unity, Cheetah can use your existing `NetworkManager`, transport and lobby, and your other PurrNet objects, RPCs and SyncVars share the connection. Or it runs standalone: with no `NetworkManager` in the scene, Cheetah opens rooms on PurrNet's relay itself, so players can join each other with a code and nobody forwards a port. In Godot, Three.js and Unreal, Cheetah always runs standalone and handles the connection itself ([Where a match is played](multiplayer/where-a-match-is-played.md)).
* **PurrDiction**: [PurrDiction](../client-side-prediction/README.md) is PurrNet's client-side prediction addon, where you write the input, state and replay-safe simulation of each predicted object yourself. With Cheetah you don't write prediction at all: the whole match is predicted and rolled back for you, because the whole match is deterministic.

{% tabs %}
{% tab title="Unity" %}
### Already using PurrNet?

Keep your `NetworkManager`, transport and lobby: Cheetah detects PurrNet 1.26 or newer and uses the manager's connection ([Where a match is played](multiplayer/where-a-match-is-played/with-networkmanager.md#a-player-hosted-game)). For a standalone game, use `Session` to host or join ([Standalone with Session](multiplayer/where-a-match-is-played.md#host-join-and-leave)).

[Consensus](multiplayer/consensus.md) is a way to play through the relay with no player acting as the server: every player is a client and the relay runs the clock. The **Consensus Sprint** sample is a two-player race that uses it.
{% endtab %}
{% endtabs %}

## Engines

Cheetah works the same way in each engine, and these docs show the code for the engine you pick in the page header.

| Engine | You write | Status |
|---|---|---|
| [Unity](unity/README.md) | C# | Supported |
| [Godot](godot/README.md) | GDScript | Supported |
| [Godot C#](godot-csharp/README.md) | C# with Godot's .NET build | Supported |
| [Three.js](three-js/README.md) | TypeScript, built with Vite | Supported |
| [Unreal](unreal/README.md) | C++ and Blueprints | Early: the match runs on Play, but parts of the editor integration aren't built yet |

## Start here

1. Pick your engine in the page header, then [install Cheetah](getting-started/README.md).
2. Make [your first game](getting-started/your-first-game.md): two scripts, press Play, and a second player joining. It takes about ten minutes.
3. Read [How Cheetah works](how-it-works.md) for the ideas behind it.
4. Read [Simulated scripts](simulated-code/simulated-scripts.md): what a simulated class may hold and do.
5. Build [a whole small game](getting-started/arena-shooter.md): an arena shooter with shots, hits, a score, a HUD and effects.

{% tabs %}
{% tab title="Unity" %}
Prefer to read a finished game first? Open the **Arena** sample: in **Window > Package Manager**, select **PurrNet Cheetah**, open **Samples** and import **Arena**. It is a small shooter for up to four players, with walls, a host and join menu, and every script commented. Open `Arena.unity` and press Play. Its HUD uses Unity UI, so in a minimal Unity 6 project install **Unity UI** (`com.unity.ugui` 2.0.0) by package name first.

Have a game already? [Making your scripts simulated](unity/making-scripts-simulated.md) turns your `MonoBehaviour`s into simulated classes and shows every change before it writes anything.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Simulated code has some rules, because every machine has to get the same result from it: it can't read the clock, a file or anything else that differs between machines. You don't have to memorize them. A line the match can't run is refused before Play, at its line, with what to write instead.
{% endhint %}
