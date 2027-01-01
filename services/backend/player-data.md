---
icon: database
description: Save small values for each player, such as settings, progress or a loadout, and load them on any device.
---

# Player data

Save small values for each player: settings, progress, a loadout. Each value has a name, called its key, and can hold any JSON. For a whole save file or a screenshot, use [player files](player-files.md).

The player has to be [signed in](sign-in/README.md) first.

## Save and load

```csharp
using System.Threading.Tasks;
using PurrNet.Services;
using UnityEngine;

public class GameSettings { public float volume = 1f; }

public static class SettingsStore
{
    public static async Task Save(GameSettings settings)
    {
        var saved = await PurrServices.data.SetAsync("settings", settings);
        if (!saved.success) Debug.LogError(saved.error);
    }

    public static async Task<GameSettings> Load()
    {
        var loaded = await PurrServices.data.GetAsync<GameSettings>("settings");
        if (loaded.success) return loaded.data.value;

        // Never saved before
        if (loaded.errorCode == PlayerDataErrors.NotFound)
            return new GameSettings();

        Debug.LogError(loaded.error);
        return null;
    }
}
```

`SetAsync` replaces the whole value. Check `success` on every answer, and compare `errorCode` when you need to know what went wrong.

## Save several values together

`UpdateAsync` saves some keys and removes others. Either everything is saved or nothing is:

```csharp
await PurrServices.data.UpdateAsync(
    new Dictionary<string, object>
    {
        ["gold"] = 90,
        ["items"] = new[] { "sword", "shield" },
    },
    remove: new[] { "old-items" });
```

One call takes up to 25 keys.

## Don't overwrite a newer save

A player can play on two devices. Each value has a `version` that goes up by one with every save. Pass the version you read, and your save only succeeds if nobody else saved in between:

```csharp
var loaded = await PurrServices.data.GetAsync<int>("gold");
int gold = loaded.success ? loaded.data.value : 0;
int version = loaded.success ? loaded.data.version : 0;   // 0: not saved yet

var saved = await PurrServices.data.SetAsync(
    "gold", gold + 10, ifVersion: version);

if (saved.errorCode == PlayerDataErrors.VersionConflict)
{
    // Another device saved first: read it again and retry
}
```

## Values the player can't change

A player with a modified game can save anything. Keep what matters, such as coins or a rank, under a key that only your [game server](game-servers.md) can write:

| Key | The player's game can |
| --- | --- |
| starts with `server.` | read it |
| starts with `private.` | not see it at all |
| anything else | read, write and delete it |

```csharp
// On your game server, with the secret key
await server.Data(playerId).SetAsync("server.coins", 250);
```

You can change these rules in the [access policy](access-policy.md).

## Let other players see a value

By default, only the player and your servers can read a value. Save it as public to show it to every signed-in player of your game:

```csharp
// The player saves their look for everyone
await PurrServices.data.SetAsync("look", look,
    new PlayerDataWriteOptions { visibility = PlayerVisibility.Public });

// Another player reads it
var theirs = await PurrServices.players.Data(otherPlayerId)
    .GetAsync<Look>("look");
if (theirs.success) ShowLook(theirs.data.value);
```

## Good to know

* **A player can have 100 keys of up to 64 KiB each.**
* **A player can send 120 requests a minute.** Files, stats and the other services share this budget, and each key in an `UpdateAsync` counts as one request.
* **A key** has 1 to 64 letters, digits, `.`, `_` or `-`, and starts with a letter or digit.
* **Each [scope](README.md#scopes) has its own values.** What you save in the editor never shows up in the live game.

## Next

* [More about player data](player-data/details.md): lists, conditions, characters and what other players can read.
* [Player files](player-files.md): save slots, replays and screenshots.
* [Stats & leaderboards](stats-and-leaderboards.md): numbers you want to add up or rank.
