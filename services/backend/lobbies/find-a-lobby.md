---
description: Filter and sort the lobby list by map, mode, skill or free seats, and put a player in a fitting lobby with quick join.
---

# Find a lobby

Players find a public lobby in the list, or let quick join pick one. Both can filter by what the host stored in the [lobby's metadata](../lobbies.md#share-the-settings-and-who-is-ready), such as the map or the mode.

## Filter the list

A `LobbyQuery` holds the filters, the sorting and how many lobbies you want:

```csharp
var list = await PurrServices.lobbies.ListAsync(new LobbyQuery()
    .AddStringFilter("mode", LobbyComparison.Equal, "ctf")
    .AddNumericalFilter("skill", LobbyComparison.GreaterThanOrEqual, 1200)
    .AddNearValueFilter("skill", 1500)   // closest skill first
    .SetSlotsAvailable(2)                // room for me and a friend
    .SetMaxResults(20));

foreach (var lobby in list.lobbies)
    Debug.Log($"{lobby.name}: {lobby.metadata["map"]}");
```

| `LobbyQuery` | What it does |
| --- | --- |
| `AddStringFilter(key, op, value)` | Compares the value as text. A lobby without the key counts as `""` |
| `AddNumericalFilter(key, op, value)` | Compares the value as a whole number. Lobbies without a number there don't match |
| `AddNearValueFilter(key, target)` | Sorts by how close the number is to `target`. Up to 3, applied in order |
| `SetSlotsAvailable(n)` | Only lobbies with at least `n` free seats |
| `SetMaxResults(n)` | 1 to 50. The default is 50 |

`LobbyComparison` is `Equal`, `NotEqual`, `LessThan`, `GreaterThan`, `LessThanOrEqual` or `GreaterThanOrEqual`. Without `AddNearValueFilter`, the lobbies with the latest activity come first.

## Quick join

`QuickJoinAsync` puts the player in a random public lobby that matches. Create one if there is none:

```csharp
var joined = await PurrServices.lobbies.QuickJoinAsync(new LobbyQuery()
    .AddStringFilter("mode", LobbyComparison.Equal, "ctf"));

if (joined.success)
    Enter(joined.lobbyId, joined.playerToken);
else
    await Create();   // nothing to join
```

Quick join uses the text filters, the number filters and `SetSlotsAvailable`. It ignores sorting and `SetMaxResults`.

## Join with a code

Every lobby has a 6-character code in `lobby.code`, without letters and digits that look alike. It also works for private lobbies, so it is how players invite each other:

```csharp
var joined = await PurrServices.lobbies.JoinByCodeAsync("K7WQ2M");
```

Upper and lower case don't matter.

## Good to know

* **Private and closed lobbies** are never listed or quick-joined. Anyone with the code or id of a private lobby can join it while it is open.
* **A query has at most 10 text and number filters.**
* **For filters that only check `Equal`,** pass a `Dictionary<string, string>` to `ListAsync` or `QuickJoinAsync` instead of a query.

## Next

* [Lobbies](../lobbies.md): create a lobby, show its players and start the game.
* [Matchmaking](../matchmaking.md): build fair teams from everyone who is searching.
