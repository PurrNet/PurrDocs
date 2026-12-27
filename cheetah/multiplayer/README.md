---
description: Choose how players find each other and which machine, if any, runs the match for everyone.
---

# Ways to connect players

When you press Play, a match starts on your machine, with only you in it. To play together, other machines join that match. This page helps you choose how.

## Choose a way

| Way | Choose it when | Who runs the match |
|---|---|---|
| [Relay room](where-a-match-is-played/relay-rooms.md) | Players are anywhere, and join with a room code. **Start here**: it suits most games | By default nobody hosts ([Consensus](consensus.md)). You can also let the player who opens the room host it |
| [Your own network](where-a-match-is-played/your-own-network.md) | Players are in one place, or you run two copies of the game on one machine | The player who hosts |
| [Dedicated server](where-a-match-is-played/dedicated-servers.md) | No player should hold the whole match, or the match must not depend on any player staying | A machine you control |

{% tabs %}
{% tab title="Unity" %}
**Does your project use [PurrNet Lion](../README.md#cheetah-and-lion)?** Lion is PurrNet's Unity networking library. Keep your lobby, your transport and your `StartHost()` and `StartClient()` buttons. Cheetah carries the match on the manager's connection. See [With Lion's NetworkManager](where-a-match-is-played/with-networkmanager.md).
{% endtab %}
{% endtabs %}

## Relay rooms: Consensus or a player as host

A *relay* is a server that passes the match's traffic between players, so nobody has to forward a port. A relay room works in one of two ways. You choose with the **Hosting Mode** setting:

* **Consensus** (the default): every player is a client, and the relay settles each tick's inputs. The player who made the room can leave, and everyone else keeps playing.
* **Player Hosted**: the player who opens the room runs the match on their machine. When they leave, the match ends, unless [host migration](where-a-match-is-played/when-the-host-leaves.md) hands it to another player.

Some features need a host or a dedicated server, such as hiding state from players. [What a room can hold](consensus.md#what-a-room-can-hold) lists them.

Before you release, [link a free PurrNet project](where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).

## Next

* [Check a finished match](check-match.md): find out who won without trusting a player's machine.
* [Ranked matches: choose who plays](ranked-matches.md): a pass for each account your matchmaker put together.
* [Host, join and leave](where-a-match-is-played.md): the calls your menu makes.
* [Match settings](settings.md): the tick rate and the number of players.
* [Choose who can join](who-may-join.md): check a Steam account, a login or a password.
