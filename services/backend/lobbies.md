---
icon: door-open
---

# Lobbies

A lobby is a room where players meet before a match: one player creates it, others find it in a list, join it with a code or are put in one by quick join, and everyone in it sees the same players, settings and chat as they change. This page is the Unity SDK itself, `PurrServices.lobbies`. [PurrLobby](../../tools/purrlobby/README.md) gives you a ready-made lobby UI on top of it.

You can use lobbies with any networking library: [install only PurrServices](getting-started.md#1-install-purrservices). When the match starts, the host puts how to join it (an address, room name or join code) in the [lobby metadata](#lobby-metadata), and the other players connect with that. PurrLobby and games over the PurrNet relay need PurrNet Lion.

```csharp
var lobbies = PurrServices.lobbies;

var options = CreateLobbyOptions.Default;           // 8 players, private
options.name = "Friday night";
options.visibility = LobbyVisibility.Public;
options.metadata = new Dictionary<string, string> { ["map"] = "docks", ["mode"] = "ctf" };

var created = await lobbies.CreateAsync(options);
if (!created.success) { Debug.LogWarning(created.error); return; }

PurrServices.activePlayerToken = created.playerToken;   // every later call about this lobby needs it
var connection = lobbies.Connect(created.lobby.id, created.playerToken);
connection.onSnapshot += snapshot => ShowLobby(snapshot);
```

The player must be [signed in](sign-in/README.md) first: every lobby call goes with their session, and the lobby knows them by their player id and display name.

## Who may do what

Every lobby has one **host**, `LobbyData.hostPlayerId`. The player who creates the lobby is its host.

| | Host | Other members |
| --- | --- | --- |
| Change lobby metadata, kick, open or close the lobby, destroy it | yes | no (403) |
| Change their own player metadata, chat, leave | yes | yes |

When the host leaves or stops answering, the player who joined earliest becomes host. `onPlayerLeft` tells everyone the new host.

`LobbyData.ownerId` is not a player: it names your project and scope. Compare players with `hostPlayerId`.

## Creating a lobby

`CreateAsync(options)` creates the lobby and puts the player in it as host. Start from `CreateLobbyOptions.Default` and change what you need:

| Field | Default | |
| --- | --- | --- |
| `name` | `"Lobby"` | at most 64 characters (longer is cut) |
| `maxPlayers` | `8` | lowered to your plan's largest lobby, raised to at least 1 |
| `visibility` | `LobbyVisibility.Private` | `Public` lobbies are listed and quick-joined; `Private` ones only by code or id |
| `metadata` | none | the lobby's first [metadata](#lobby-metadata) |

{% hint style="warning" %}
`new CreateLobbyOptions { ... }` skips the defaults: `maxPlayers` is then 0, which makes a lobby for 1 player, and `visibility` is `Public`. Use `CreateLobbyOptions.Default`.
{% endhint %}

The answer is a `LobbyResult`: `lobby` (a `LobbyData`) and `playerToken`. A bigger `maxPlayers` than your plan allows is never refused; read the size you got from `created.lobby.maxPlayers`.

Every lobby gets a 6-character join code, `created.lobby.code` (letters and digits without `0`, `O`, `1`, `I`, `L`). Show it to the host so friends can type it in.

## Finding and joining

Creating or joining a lobby takes the player out of any other lobby they were in. Every join answers a `JoinResult`: `lobbyId` and `playerToken`.

### The list

`ListAsync()` lists the **public lobbies that are open to join**. A private lobby, or one the host closed, is never listed.

```csharp
var list = await PurrServices.lobbies.ListAsync(new LobbyQuery()
    .AddStringFilter("mode", LobbyComparison.Equal, "ctf")
    .AddNumericalFilter("skill", LobbyComparison.GreaterThanOrEqual, 1200)
    .AddNearValueFilter("skill", 1500)       // closest skill first
    .SetSlotsAvailable(2)                    // room for me and a friend
    .SetMaxResults(20));

foreach (var lobby in list.lobbies)
    Debug.Log($"{lobby.name} {lobby.playerCount}/{lobby.maxPlayers} {lobby.metadata?["map"]}");
```

`ListAsync(Dictionary<string, string>)` is the short form: every entry is an `Equal` string filter. Each entry is a `LobbyListEntry`: the lobby's fields plus `playerCount` and `metadata`.

| `LobbyQuery` | |
| --- | --- |
| `AddStringFilter(key, op, value)` | compares the lobby metadata value as text. A lobby without the key reads as `""` |
| `AddNumericalFilter(key, op, value)` | reads the metadata value as a whole number. A lobby without the key, or with a value that is not a number, never matches |
| `AddNearValueFilter(key, target)` | sorts by how close the number is to `target`. Up to 3, applied in order |
| `SetSlotsAvailable(n)` | only lobbies with at least `n` free seats |
| `SetMaxResults(n)` | 1 to 50; 50 when not set |

`LobbyComparison` is `Equal`, `NotEqual`, `LessThan`, `GreaterThan`, `LessThanOrEqual` or `GreaterThanOrEqual`. A query has at most 10 string and number filters together. Without a near-value sort, lobbies with recent activity come first.

### By id or code

```csharp
var joined = await PurrServices.lobbies.JoinByCodeAsync(codeField.text);   // any case
// or, with an id from the list:
var joined = await PurrServices.lobbies.JoinAsync(lobbyId);
```

A code works for private lobbies too: it is how players invite each other. A code is exactly 6 characters; anything else is refused before the lookup.

### Quick join

`QuickJoinAsync` puts the player in a public, open lobby that has a free seat and matches the filters. It picks at random among up to 10 matches, so players spread out.

```csharp
var joined = await PurrServices.lobbies.QuickJoinAsync(new LobbyQuery()
    .AddStringFilter("mode", LobbyComparison.Equal, "ctf")
    .SetSlotsAvailable(1));

if (!joined.success) { /* none available: create one instead */ }
```

`QuickJoinAsync(Dictionary<string, string>)` takes `Equal` string filters, and `QuickJoinAsync()` takes any lobby. Quick join uses string filters, number filters and `SetSlotsAvailable` (at least 1). It does not use `AddNearValueFilter` or `SetMaxResults`. With nothing to join it answers 404 "No lobbies available".

## Inside a lobby

After creating or joining, do two things with the `playerToken`:

1. **Set `PurrServices.activePlayerToken`.** Leave, destroy, kick, metadata, chat and `PollAsync` send it to prove the player's seat. Without it they fail with 403 "Invalid or missing player token". Set it back to `null` when the player leaves.
2. **Open the realtime connection** with `Connect(lobbyId, playerToken)`. It keeps the player's seat alive and pushes every change to you.

### The realtime connection

`Connect` returns a `LobbyConnection` that connects at once. `connection.currentSnapshot` is always the latest `LobbySnapshot`: `lobby`, `players`, `metadata`, `playerMetadata` (by player id) and `chat` (the latest messages).

| Event | When |
| --- | --- |
| `onConnected` | the connection is in. `onSnapshot` follows with the whole lobby |
| `onSnapshot(LobbySnapshot)` | after connecting and after every change below. The simplest way to keep a UI right |
| `onPlayerJoined(LobbyPlayer)` | a player joined |
| `onPlayerLeft(playerId, newHostPlayerId)` | a player left, was kicked or stopped answering. `newHostPlayerId` is set when the host changed |
| `onJoinableChanged(bool)` | the host opened or closed the lobby |
| `onMetadataUpdated(metadata)` | the host changed lobby metadata. You get all of it, not only what changed |
| `onPlayerMetadataUpdated(playerId, metadata)` | a player changed their own metadata. All of that player's metadata |
| `onChat(ChatMessage)` | a chat message |
| `onKicked` | this player was kicked |
| `onDestroyed` | the lobby is gone |
| `onDisconnected` | the connection dropped. It reconnects by itself |
| `onError(string)` | something went wrong, with the reason |

`connection.state` is `Disconnected`, `Connecting`, `Authenticating` or `Connected`. A dropped connection retries for about three minutes (1, 2, 4, 8, 16 s, then every 16 s), then gives up with `onError("Max reconnection attempts exceeded")`. After `onKicked` or `onDestroyed` it does not reconnect.

**The connection is the player's seat.** When it closes, the service takes the player out of the lobby, so `connection.Disconnect()` also means leaving. A player whose connection is gone and who does not call `PollAsync` is removed after 30 seconds. When PurrNet itself restarts, players keep their seat and reconnect at once.

`PollAsync(lobbyId, chatAfterSeq)` is the same snapshot over plain HTTP, for when a realtime connection is not possible. Each poll keeps the seat alive, so poll at least every 30 seconds. `chatAfterSeq` returns only chat messages after that `seq`.

### Lobby metadata

Strings the host sets on the lobby: map, mode, region, a password hint, how to connect to the match. Everyone in the lobby sees them, and public lobbies are filtered on them in the list and quick join.

```csharp
await PurrServices.lobbies.SetMetadataAsync(lobbyId, new Dictionary<string, string>
{
    ["map"] = "harbor",     // set or change
    ["mode"] = "",          // an empty string deletes the key
});
```

Keys you leave out stay as they are. Host only. At most 10 keys, each key up to 64 characters and each value up to 256.

### Player metadata

Each player's own strings: team, character, ready. Everyone in the lobby sees them in `snapshot.playerMetadata[playerId]`.

```csharp
await PurrServices.lobbies.SetPlayerMetadataAsync(lobbyId, new Dictionary<string, string> { ["ready"] = "1" });
```

A player changes only their own. Same rules as lobby metadata: merged, `""` deletes, at most 5 keys, 64 and 256 characters.

### Chat

Chat messages are bytes, so they can be text or your own small messages.

```csharp
await PurrServices.lobbies.SendChatAsync(lobbyId, Encoding.UTF8.GetBytes("gg"));

connection.onChat += msg =>
    Debug.Log($"{msg.playerName}: {Encoding.UTF8.GetString(Convert.FromBase64String(msg.data))}");
```

`ChatMessage` has `seq` (counts up per lobby), `playerId`, `playerName`, `data` (the bytes as base64) and `timestamp` (Unix milliseconds). A message is at most 512 bytes. The lobby keeps the last 50; a player who joins later sees those in the snapshot. Show `playerName` and decoded text as plain text, never as rich text.

### Open or closed

`SetJoinableAsync(lobbyId, false)` closes the lobby: nobody can join, by code or any other way (409 "Lobby is not accepting players"), and it leaves the list. `true` opens it again. Host only. Everyone gets `onJoinableChanged`.

### Kick

`KickAsync(lobbyId, playerId)` removes a player. Host only, and not themselves. The kicked player gets `onKicked` and their connection closes; everyone else gets `onPlayerLeft`. A kick is not a ban: if the lobby is open, the player can join again. Close the lobby to keep them out.

### Leave

`LeaveAsync(lobbyId)` takes the player out. Then call `connection.Disconnect()` and set `PurrServices.activePlayerToken = null`. When the last player leaves, the lobby is destroyed.

### Destroy

`DestroyAsync(lobbyId)` ends the lobby for everyone. Host only. Every member gets `onDestroyed`. A lobby is also destroyed when the last player leaves or stops answering, and 30 minutes after the last activity.

## Starting the game

The host calls `StartGameAsync(lobbyId)`, and every member gets the game and how to join it in `onGameChanged`. By default the host plays host over the PurrNet relay. With your own servers, PurrNet starts a dedicated server through your cloud function and sends everyone its address. See [Game Hosts](game-hosts.md).

You can also start the match yourself: the host closes the lobby with `SetJoinableAsync(lobbyId, false)`, starts the match and writes how to reach it into lobby metadata, and every member sees it in `onMetadataUpdated` and connects.

Players stay in the lobby while the realtime connection is open. Keep it open through the match to come back to the same lobby afterwards, or leave when the match starts.

For players who want a match without picking a lobby, see [Matchmaking](matchmaking.md).

## Limits

| Limit | Value | Over it |
| --- | --- | --- |
| Players per lobby | Up to **256** by default. Check your project dashboard for its configured capacity. | Larger `maxPlayers` values are clamped to capacity. Joining a full lobby returns 409. |
| Lobbies at once, per project, all scopes together | Unlimited under fair use unless the project has a specific override | 403 `lobby_limit_reached` if a configured limit is reached |
| Lobby metadata | **10** keys, key **64** characters, value **256** | 400 |
| Player metadata | **5** keys per player, key **64** characters, value **256** | 400 |
| Lobby name | **64** characters | cut to 64 |
| Chat message | **512** bytes | 400 |
| Chat kept | last **50** messages | older ones drop off |
| Filters in one query | **10** string and number filters together, **3** near-value sorts | 400 |
| Results of one list | **50** | |
| Seat without a connection or poll | removed after **30 seconds** | |
| Lobby without activity | destroyed after **30 minutes** | |
| Create, join (any way), leave, kick, open/close, destroy, both kinds of metadata | **60** per player per minute, together | 429 `rate_limited` |
| Lists | **60** per player per minute | 429 `rate_limited` |
| `PollAsync` | **120** per player per minute | 429 `rate_limited` |
| Chat | **60** messages per player per minute | 429 `rate_limited` |

Realtime updates over the connection spend no budget. A 429 carries a `Retry-After` header: wait that long.

## Errors

A failed call has `success` false and `error`, a sentence saying what went wrong. Most lobby refusals are that sentence alone; the ones in the table with a `code` also carry it.

| Status | `code` | When |
| --- | --- | --- |
| 400 | none | metadata, chat or filters over a limit; a join code that is not 6 characters; kicking yourself. `error` names the field and the limit |
| 401 | `missing_player_session`, `invalid_player_session` | the player is not signed in, or their session ended: sign in again |
| 403 | none | "Invalid or missing player token": `PurrServices.activePlayerToken` is not this lobby's `playerToken` |
| 403 | none | "Only the host can ...": a member tried a host-only call |
| 403 | `lobby_limit_reached` | the project has its most lobbies at once |
| 404 | none | "Lobby not found" (gone, or another project's or game version's); "Invalid join code"; "Player not in lobby" (kick); "No lobbies available" (quick join) |
| 409 | none | "Lobby is full"; "Lobby is not accepting players" (closed); "Already in lobby"; "Not in lobby" (leave, chat or player metadata after the player left) |
| 429 | `rate_limited` | over a budget above (`Retry-After`) |
| 503 | none | lobby limits could not be read, or no free join code was found: try again |

The full list is on [Limits & errors](limits-and-errors.md).

## Good to know

- **Players only meet players of the same game version.** Lobbies are kept apart by `PurrServices.lobbyCompatibility`, which is your build's `Application.version`. A player on 1.2.0 never sees, joins or quick-joins a 1.3.0 lobby, and their codes do not cross. `LobbyData.compatibility` shows it.
- **Each [scope](README.md#scopes) has its own lobbies**, so lobbies made in the editor never show up in your live game. The dashboard counts active lobbies across all scopes.
- **One lobby at a time.** Creating or joining takes the player out of their other lobby.
- **Display names** come from sign-in. Show them as plain text.
- **`revision`** on `LobbyData` counts up with every change, so you can tell which of two snapshots is newer.
- A private lobby is never listed, but anyone with its code or id can join while it is open. To keep a lobby to invited players, close it once they are in.
