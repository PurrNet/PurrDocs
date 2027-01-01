---
description: List and delete values, save several with a condition each, reach another player's or a character's data, and use it over HTTP.
---

# More about player data

[Player data](../player-data.md) shows how to save and load a value. This page has the rest.

## List and delete

```csharp
var data = PurrServices.data;

var all = await data.ListAsync();
foreach (var entry in all.data.entries)
    Debug.Log($"{entry.key} = {entry.value}");

await data.DeleteAsync("old-key");
await data.DeleteAsync("coins", ifVersion: 3);   // only version 3
await data.RemoveAsync(new[] { "a", "b" });      // several, all or none
```

In a list, `entry.value` is a `JToken`. Use `entry.value.ToObject<T>()` to read it as your own type.

| Field of an entry | |
| --- | --- |
| `key`, `value` | The name and what you saved |
| `version` | 1 after the first save, and one more after each save |
| `updatedAt` | When it was last saved (ISO 8601, UTC) |
| `visibility` | `PlayerVisibility.Owner` or `PlayerVisibility.Public` |

## A condition for each value

To save several values and check the version of each, build the operations yourself:

```csharp
var result = await PurrServices.data.BatchAsync(new[]
{
    PlayerDataOperation.Set("gold", 90, ifVersion: goldVersion),
    PlayerDataOperation.Set("items", items, ifVersion: itemsVersion),
    PlayerDataOperation.Delete("old-items"),
});

if (result.success)
    goldVersion = result.data.results[0].version;   // same order as sent
else if (result.errorCode == PlayerDataErrors.VersionConflict)
    Debug.Log($"{result.errorDetail.key} changed first, nothing was saved");
```

`Set` also takes a `PlayerDataWriteOptions`, for a visibility. A batch has 1 to 25 operations, each key once.

## Whose data

The calls are the same everywhere. What changes is where you call them:

| Whose data | Call it on |
| --- | --- |
| The signed-in player's | `PurrServices.data` |
| Their [character's](../entities.md) | `PurrServices.entities.Entity("characters", id).data` |
| Any player's, from your game server | `server.Data(playerId)` |
| Any player's character, from your game server | `server.Entities(playerId).Entity("characters", id).data` |
| Another player's public values, read only | `PurrServices.players.Data(playerId)` |

## Who can read a public value

The [access policy](../access-policy.md) always has the last word:

| Key | The player | Other players | Your server |
| --- | --- | --- | --- |
| `server.*` | Reads it | Read it only if your server made it public | Everything |
| `private.*` | Nothing | Nothing, public or not | Everything |
| Anything else | Reads, writes and chooses the visibility | Read it if it is public | Everything |

* If you leave the visibility out, a save keeps what the value had.
* To another player, a value that isn't public answers `not_found`, like one that doesn't exist.
* Reading another player's value counts as a request of the player who reads.

## Coming from PlayFab

`UpdateAsync` replaces `UpdateUserData`, `UpdateUserReadOnlyData`, `UpdateUserInternalData` and the character versions of them. Read-only data is a `server.` key, and internal data is a `private.` key. Publisher data that every game of your account reads is [shared data](../shared-data.md). There is no publisher data per player.

## Over HTTP

A batch is one request:

```json
POST /api/player/data
{ "operations": [
  { "op": "set", "key": "gold", "value": 90, "ifVersion": 4 },
  { "op": "delete", "key": "old-items" }
] }
```

If a condition fails, you get 409 `version_conflict` with the operation's `index`, its `key` and the stored `version`. A request can be up to 256 KiB. A misspelled field is refused with `unknown_field`.

## Next

* [Access policy](../access-policy.md): choose what players can change.
* [Game servers](../game-servers.md): change any player's data with the secret key.
* [Limits & errors](../limits-and-errors.md): every limit and error code.
