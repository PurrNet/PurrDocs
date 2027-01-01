---
description: Lobby options, every event, chat, kicking, closing and destroying a lobby, polling and starting the match yourself.
---

# More about lobbies

The options, events and calls that the [Lobbies](../lobbies.md) page leaves out.

## Options when you create one

Start from `CreateLobbyOptions.Default` and change what you need:

| Field | Default | |
| --- | --- | --- |
| `name` | `"Lobby"` | Up to 64 characters |
| `maxPlayers` | `8` | Lowered to the most your plan allows. `created.lobby.maxPlayers` is what you got |
| `visibility` | `Private` | `Public` lobbies show up in the list and in quick join. `Private` ones need the code or id |
| `metadata` | none | The lobby's first metadata |

## What the host can do

| | Host | Other players |
| --- | --- | --- |
| Change the lobby's metadata, start and stop the game | yes | no |
| Kick, open or close the lobby, destroy it | yes | no |
| Change their own metadata, chat, leave | yes | yes |

Compare players with `lobby.hostPlayerId` to find the host. `lobby.ownerId` is your project, not a player.

## Events

`Connect` returns a `LobbyConnection`. Its `currentSnapshot` always has the latest `lobby`, `players`, `metadata`, `playerMetadata`, `chat` and `game`.

| Event | Runs when |
| --- | --- |
| `onSnapshot(snapshot)` | the player connected, or anything but the chat changed |
| `onPlayerJoined(player)` | a player joined |
| `onPlayerLeft(playerId, newHostPlayerId)` | a player left, was kicked or lost their connection. `newHostPlayerId` is set if the host changed |
| `onMetadataUpdated(metadata)` | the host changed the lobby's metadata. It has every key |
| `onPlayerMetadataUpdated(playerId, metadata)` | a player changed their own metadata. It has every key of theirs |
| `onJoinableChanged(joinable)` | the host opened or closed the lobby |
| `onGameChanged(game)` | the game is starting, running or over. See [Game Hosts](../game-hosts.md) |
| `onChat(message)` | someone sent a chat message |
| `onKicked` | this player was kicked |
| `onDestroyed` | the lobby ended |
| `onConnected`, `onDisconnected` | the connection opened or dropped |
| `onError(text)` | something went wrong |

A dropped connection reconnects by itself for about three minutes. After that you get `onError` with "Max reconnection attempts exceeded".

## Chat

A chat message is up to 512 bytes, so it can be text or a small message of your own:

```csharp
_connection.onChat += message =>
{
    byte[] bytes = Convert.FromBase64String(message.data);
    Debug.Log($"{message.playerName}: {Encoding.UTF8.GetString(bytes)}");
};

await PurrServices.lobbies.SendChatAsync(
    lobbyId, Encoding.UTF8.GetBytes("gg"));
```

The lobby keeps the last 50 messages, and a player who joins later finds them in `snapshot.chat`. Players choose their own names and text, so show both without rich text.

## Close, kick and destroy

All three are for the host:

```csharp
// Nobody can join any more, not even with the code
await PurrServices.lobbies.SetJoinableAsync(lobbyId, false);

await PurrServices.lobbies.KickAsync(lobbyId, playerId);

// End the lobby for everyone
await PurrServices.lobbies.DestroyAsync(lobbyId);
```

A kicked player can join again while the lobby is open. Close it to keep them out.

## Start the match yourself

You don't have to use `StartGameAsync`. The host can close the lobby, start the match in any way you like and store how to join it in the lobby's metadata:

```csharp
await PurrServices.lobbies.SetJoinableAsync(lobbyId, false);
await PurrServices.lobbies.SetMetadataAsync(lobbyId,
    new Dictionary<string, string> { ["address"] = address });
```

The other players read it in `onMetadataUpdated` and connect.

## Without a connection

Where a WebSocket isn't possible, call `PollAsync(lobbyId)` at least every 30 seconds. It returns the same snapshot and keeps the player in the lobby. Pass the last `seq` you have as `chatAfterSeq` to get only newer chat messages.

## Good to know

* **A player without a connection** who doesn't poll either leaves the lobby after 30 seconds.
* **A lobby ends** 30 minutes after its last activity.
* **`lobby.revision` goes up with every change,** so you can tell which of two snapshots is newer.
* **"Invalid or missing player token"** means `PurrServices.activePlayerToken` isn't the token of this lobby.

## Next

* [Find a lobby](find-a-lobby.md): filters, sorting and quick join.
* [Lobby limits & errors](limits.md): sizes, requests per minute and what each error means.
