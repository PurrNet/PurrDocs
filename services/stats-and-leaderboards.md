---
icon: ranking-star
---

# Stats & leaderboards

A stat is a number kept per player: a best score, kills this week, games played. A leaderboard is one stat ranked across the players of your project. Which stats exist is your project's configuration; the values are the players'.

| | |
| --- | --- |
| Stats per project and scope | **50** |
| A value | a whole number from **-9007199254740991 to 9007199254740991** (±(2^53 - 1), what JSON carries exactly) |
| Stat names | 1 to 64 characters: letters, digits, `.` `_` `-`, starting with a letter or digit |
| Stats changed in one request | **25**, each stat once; each counts as one request of the rate limit |
| Leaderboard page | **1 to 100** entries (10 by default), from offset **0 to 10000** |
| Around me | **0 to 25** entries above and below (5 by default) |
| Periods kept | the current one and the previous one |
| Requests | **120 per player per minute**, **1200** per minute for your game server |

## Defining stats

Stats are defined per project and scope, with the **admin key**, from your own tooling (an editor script, a deploy step). In Unity, `BackendAdminClient` is in the editor assembly:

```csharp
var admin = BackendAdminClient.FromEnvironment(); // the key from PURR_ADMIN_KEY
var saved = await admin.SetStatDefinitionsAsync(new StatDefinitions
{
    stats = new[]
    {
        new StatDefinition { name = "highscore", aggregation = StatAggregation.Max },
        new StatDefinition { name = "kills.weekly", aggregation = StatAggregation.Sum, reset = StatReset.Weekly },
        new StatDefinition { name = "besttime", aggregation = StatAggregation.Min, order = StatOrder.Asc, writes = StatWriter.Player },
    }
});
if (saved.errorCode == PlayerDataErrors.InvalidStats) Debug.LogError(saved.error); // names the field and what is allowed
```

| Field | | Default |
| --- | --- | --- |
| `name` | the stat's name; each once | required |
| `aggregation` | how a write changes the stored value: `set` (replaces it), `max` (kept only when higher: a best score), `min` (kept only when lower: a best time), `sum` (added: kills, games played) | required |
| `order` | `desc`: the highest ranks first; `asc`: the lowest ranks first | `desc` |
| `reset` | when every player's value starts over, in UTC: `never`, `daily` (00:00), `weekly` (Monday 00:00, ISO weeks), `monthly` (the 1st, 00:00) | `never` |
| `writes` | `server`: only your game server; `player`: the player's own game client too | `server` |
| `description` | a note for whoever reads the definitions next, at most 200 characters | |

`GetStatDefinitionsAsync` reads them and `ResetStatDefinitionsAsync` removes them all. The format is published at `/api/schema/stats`, every field with what it does. Each change is in the project's change history, like the [access policy](access-policy.md).

{% hint style="danger" %}
**A stat players write can be cheated.** Anything a game client sends can be made up by a player with a modified client. Use `writes: "player"` only where that does not matter (a single-player best time, a personal counter), and never for a leaderboard with prizes. For anything that matters, your [game server](game-servers.md) writes the stat; the player's own write is refused with 403 `server_only`.
{% endhint %}

{% hint style="warning" %}
**Removing a stat deletes every value held for it**, at once. Reading it answers 404 `unknown_stat` and writing it is refused; defined again, it starts empty. Changing a stat's `reset` starts it over too, because its periods no longer mean the same thing. Changing `aggregation`, `order`, `writes` or `description` keeps the values. Changes are in force on every server immediately.
{% endhint %}

## Writing stats

From your game server, with the secret key:

```csharp
var server = new PlayerServerClient(PurrServicesSettings.backendUrl, Environment.GetEnvironmentVariable("PURR_SECRET_KEY"), scope);
IPlayerStatsClient stats = server.Stats(playerId);

var result = await stats.UpdateAsync(new[]
{
    new StatUpdate("highscore", 1200),
    new StatUpdate("kills.weekly", 3),
});
if (result.success)
    foreach (var stat in result.data.stats)
        Debug.Log($"{stat.name} is now {stat.value} ({stat.period})");
```

From the game, only stats defined with `writes: "player"`:

```csharp
var mine = await PurrServices.instance.stats.UpdateAsync(new[] { new StatUpdate("besttime", 8125) });
if (mine.errorCode == PlayerDataErrors.ServerOnly)
    Debug.LogError($"{mine.errorDetail.name} is written by the game server only");
```

