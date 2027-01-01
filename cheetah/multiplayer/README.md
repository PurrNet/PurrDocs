---
description: Choose who runs the match, and how players find each other.
---

# Ways to connect players

In most games, one player opens a room and the others join it with a code. That works without any setting: go to [Host, join and leave](where-a-match-is-played.md) to write the menu.

This page is for when your game needs something else.

## Hosting Mode

The **Hosting Mode** says who runs the match:

{% demo name="hosting" %}

| Hosting Mode | Who runs the match | Good for |
|---|---|---|
| **Consensus**, the default | Nobody hosts, so any player can leave | Most games |
| **Player Hosted** | The player who opens the room | Games among friends that need a host |
| **Dedicated Server** | [A server that you run](where-a-match-is-played/dedicated-servers.md) | Competitive games with secrets, such as cards |
| **Single Player** | This machine, without a network | Playing alone |

Your game needs a host or a server if it [hides things from players](hiding-state.md), has [endless worlds](../world/endless-worlds.md) or [checks who joins](who-may-join.md) with your own code. See [the full list](consensus.md#what-a-room-can-hold).

{% tabs %}
{% tab title="Unity" %}
Set it in **Project Settings > PurrNet Cheetah**, or on your runner.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Set it in **Project Settings > Cheetah > Hosting Mode**.
{% endtab %}
{% tab title="Three.js" %}
Set it when you load the game:

```ts
await Simulation.load(game, { hosting: "player-hosted" });
```

The others are `"consensus"`, `"dedicated-server"` and `"single-player"`.
{% endtab %}
{% tab title="Unreal" %}
Set it in **Project Settings > Plugins > PurrNet Cheetah > Hosting Mode**.
{% endtab %}
{% endtabs %}

## How players find each other

* **[With a room code](where-a-match-is-played.md).** Players can be anywhere.
* **[With a link](where-a-match-is-played/invite-link.md).** Players join in their browser, with nothing to install.
* **[With a Steam lobby](../guides/steam-lobbies.md).** Players invite their Steam friends.
* **[With an address](where-a-match-is-played/your-own-network.md).** Players on the same network join the host's machine directly.

{% tabs %}
{% tab title="Unity" %}
**Do you use [PurrNet Lion](../README.md#cheetah-and-lion)?** Keep your lobby, your transport and your buttons. Cheetah uses the connection of Lion's `NetworkManager`. See [With Lion's NetworkManager](../unity/with-networkmanager.md).
{% endtab %}
{% endtabs %}

## Next

* [Host, join and leave](where-a-match-is-played.md): write the menu.
* [Match settings](settings.md): change the tick rate and the number of players.
* [Cheating: what works and what doesn't](cheating.md): see what a host could change.
