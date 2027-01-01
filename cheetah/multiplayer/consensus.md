---
description: In a Consensus room no player is the host, so the match goes on when anyone leaves. See how it works and what a room can hold.
---

# Consensus rooms: no host

In a **Consensus** room, no player is the host. The player who opened the room can leave, and the others keep playing.

Your game uses these rooms by default. [The menu with Host and Join](where-a-match-is-played.md) opens one, so there's nothing to turn on.

## How it works

Every player's machine runs the whole match. PurrNet's relay collects what each player pressed, and sends the same list to everyone. So every machine gets the same result.

* **Your own moves show instantly.** Your machine doesn't wait for the relay. See [How it works](../how-it-works.md).
* **A bad connection doesn't hold up the others.** If a player's input arrives too late, the match goes on without it. Only that player's screen is corrected.
* **A cheater who changes their game mostly changes their own screen.** See [Cheating](cheating.md) for what they can and can't do.

## What a room can hold

| What | Limit |
|---|---|
| Players | 2 to 64 |
| Ticks per second | 1 to 120 |
| Input | 254 bytes from each player, each tick |
| Distance | Up to about 400 ms from the room's region. The input of players farther away arrives too late to count |

If your game asks for more, the room doesn't open, and the message names the limit.

Some features need a host. Set your [Hosting Mode](README.md#hosting-mode) to **Player Hosted** or **Dedicated Server** for these:

* [Hiding information from players](hiding-state.md), because here every machine has the whole match
* [Endless worlds](../world/endless-worlds.md)
* [Hitting what a player saw](../world/physics/hitting-what-a-player-saw.md)
* [Your own check of who joins](who-may-join.md)

You also can't call [native functions](../simulated-code/native-functions.md) while the match starts.

## Choose a region

A room opens near the player who opens it. To choose the place yourself, set a **Region**, such as `france`.

{% tabs %}
{% tab title="Unity" %}
It's in **Project Settings > PurrNet Cheetah**, below **Hosting Mode**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
It's in **Project Settings > Cheetah**, beside **Hosting Mode**.
{% endtab %}
{% tab title="Three.js" %}
```ts
await Simulation.load(game, { region: "france" });
```
{% endtab %}
{% tab title="Unreal" %}
It's in **Project Settings > Plugins > PurrNet Cheetah**, below **Hosting Mode**.
{% endtab %}
{% endtabs %}

## Good to know

* **Did a player lose their connection?** They join with the same code and get their place back. If they restarted the game, they come back as a new player.
* **Opening a room starts a new match.** If you were playing alone, that match ends when the room opens.
* **To end the match for everyone,** [finish it in simulated code](../simulated-code/match-result.md). No player can end it from a menu.
* **The room closes when the last player leaves.** If they lost their connection, it stays open for two minutes so that they can come back.
* **[Link your project](where-a-match-is-played/link-your-project.md) before you release.** It's free. Without one, built games can't open these rooms.
* **Does a player look late to everyone, but their ping is low?** Their Wi-Fi probably stalls now and then. Cheetah sends their input earlier to make up for it, so the others see it later. A cable fixes it.

{% tabs %}
{% tab title="Unity" %}
* **Do you use Lion's `NetworkManager`?** See [Consensus with PurrTransport](../unity/with-networkmanager/consensus.md).
{% endtab %}
{% endtabs %}

## Next

* [When someone joins late](consensus/late-joiners.md): choose between fast joins and safe ones.
* [When you can't join](refused-joins.md): what each message means.
* [Check a finished match](check-match.md): find out who won without trusting a player's machine.
