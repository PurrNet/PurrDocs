---
description: Open a room on PurrNet's relay so players anywhere can join with a code, and link your project before you release.
---

# Rooms on PurrNet's relay

A relay is a server that sits between the players and passes the match's traffic along. Because every player connects
out to the relay, nobody has to forward a port or know anyone's address: the host opens a room, and the others join it
with the room's code. This is what `Session` does unless you choose otherwise, so it is the easiest way to play with
friends over the internet.

The relay is PurrRelay, the same one Lion's PurrTransport uses in Unity.

## Open a room

{% tabs %}
{% tab title="Unity / Godot C#" %}
Call `Session.Open()` with the default transport. It opens a room on PurrNet's relay and starts a new match in it.
{% endtab %}

{% tab title="Godot / Three.js" %}
Call `Session.open()` with the default transport. It opens a room on PurrNet's relay and starts a new match in it.
{% endtab %}
{% endtabs %}

A player anywhere can now join with the room code, which you show as in
[Host, join and leave](../where-a-match-is-played.md#host-join-and-leave).

## Send friends a link

The quickest way to play with others is a web build on a temporary link. You need no account, and nobody installs
anything:

1. Export your game for the web. In Unity, build for **Web** in **File > Build Profiles**. In Godot, export with the
   **Web** preset as `index.html` (Godot C# can't export for the web). With Three.js, run `npm run build`.
2. Publish the folder: `node publish-game.mjs "<build folder>"`, with the script from
   [Web games](../../../services/web-games.md#from-the-command-line). Your AI assistant can do both steps for you.
3. Host a room in the page, then send the link with `?join=` and the room's code at its end:
   `https://<your game>.purrgames.dev/?join=K7QF2M`. Whoever opens it is in your room as the game starts, with no code
   to write for it.

If your game asks for something first, such as a name, use another word in the link, such as `?invite=K7QF2M`. Read it
from the page's address and call `Session.Join(code)` once the player is ready.

A temporary link has test rooms with no project linked. It is deleted after 7 days without a play.

## Link your project before you release

Until you link your game to a PurrNet project, its rooms are for testing: a released game can't open or join Consensus
rooms, and Player Hosted ones go on PurrNet's shared test relay. Linking a free project fixes that:

{% tabs %}
{% tab title="Unity" %}
Link the project in **Project Settings > PurrNet Cheetah**.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Click **Sign In & Link Free Project** at the top of the Cheetah panel. It makes a project on purrnet.dev and links
this one to it.
{% endtab %}

{% tab title="Three.js" %}
Give the project's key as the page loads the game:

```ts
Simulation.load(game, { projectKey: "..." })
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Opening, joining and leaving rooms through the relay with your project key works in Unreal, and so does joining by
address. Linking a project from the editor isn't available in Unreal yet, and neither is carrying the match on a
transport your game already has.
{% endhint %}
{% endtab %}
{% endtabs %}

For what a linked project gives you on the relay (production use and relay traffic on your dashboard), see
[PurrRelay with PurrTransport](https://purrnet.dev/docs/systems-and-modules/transports/purr-transport) in the PurrNet
docs.

## Joining directly on the same network

A room can also be joined without the relay, by players who can reach the host directly.

{% tabs %}
{% tab title="Unity" %}
With **Hosting Mode** on **Player Hosted**, `Session.Open()` also listens on port 7777, except on the web. A machine on the same network joins it directly with
`Session.Connect("192.168.1.20")`, using the host's address, and a second game on the host's own machine joins with
`Session.Connect("127.0.0.1")`. No relay sits between them.
{% endtab %}

{% tab title="Godot / Godot C#" %}
When you give `Session.open` (C# `Session.Open`) a port, the room also listens on that UDP port. A machine on the
same network joins it directly at the host's address, and a second game on the host's own machine joins at
`"127.0.0.1"`. No relay sits between them.
{% endtab %}

{% tab title="Three.js" %}
Browsers always meet through a relay. For tests on your own machine, you can run a relay locally: see
[Your own network, no relay](your-own-network.md).
{% endtab %}
{% endtabs %}

## Good to know

* Players in a Player Hosted room can take the match over when the host leaves, if you turn on host migration. See
  [When the host leaves](when-the-host-leaves.md).
* Everyone in a room needs a build with the same settings and simulated code:
  [When a join is refused](../refused-joins.md) lists what can differ.
* Rooms are [Consensus](../consensus.md) rooms by default: the relay itself runs the clock, no player is the host, and
  opening one starts a new match. Set **Hosting Mode** to **Player Hosted** to open the match you're already playing.
