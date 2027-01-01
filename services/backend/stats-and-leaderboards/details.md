---
description: Show a player's own stats, how ranks and names on a leaderboard work, and what the errors of a write mean.
---

# More about stats and leaderboards

[Stats & leaderboards](../stats-and-leaderboards.md) shows how to write a stat and rank it. This page has the rest.

## Show a player's own stats

```csharp
var mine = await PurrServices.stats.GetAsync();
foreach (var stat in mine.data.stats)
    Debug.Log($"{stat.name}: {stat.value?.ToString() ?? "none yet"}");
```

You get every stat of the project, also those the player has no value in. Your server reads any player's with `server.Stats(playerId).GetAsync()`.

| Field | |
| --- | --- |
| `value` | The value in this period, or `null` |
| `period`, `nextResetAt` | The current period, and when it ends |
| `updatedAt` | When the value last changed |
| `aggregation`, `order`, `reset`, `writes`, `min`, `max`, `maxChange`, `description` | Its [settings](settings.md) |

## Pages and ranks

* A page has 1 to 100 entries, and 10 if you don't say. The offset goes up to 10,000.
* "Around me" shows 0 to 25 entries above and below the player, and 5 if you don't say.
* "Around me" counts down to rank 10,001. For a player further down, `rank` is null and `beyond` is set, so show "10001+". Without a value, both are null.
* `previous: true` reads the period that just ended. A stat that never starts over has none and answers `invalid_period`.
* The friends leaderboard has friends and followed players, but no open requests.
* Your server reads leaderboards with `server.Leaderboards`.

## Names on a leaderboard

`displayName` is the player's name from sign-in. It is saved when the player's own game reads or writes a stat or a leaderboard. If only your server ever wrote stats for a player, the name is null, so show something like "Player". A new name shows up after the player's next such request.

## Stats of characters

If a stat is kept for each [entity](../entities.md), its leaderboard ranks entities. Each entry then has an `entityId`, a `type` and, if the type is public, a `name`. "Around me" and the friends leaderboard only work for stats of players.

## When a write fails

Nothing of the request is written. `errorDetail.index` and `errorDetail.name` say which stat it was.

| `errorCode` | Means |
| --- | --- |
| `server_only` | A player's game wrote a stat that only your server can write |
| `unknown_stat` | There is no such stat |
| `stat_out_of_bounds`, `stat_out_of_range` | The value goes past `min` or `max`, or past ±9,007,199,254,740,991 |
| `stat_change_too_large` | The value changes by more than `maxChange` |
| `stat_limit` | Your server's write would create a 51st stat |
| `stat_wrong_entity` | A character's stat written for the player, or the other way round |
| `no_season` | A season stat, and no season is running |
| `definitions_changed` | Somebody changed the stats at the same moment. Send it again |
| `account_deleted`, `account_being_deleted` | The player is deleting their account |

One request can write 25 stats, each once. Each one counts as a request in the [rate limit](../limits-and-errors.md#requests-per-minute).

## When an account is deleted

[Deleting the account](../accounts.md) deletes the player's values and their name on leaderboards. An export has every value in `stats`.

## Next

* [Every setting of a stat](settings.md): resets and limits on a value.
* [Friends](../friends.md): who is on the friends leaderboard.
* [Limits & errors](../limits-and-errors.md): every limit and error code.
