---
description: Use Cheetah in a project that has PurrNet Lion, and keep your lobby, your transport and your NetworkManager.
---

# With Lion's NetworkManager

Does your project already use [PurrNet Lion](../README.md#cheetah-and-lion)? Keep your lobby, your transport and your menu. The match uses the connection of your `NetworkManager`.

## Host, join and leave

Your buttons keep calling the `NetworkManager`:

```csharp
networkManager.StartHost();     // Host button
networkManager.StartClient();   // Join button
networkManager.StopClient();    // Leave button
```

The match starts with the connection, and players who connect join it by themselves.

Don't use `Session.Leave()` here: the player is still connected, so they join again.

## Use both in one game

Your `NetworkIdentity` objects, RPCs and SyncVars keep working beside the match. Players have the same ID in both, so you can compare them:

```csharp
bool mine = owner == networkManager.localPlayer;
```

## Set up a new project

Follow steps 1 to 3 of [Your first game](../getting-started/your-first-game.md), but don't add a runner. Then:

1. Create an empty GameObject. Add **UDP Transport**, then **Network Manager**.
2. In the Project window, choose **Create > PurrNet > Network Rules**. Drag the new asset into **Network Rules** on the manager.
3. Drag the UDP Transport into the manager's **Transport** field, and save the scene.
4. Press **Play**. The manager hosts, and your character appears.

For a second player, [open a second editor](../getting-started/your-first-game.md#5-add-a-second-player) and press **Play** there too. It joins the first one.

## Play without a host

With PurrTransport, the match can go on when the player who opened it leaves. Set **Hosting Mode** to **Consensus** on your transport, and keep your buttons as they are.

[Consensus with PurrTransport](with-networkmanager/consensus.md) has the steps and a sample.

## Good to know

* **`StartServer()`** runs the match with no player on that machine.
* **[Host migration](../multiplayer/where-a-match-is-played/when-the-host-leaves.md) needs no code.** The new host's manager starts as a host, and the other players connect to it.
* **Do you check [who can join](../multiplayer/who-may-join.md)?** The manager asks your authenticator before it lets a player in.
* **Do you use a [dedicated server](../multiplayer/where-a-match-is-played/dedicated-servers.md)?** Join it with `Session.ConnectAsync`. The `NetworkManager` isn't used for that.
