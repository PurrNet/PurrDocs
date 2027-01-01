---
description: "API reference of Cheetah for Godot C#. The rest of the public API."
version: ">=0.59.0"
---

# More

## CheetahMultiplayerPeer

`static class CheetahMultiplayerPeer`

Runs the code a game has for Godot's own multiplayer (`[Rpc]`, `MultiplayerSpawner`, `MultiplayerSynchronizer`) between the players of a match: set it where the game set an `ENetMultiplayerPeer`. In new code, send commands and packets. Set one once on every machine, before a match or in one: it connects with each match this machine is in, and waits between them.

Each machine can send about 20 KB a second, to all players together: a chat, a lobby or a small game. What moves all the time belongs in the match. A `MultiplayerSynchronizer` sends every frame until you set its `ReplicationInterval`.

```csharp
public override void _Ready() => Multiplayer.MultiplayerPeer = CheetahMultiplayerPeer.Create();
```

Godot's server, peer 1, is the first player there who has set one, and every other peer's ID is their player number. When that player leaves, `Multiplayer.ServerDisconnected` is raised and the lowest number left becomes peer 1. Simulated code can't use it: write a `[Command]` there.

| Method | What it does |
|---|---|
| `MultiplayerPeer Create()` | Makes a peer to give `Multiplayer.MultiplayerPeer`. |
| `PlayerID GetPlayer(MultiplayerPeer peer, int id)` | The player whose peer ID is `id`. `default` if there is none. |
| `int GetPeerId(MultiplayerPeer peer, PlayerID player)` | The peer ID of a player, for `RpcId`. 0 if nobody is connected yet. |
