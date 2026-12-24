---
description: How players end up in one match, which way of connecting suits your game, and what this section covers.
---

# Playing together

When you press Play, a match runs on this machine, and this machine is its host. Playing together means getting
other machines into that same match. Each of them then runs the match too, with prediction and rollback, and the world
is checked every tick.

What you choose is where the match is played: how players find each other, and which machine (if any) is the host.

## Choosing how players connect

**Relay rooms** are the default, and the right start for most games. A player opens a room on PurrNet's relay, and
players anywhere join with its code. Nobody forwards a port. Link a free PurrNet project before you release. See
[Rooms on PurrNet's relay](where-a-match-is-played/relay-rooms.md).

A relay room is a **Consensus** room unless you choose otherwise: every player is a client, and the relay settles each
tick's inputs. The player who made the room can leave and everyone else keeps playing. See
[Playing together with Consensus](consensus.md). With **Hosting Mode** on **Player Hosted**, the player who opens the
room runs the match instead.

**Your own network** suits players in one place, or two copies of the game on one machine. The host listens on a port,
and others connect to its address with no relay in between. Over the internet, the host has to forward the port. See
[Your own network, no relay](where-a-match-is-played/your-own-network.md).

**Dedicated servers** run the match on a machine you control, with no engine and no player as the host. Choose them
when no player should hold the whole match, such as a game that hides state from players, or when the match must not
depend on any player staying. See [Dedicated servers](where-a-match-is-played/dedicated-servers.md).

{% tabs %}
{% tab title="Unity" %}
The ways above are Cheetah's own, for a **standalone** game. **Lion's NetworkManager** is for projects that use
[PurrNet Lion](../README.md#cheetah-and-lion), PurrNet's Unity networking library. Keep your lobby, transport and
`StartHost()`/`StartClient()` buttons, and Cheetah carries the match on the manager's connection. See
[With Lion's NetworkManager](where-a-match-is-played/with-networkmanager.md).
{% endtab %}
{% endtabs %}

When a player-hosted match loses its host, it ends, unless host migration hands it to another player. See
[When the host leaves](where-a-match-is-played/when-the-host-leaves.md).

## In this section

Start with these:

* [Where a match is played](where-a-match-is-played.md): host, join and leave with `Session`, follow the connection,
  kick and ban players, and the ways to connect above.
* [Playing together with Consensus](consensus.md): rooms that no player hosts, what they take, and what to do when one
  won't open.
* [A game's settings](settings.md): the tick rate, the player limit, how clients keep up, host migration, and who may
  join.

Then, as your game needs them:

* [Who may join a match](who-may-join.md): an authenticator that checks a Steam account, a login or a room password,
  and why a join failed.
* [When a join is refused](refused-joins.md): the sentence a joiner reads when their build differs from the host's,
  and what to do about each one.
* [Hiding state from players](hiding-state.md): keep cards, intel or the enemy's base off the machines that shouldn't
  have them, so they can't be cheated out.

For working on the game with your team:

* [Trying simulation edits together](shared-play.md): the host saves a code change, and it goes into the running match
  on every machine.
* [Sharing simulation libraries](shared-libraries.md): one piece of simulation used by several games, or several
  engines.
