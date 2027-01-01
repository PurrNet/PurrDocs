---
description: "API reference of Cheetah for Godot. The rest of the public API."
version: ">=0.59.0"
---

# More

## CheetahMultiplayerPeer

`class CheetahMultiplayerPeer extends MultiplayerPeerExtension`

Runs the code a game has for Godot's own multiplayer (`@rpc`, MultiplayerSpawner, MultiplayerSynchronizer) between the players of a match: set it where the game set an ENetMultiplayerPeer. In new code, send commands and packets.

Each machine can send about 20 KB a second, to all players together: a chat, a lobby or a small game. What moves all the time belongs in the match. A MultiplayerSynchronizer sends every frame until you set its replication_interval.

```gdscript
func _ready() -> void:
    multiplayer.multiplayer_peer = CheetahMultiplayerPeer.new()
```

```gdscript
@rpc("any_peer", "call_local")
func chat(text: String) -> void:
    print(multiplayer.get_remote_sender_id(), ": ", text)
```

Set it once on every machine, before a match or in one: it connects with each match this machine is in, and waits between them. Godot's server, peer 1, is the first player there who has set one, and every other peer's ID is their player number. When that player leaves, `multiplayer.server_disconnected` is emitted and the lowest number left becomes peer 1. Simulated code can't use it: write a command there.

| Method | What it does |
|---|---|
| `get_player(id: int) -> int` | The player whose peer ID is `id`, as in Session.players. 0 if there is none. |
| `get_peer_id(player: int) -> int` | The peer ID of a player, for `rpc_id`. 0 if nobody is connected yet. |

| Constant | What it means |
|---|---|
| `MAX_BYTES = 1 << 20` | The longest RPC, in bytes as it is sent. |