- **All or none.** Every update of one request is applied together, each with its stat's aggregation; if one is refused, nothing changes and `errorDetail.index` and `errorDetail.name` say which. Two writes to the same player at once never lose an addition.
- The answer holds each stat's value **after** the change, in the same order: a `max` that was not beaten answers the stored best.
- A `sum` that would leave ±(2^53 - 1) is refused: 400 `stat_out_of_range`, and nothing changes.
- `StatUpdate` throws an `ArgumentException` for a bad name or a value out of range, and `UpdateAsync` for no updates, more than 25 (`PlayerDataLimits.MaxStatUpdates`) or a stat twice, before anything is sent.

`GetAsync()` reads the player's stats: the current period of every defined stat they have a value in.

## Reading a leaderboard

```csharp
var stats = PurrServices.instance.stats;

var page = await stats.GetLeaderboardAsync("highscore", limit: 10);
foreach (var entry in page.data.entries)
    Debug.Log($"#{entry.rank} {entry.displayName ?? "?"}: {entry.value}");
if (page.data.next != null)
    page = await stats.GetLeaderboardAsync("highscore", limit: 10, offset: page.data.next.Value);

var me = await stats.GetLeaderboardAroundMeAsync("highscore", radius: 3);
if (me.data.rank == null) Debug.Log("No score yet");
else Debug.Log($"You are #{me.data.rank} with {me.data.value}");

var lastWeek = await stats.GetLeaderboardAsync("kills.weekly", previous: true);
```

- An entry is `rank` (1 is first), `playerId`, `displayName` and `value`: nothing else of any player is shown.
- **Ties** rank by who reached the value first, then by player id.
- `previous: true` reads the period that just ended (yesterday, last week, last month). A stat that never resets has none: 400 `invalid_period`. Older periods are not kept.
- Your server reads the same pages with `server.Leaderboards.GetLeaderboardAsync(...)`.
- The limit, offset and radius are checked before anything is sent, and an `ArgumentException` names the bound (`PlayerDataLimits.MaxLeaderboardLimit`, `MaxLeaderboardOffset`, `MaxLeaderboardRadius`).

### The names on a leaderboard

The name an entry shows is the player's name from sign-in, stored each time the player's own game reads or writes stats or a leaderboard. A player your server wrote a stat for, who never opened stats or a leaderboard in the game, shows `displayName: null`; a renamed player shows the new name after their next such request. Show something of your own for `null` ("Player", or the start of the player id).

## Periods

A value belongs to a period, named in `period`:

| `reset` | `period` | Starts over |
| --- | --- | --- |
| `never` | `all` | never |
| `daily` | `2026-11-17` | every day at 00:00 UTC |
| `weekly` | `2026-W47` | every Monday at 00:00 UTC (ISO weeks) |
| `monthly` | `2026-11` | on the 1st at 00:00 UTC |

Nothing has to run at the reset: a player's first write in a new period starts from nothing, so the value is the one written, whatever the aggregation.

## Deleting and exporting

Stats are the player's. [Deleting the account](accounts.md) deletes every stat value and the leaderboard name, whoever asks and whatever the access policy says, and the export lists every period held (`export.data.stats`) and the name (`export.data.leaderboardName`).

## Errors

| Status | `code` | Means |
| --- | --- | --- |
| 400 | `invalid_stats` | the definitions do not validate (`problems` names each) |
| 400 | `invalid_stat_name`, `invalid_stat_value` | a name or value breaks its rule (`index`, `name`, `min`, `max`) |
| 400 | `invalid_update`, `duplicate_stat`, `too_many_updates` | an update is malformed, names a stat twice, or has more than 25 |
| 400 | `stat_out_of_range` | a sum would leave ±(2^53 - 1); nothing changed |
| 400 | `invalid_limit`, `invalid_offset`, `invalid_radius`, `invalid_period` | a leaderboard parameter out of range (`min`, `max`) |
| 403 | `server_only` | a player's write to a stat only your server writes (`index`, `name`) |
| 404 | `unknown_stat` | no stat of that name is defined (or it was removed) |
| 409 | `definitions_changed` | the definitions kept changing while the update was written; nothing changed: send it again |

The full list is on [Limits & errors](limits-and-errors.md).
