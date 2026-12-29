---
description: Keep your PurrNet Lion lobby and transport in Unity, and let Cheetah's match use the NetworkManager's connection.
---

# With Lion's NetworkManager

If your Unity project already uses [PurrNet Lion](../../README.md#cheetah-and-lion), keep your lobby, your transport and your `NetworkManager`. Cheetah carries the match on the manager's connection. Lion is PurrNet's Unity networking library, with RPCs and SyncVars.

{% tabs %}
{% tab title="Godot / Godot C# / Three.js" %}
{% hint style="info" %}
This page is for Unity projects, because Lion is for Unity. In your engine, host and join with `Session`, as in [Host, join and leave](../where-a-match-is-played.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## A player-hosted game

Your menu starts and stops the connection as before. Each button calls one of these:

```csharp
networkManager.StartHost();    // Host button on the first machine
networkManager.StartClient();  // Join button on the second machine
networkManager.StopClient();   // Leave button on the client
```

The match follows the connection. The server starts the match, and each client joins it once Lion has given the client its player ID. With the manager's standard start flags, pressing Play in the editor starts the host. With none set, nothing starts until your code calls the `NetworkManager`.

* **`StartHost()` runs the match and plays in it.** `StartServer()` runs it with no player on that machine.
* **Leave with `StopClient()`, not `Session.Leave()`.** If you call `Session.Leave()` while Lion is still connected, the client joins again.
* **Players keep their Lion IDs.** In a view, compare a simulated object's `owner` directly with `networkManager.localPlayer`.
* **Everything shares one connection.** Your `NetworkIdentity` objects, RPCs and SyncVars travel beside the match.

For a new project, follow the two-player setup in [Your first game](../../getting-started/your-first-game.md).

## Use Consensus on PurrTransport

In a Consensus room, everyone plays as a client. The player who created the room can leave, and the match goes on.

Set **Hosting Mode → Consensus** on your PurrTransport. `NetworkManager.StartHost()` then creates a room and joins it as a client. Hosted Consensus needs a linked project.

[Consensus rooms: no host](../consensus.md#with-lions-networkmanager) walks you through a two-player race, from setup to joining and reconnecting.

## Details

* **Who may join.** The `NetworkManager` asks your [authenticator](../who-may-join.md) before it gives a player a `PlayerID`. The host's own player is asked too.
* **Host migration needs no code.** With [host migration](when-the-host-leaves.md) on, the new host's manager starts as a host and the others reconnect to it.
* **No manager and no transport in the scene?** Then Cheetah is standalone and handles the connection. Use `Session`, as in [Host, join and leave](../where-a-match-is-played.md).
* **Dedicated servers.** To join a [dedicated server](dedicated-servers.md), call `Session.Connect` directly, even if the project has a `NetworkManager` waiting to start.
* **UDP without a manager.** On your own network, you can use Lion's UDP Transport without a `NetworkManager`. See [Your own network](your-own-network.md).
{% endtab %}
{% endtabs %}
