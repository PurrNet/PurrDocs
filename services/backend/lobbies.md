---
icon: door-open
description: Let players meet in a lobby before the match, with a list, join codes, quick join, settings, ready states and chat.
---

# Lobbies

A lobby is a room where players meet before a match. One player creates it, and the others find it in a list, type in its code or quick join. Everyone in it sees the same players and settings.

This page uses `PurrServices.lobbies` from code. [PurrLobby](../../tools/purrlobby/README.md) gives you a finished lobby screen on top of it. The players have to be [signed in](sign-in/README.md) first.

## Create or join a lobby

`CreateAsync` and the join calls give the player a token for that lobby. Keep it in `activePlayerToken` and pass it to `Connect`, which tells you about every change:

```csharp
using System.Threading.Tasks;
using PurrNet.Services;
using UnityEngine;

public class LobbyMenu : MonoBehaviour
{
    private LobbyConnection _connection;

    public async Task Create()
    {
        var options = CreateLobbyOptions.Default;   // 8 players, private
        options.name = "Friday night";
        options.visibility = LobbyVisibility.Public;

        var created = await PurrServices.lobbies.CreateAsync(options);
        if (created.success)
            Enter(created.lobby.id, created.playerToken);
        else
            Debug.LogWarning(created.error);
    }

    public async Task Join(string code)
    {
        var joined = await PurrServices.lobbies.JoinByCodeAsync(code);
        if (joined.success)
            Enter(joined.lobbyId, joined.playerToken);
        else
            Debug.LogWarning(joined.error);
    }

    private void Enter(string lobbyId, string playerToken)
    {
        PurrServices.activePlayerToken = playerToken;

        _connection = PurrServices.lobbies.Connect(lobbyId, playerToken);
        _connection.onSnapshot += Show;
    }

    private void Show(LobbySnapshot snapshot)
    {
        Debug.Log($"Code for friends: {snapshot.lobby.code}");
        foreach (var player in snapshot.players)
            Debug.Log(player.displayName);
    }
}
```

`onSnapshot` runs when the player is connected, and again when anything in the lobby changes.

## Show the public lobbies

`ListAsync` returns the public lobbies that are open. Join one with its id:

```csharp
var list = await PurrServices.lobbies.ListAsync();

foreach (var lobby in list.lobbies)
    Debug.Log($"{lobby.name}: {lobby.playerCount}/{lobby.maxPlayers}");

var joined = await PurrServices.lobbies.JoinAsync(list.lobbies[0].id);
```

`QuickJoinAsync()` picks a lobby for the player instead. Both can [filter by map, mode or skill](lobbies/find-a-lobby.md).

## Share the settings and who is ready

The host can store text values on the lobby, such as the map. Each player can store some of their own, such as a team or a ready state:

```csharp
// Host only
await PurrServices.lobbies.SetMetadataAsync(lobbyId,
    new Dictionary<string, string> { ["map"] = "harbor" });

// Any player, for themselves
await PurrServices.lobbies.SetPlayerMetadataAsync(lobbyId,
    new Dictionary<string, string> { ["ready"] = "1" });
```

Everyone reads them from the snapshot, in `snapshot.metadata` and `snapshot.playerMetadata[playerId]`. Keys you leave out keep their value, and an empty string deletes a key.

## Start the game

The host starts the game, and every player in the lobby gets the address to join:

```csharp
_connection.onGameChanged += game =>
{
    if (game.isRunning)
        Debug.Log($"Join at {game.join.address}");
};

// Host only
await PurrServices.lobbies.StartGameAsync(lobbyId);
```

By default the lobby's host also hosts the game, over the PurrNet relay. PurrNet can start a dedicated server instead: see [Game Hosts](game-hosts.md).

## Leave

```csharp
await PurrServices.lobbies.LeaveAsync(lobbyId);
_connection.Disconnect();
PurrServices.activePlayerToken = null;
```

The lobby ends when its last player leaves.

## Good to know

* **The connection keeps the player in the lobby.** A player whose connection closes leaves the lobby. Keep it open during the match if you want everyone back in the same lobby afterwards.
* **When the host leaves,** the player who has been in the lobby the longest becomes the host. `snapshot.lobby.hostPlayerId` says who it is.
* **Players only meet players with the same game version.** Lobbies of version 1.2.0 and 1.3.0 (`Application.version`) never see each other, and neither do their join codes.
* **A player is in one lobby at a time.** Creating or joining one takes them out of the other.
* **Start from `CreateLobbyOptions.Default`.** With `new CreateLobbyOptions()`, the lobby is public and has room for one player.
* **Lobbies work with any networking library.** You only need [PurrServices](../install-purrservices.md), and you can [start the match yourself](lobbies/details.md#start-the-match-yourself).

## Next

* [Find a lobby](lobbies/find-a-lobby.md): filters, sorting and quick join.
* [More about lobbies](lobbies/details.md): chat, kicking, closing a lobby and every event.
* [Lobby limits & errors](lobbies/limits.md): sizes, requests per minute and what each error means.
* [Matchmaking](matchmaking.md): for players who want a match without picking a lobby.
