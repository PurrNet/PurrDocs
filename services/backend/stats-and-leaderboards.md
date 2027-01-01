---
icon: ranking-star
description: Keep numbers for each player, such as a best score or kills this week, and show them on a leaderboard.
---

# Stats & leaderboards

A stat is a number for each player: a best score, kills this week, games played. Every stat is also a leaderboard that ranks all players of your game.

## Defining stats

On the dashboard, open your project and go to **Progression → Stats & leaderboards**. Pick the scope and press **Add a stat**. Choose a name, and what happens when a new value is written:

| Aggregation | A new value | Use it for |
| --- | --- | --- |
| `max` | Is kept if it is higher | A best score |
| `min` | Is kept if it is lower | A best time |
| `sum` | Is added | Kills, games played |
| `set` | Replaces the old one | A rating |

For a best time, also set the order to `asc`, so that the lowest value ranks first. [Every setting of a stat](stats-and-leaderboards/settings.md) has the rest.

## Write a stat

Your [game server](game-servers.md) writes stats with the secret key:

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);

var result = await server.Stats(playerId).UpdateAsync(new[]
{
    new StatUpdate("highscore", 1200),
    new StatUpdate("kills.weekly", 3),
});
if (!result.success) Debug.LogError(result.error);
```

Either all of them are written or none. The answer has the new values in `result.data.stats`.

## Show a leaderboard

```csharp
var page = await PurrServices.stats
    .GetLeaderboardAsync("highscore", limit: 10);

foreach (var entry in page.data.entries)
    Debug.Log($"#{entry.rank} {entry.displayName ?? "Player"}: {entry.value}");
```

For the next page, pass `offset: page.data.next.Value`. On the last page, `next` is null.

To show the player's own place and the players around it:

```csharp
var me = await PurrServices.stats
    .GetLeaderboardAroundMeAsync("highscore", radius: 3);

if (me.data.rank != null)
    Debug.Log($"You are #{me.data.rank} with {me.data.value}");
```

`GetLeaderboardOfFriendsAsync("highscore")` ranks the player among their [friends](friends.md).

## Start over every week

Set a stat to start over `daily`, `weekly`, `monthly` or with each [season](inventory/seasons.md). Everyone starts from nothing in the new period. You can still show the one that just ended:

```csharp
var lastWeek = await PurrServices.stats
    .GetLeaderboardAsync("kills.weekly", previous: true);
```

## Let the game write a stat

If you have no game server, set a stat's `writes` to `player`. The game can then write it itself:

```csharp
await PurrServices.stats.UpdateAsync(new[]
{
    new StatUpdate("besttime", 8125),
});
```

{% hint style="warning" %}
A player with a modified game can write any value to such a stat. Use it for personal records, and never for a leaderboard with prizes.
{% endhint %}

## Good to know

* **Every signed-in player can read every stat,** and its description. Keep a hidden rating in [player data](player-data.md#values-the-player-cant-change) under a `private.` key.
* **Values are whole numbers.** Save a time in milliseconds.
* **If two players have the same value,** the one who reached it first ranks higher.
* **A project can have 50 stats** for every [scope](README.md#scopes).
* **Your server can create a stat by writing it.** It gets the default settings, `set` and highest first.

## Next

* [Every setting of a stat](stats-and-leaderboards/settings.md): limits, resets and defining stats from a script.
* [More about stats and leaderboards](stats-and-leaderboards/details.md): a player's own stats, names, ranks and errors.
* [Seasons and battle passes](inventory/seasons.md): rewards for a stat that grows over a season.
