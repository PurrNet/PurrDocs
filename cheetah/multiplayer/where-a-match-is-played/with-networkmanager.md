---
description: Keep your PurrNet lobby and transport in Unity, and let Cheetah's match use the NetworkManager's connection.
---

# With PurrNet's NetworkManager

If your Unity project already uses PurrNet, you don't have to change how players find each other. Keep your lobby,
your transport and your `NetworkManager`: Cheetah carries the match on the manager's connection, and your menu keeps
starting and stopping it as before.

{% tabs %}
{% tab title="Godot / Godot C# / Three.js" %}
{% hint style="info" %}
PurrNet's `NetworkManager` is part of PurrNet for Unity, so this page is for Unity projects. In your engine, host and
join with `Session`, as in [Where a match is played](../where-a-match-is-played.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## A player-hosted game

When your menu starts and stops the connection, each button calls one of these:

```csharp
networkManager.StartHost();    // Host button on the first machine
networkManager.StartClient();  // Join button on the second machine
networkManager.StopClient();   // Leave button on the client
```

For a new project, follow the two-player setup in [Your first game](../../getting-started/your-first-game.md).

* **The match waits for the connection.** The server starts the match, and each client joins it once PurrNet has
  assigned the client's player ID. With the standard editor start flags, pressing Play starts the host by itself.
* **Leave with `StopClient()`.** If you call `Session.Leave()` while PurrNet is still connected, the client joins
  again.
* **Players keep their PurrNet IDs.** In a view, you can compare a simulated object's `owner` directly with
  `networkManager.localPlayer`.
* **Everything shares one connection.** Your `NetworkIdentity` objects, RPCs and SyncVars travel on the same
  connection as the match.
* **PurrNet checks who joins.** On a `NetworkManager`, PurrNet asks your [authenticator](../who-may-join.md) before it
  gives a player a `PlayerID`, and the host's own player is asked too.
* **Host migration needs no code.** With [host migration](when-the-host-leaves.md) on, the new host's manager starts
  as a host by itself and the others reconnect to it.

## Consensus on PurrTransport

With **Hosting Mode → Consensus** on PurrTransport, `NetworkManager.StartHost()` creates a room and joins it as a
client. Everyone plays as a client, so the player who created the room can leave and the match goes on. Hosted
Consensus needs a linked project. [Playing together with Consensus](../consensus.md) walks you through a two-player
race, from setup to joining and reconnecting.

## Without a NetworkManager

With no manager and no transport in the scene, Cheetah handles the connection itself, and you host and join with
`Session`: see [Where a match is played](../where-a-match-is-played.md#host-join-and-leave). To join a
[dedicated server](dedicated-servers.md), connect with `Session.Connect` directly, even if the project has a
`NetworkManager` waiting to start.

For a match on your own network, you can also use PurrNet's UDP Transport without a `NetworkManager`: see
[Your own network, no relay](your-own-network.md).
{% endtab %}
{% endtabs %}
