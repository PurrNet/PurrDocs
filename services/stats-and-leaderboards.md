---
icon: ranking-star
---

# Stats & leaderboards

A stat is a number kept per player: a best score, kills this week, games played. A leaderboard is one stat ranked across the players of your project. Which stats exist is your project's configuration; the values are the players'.

The quickest start needs no configuration at all: your [game server](game-servers.md) writes a stat, and the first write creates it (see [Creating a stat by writing it](#creating-a-stat-by-writing-it)).

| | |
| --- | --- |
| Stats per project and scope | **50** |
| A value | a whole number from **-9007199254740991 to 9007199254740991** (±(2^53 - 1), what JSON carries exactly) |
| Stat names | 1 to 64 characters: letters, digits, `.` `_` `-`, starting with a letter or digit |
| Stats changed in one request | **25**, each stat once; each counts as one request of the rate limit |
| Leaderboard page | **1 to 100** entries (10 by default), from offset **0 to 10000** |
| Around me | **0 to 25** entries above and below (5 by default); ranked down to **10001** |
| Periods kept | the current one and the previous one |
| Requests | **120 per player per minute**, **1200** per minute for your game server |

## Creating a stat by writing it

When your game server (secret key) writes a stat that is not defined yet, the write creates it, in the same step, with the defaults:

| Field | Created as |
| --- | --- |
| `aggregation` | `set`: each write replaces the value |
| `order` | `desc`: the highest ranks first |
| `reset` | `never` |
| `writes` | `server`: only your game server writes it |
| `description` | none |
| `min`, `max`, `maxChange` | none |

```csharp
// Nothing defined yet: this creates "wins" and stores 1 for the player.
await server.Stats(playerId).UpdateAsync(new[] { new StatUpdate("wins", 1) });
```

- **To change the defaults**, change the definition afterwards, like any other: with the admin key (below). For a counter, set `aggregation` to `sum`; for a best score, `max`. Changing `aggregation`, `order`, `writes` or `description` keeps the values; changing `reset` starts the stat over. If the defaults are not what you want from the very first write, define the stat before your server writes it.
- **The name rule and the limit still hold**: at most 50 stats per project and scope. A write that would create one more is refused with 403 `stat_limit` (`PlayerDataErrors.StatLimit`, with `limit`, `index` and `name`), and nothing changes, the stats that are defined included.
- Each stat created this way is in the project's change history (`created`, the stat's name, by `server_key`), written in the same step as the stat and the value: if that record cannot be written, nothing happened at all (503 `not_recorded`), and sending the same write again is safe. A `sum` never counts twice.
- Two servers creating the same stat at the same moment end with one stat, and both writes applied.
- **A player's game never creates a stat.** A write from the game to a stat that is not defined is refused with 404 `unknown_stat`, and so is reading a leaderboard of one. Otherwise a modified client could fill your 50 stats with junk.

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
        new StatDefinition { name = "besttime", aggregation = StatAggregation.Min, order = StatOrder.Asc, writes = StatWriter.Player, min = 1000 },
        new StatDefinition { name = "coins", aggregation = StatAggregation.Sum, min = 0, max = 1000000 },
        new StatDefinition { name = "gems", aggregation = StatAggregation.Sum, writes = StatWriter.Player, min = 0, maxChange = 50 },
    }
});
if (saved.errorCode == PlayerDataErrors.InvalidStats) Debug.LogError(saved.error); // names the field and what is allowed
```

| Field | | Default |
| --- | --- | --- |
| `name` | the stat's name; each once | required |
| `aggregation` | how a write changes the stored value: `set` (replaces it), `max` (kept only when higher: a best score), `min` (kept only when lower: a best time), `sum` (added: kills, games played) | required |
| `order` | `desc`: the highest ranks first; `asc`: the lowest ranks first | `desc` |
| `reset` | when every player's value starts over, in UTC: `never`, `daily` (00:00), `weekly` (Monday 00:00, ISO weeks), `monthly` (the 1st, 00:00), `season` (when each season of the project's [season calendar](inventory.md#seasons) starts) | `never` |
| `writes` | `server`: only your game server; `player`: the player's own game client too | `server` |
| `min`, `max` | the lowest and highest value the stat may hold, whole numbers within ±(2^53 - 1), `min` at most `max`. See [Bounds](#bounds) | none |
| `maxChange` | the most one write may move the stored value, up or down: a whole number from 1 to 2^53 - 1. See [Change per write](#change-per-write) | none |
| `entity` | keep the stat per [entity](entities.md#stats-per-entity) of this type (`"characters"`) instead of per player; its leaderboard then ranks those entities. Changing it removes the stat's values | per player |
| `description` | a note for whoever reads the definitions next, at most 200 characters. Every player sees it in their stat list | |

`GetStatDefinitionsAsync` reads them and `ResetStatDefinitionsAsync` removes them all. `POST /api/admin/stats/check` judges definitions as saving them would, and says which stats would lose their values, without changing anything. The format is published at `/api/schema/stats`, every field with what it does. Each change is in the project's change history, like the [access policy](access-policy.md).

{% hint style="danger" %}
**A stat players write can be cheated.** Anything a game client sends can be made up by a player with a modified client. Use `writes: "player"` only where that does not matter (a single-player best time, a personal counter), and never for a leaderboard with prizes. For anything that matters, your [game server](game-servers.md) writes the stat; the player's own write is refused with 403 `server_only`.
{% endhint %}

{% hint style="warning" %}
**Removing a stat deletes every value held for it**, at once. Reading it answers 404 `unknown_stat` and a player's write is refused; defined again, it starts empty. If your game server still writes it, that write creates it again, with the defaults and no old values. Changing a stat's `reset` starts it over too, because its periods no longer mean the same thing. Changing `aggregation`, `order`, `writes`, `min`, `max`, `maxChange` or `description` keeps the values. Changes are in force on every server immediately.
{% endhint %}

## Writing stats

From your game server, with the secret key (a stat that is not defined yet is created by the write, see above):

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
- A write that would leave the stat's own bounds is refused: 400 `stat_out_of_bounds`, see [Bounds](#bounds).
- A write that would move a stat further than its `maxChange` is refused: 400 `stat_change_too_large`, see [Change per write](#change-per-write).
- If the player's account is deleted while a write is on its way, the write is removed again and answers 410 `account_deleted` (`PlayerDataErrors.AccountDeleted`): nothing of a deleted player stays behind. A write sent while the deletion is running is refused instead, with nothing written: 409 `account_being_deleted` (`PlayerDataErrors.AccountBeingDeleted`); send it again a moment later. If the same player signs in again straight away (same device or Steam account), the new account starts from nothing: a late write is never added to its stats or kept in its values. A write your server starts after the deletion is over is the new account's and stands.
- `StatUpdate` throws an `ArgumentException` for a bad name or a value out of range, and `UpdateAsync` for no updates, more than 25 (`PlayerDataLimits.MaxStatUpdates`) or a stat twice, before anything is sent.

### Bounds

A stat defined with `min` and/or `max` refuses any write that would leave them, from your server and from the game alike: 400 `stat_out_of_bounds` (`PlayerDataErrors.StatOutOfBounds`), with `errorDetail.index`, `name`, `min` and `max` (a bound you did not set is reported as ±(2^53 - 1)). Nothing of the request changes.

- A **`sum`** is checked on the total it would store: with `max = 1000` and 990 stored, adding 20 is refused and adding 10 is not.
- **`set`, `max` and `min`** are checked on the value sent. A value the stat can never hold is refused even where it would not replace the stored one: with `min = 0`, a `max` stat at 400 refuses `-5`, though `-5` would not have beaten 400.
- The check happens in the same step as the write, so two writes at once never pass `max` together.
- **Changing the bounds does not change stored values**: a value already outside new bounds stays as it is (it is neither clamped nor removed), and from then on takes only writes that bring it inside.
- A stat your server created by writing it has no bounds until you add them.
- Bounds limit where a value can end up, not how far one write moves it. For that, see `maxChange` below.

### Change per write

A stat defined with `maxChange` refuses any write that would move the stored value further than that, up or down, from your server and from the game alike: 400 `stat_change_too_large` (`PlayerDataErrors.StatChangeTooLarge`), with `errorDetail.index`, `name` and `maxChange`. Nothing of the request changes.

- The change is what the write would store against what is stored in the current period, and **nothing stored counts as 0**. A `sum` moves by the value sent; a `set` by the difference; a `max` or `min` by how far a new best moves it (a value that is not better moves nothing, and is accepted).
- So a stat that starts far from 0, like a best time in milliseconds, needs a `maxChange` at least as large as its first value, or none.
- It is checked in the same step as the bounds and the write, and is not set on a stat your server created by writing it.

{% hint style="warning" %}
**`maxChange` slows a cheat down; it does not stop one.** It limits one write, not a minute: a modified client can still send as many writes as the rate limit allows. A stat that decides anything that matters is written by your [game server](game-servers.md).
{% endhint %}

## Reading a player's stats

```csharp
var mine = await PurrServices.instance.stats.GetAsync();
foreach (var stat in mine.data.stats)
    Debug.Log($"{stat.name}: {(stat.value?.ToString() ?? "none yet")}, resets {stat.nextResetAt ?? "never"}");
```

`GetAsync()` lists **every stat the project defines**, in the order defined, in one request, whether the player has a value in it or not. Each is a `PlayerStat`:

| Field | |
| --- | --- |
| `name` | the stat |
| `value` | the player's value in the current period; `null` while they have none |
| `period` | the current period (see [Periods](#periods)) |
| `updatedAt` | when the value last changed (ISO 8601, UTC); `null` with no value |
| `aggregation`, `order`, `reset`, `writes` | the stat's definition |
| `min`, `max`, `maxChange` | its bounds and change per write; `null` when not set |
| `description` | its note; `null` when none |
| `nextResetAt` | when the current period ends and the value starts over (ISO 8601, UTC); `null` for `never` |

A write answers the stats it wrote in the same shape, with the values after the change. Your server reads a player's the same way with `server.Stats(playerId).GetAsync()`.

## Reading a leaderboard

```csharp
var stats = PurrServices.instance.stats;

var page = await stats.GetLeaderboardAsync("highscore", limit: 10);
foreach (var entry in page.data.entries)
    Debug.Log($"#{entry.rank} {entry.displayName ?? "?"}: {entry.value}");
if (page.data.next != null)
    page = await stats.GetLeaderboardAsync("highscore", limit: 10, offset: page.data.next.Value);

var me = await stats.GetLeaderboardAroundMeAsync("highscore", radius: 3);
if (me.data.rank != null) Debug.Log($"You are #{me.data.rank} with {me.data.value}");
else if (me.data.beyond != null) Debug.Log($"You are #{me.data.beyond}+ with {me.data.value}");
else Debug.Log("No score yet");

var lastWeek = await stats.GetLeaderboardAsync("kills.weekly", previous: true);

var friends = await stats.GetLeaderboardOfFriendsAsync("highscore");
```

- An entry is `rank` (1 is first), `playerId`, `displayName` and `value`: nothing else of any player is shown.
- **Ties** rank by who reached the value first, then by player id.
- **Around me counts down to rank 10001** (`PlayerDataLimits.MaxLeaderboardRank`), the first rank of the deepest page. A player further down gets their `value`, `rank` null, no entries, and `beyond` set to 10001: show "10001+". `beyond` is null otherwise.
- **Every stat is public.** Every stat is a leaderboard any signed-in player of your game can read, and every player's stat list shows every definition, `description` included. `writes: server` decides who writes, not who reads. A number players must not see (a cheat score, a hidden rating) is not a stat: keep it in [player data](player-data.md) under a name the [access policy](access-policy.md) hides from players (`private.*` by default).
- **The friends leaderboard** ranks the player among their [friends](friends.md) and the players they follow, in the full board's order. Pending requests are not on it.
- **A stat kept per [entity](entities.md#stats-per-entity)** ranks entities: each entry also has `entityId`, `type` and `name` (the entity's name, only for a public type). Around me and the friends leaderboard are for player stats only (400 `entity_leaderboard`).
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

Stats are the player's. [Deleting the account](accounts.md) deletes every stat value and the leaderboard name, whoever asks and whatever the access policy says, and the export lists every period held (`export.data.stats`, each a `PlayerStatValue`: name, value, period, updatedAt) and the name (`export.data.leaderboardName`).

## Errors

| Status | `code` | Means |
| --- | --- | --- |
| 400 | `invalid_stats` | the definitions do not validate (`problems` names each) |
| 400 | `invalid_stat_name`, `invalid_stat_value` | a name or value breaks its rule (`index`, `name`, `min`, `max`) |
| 400 | `invalid_update`, `duplicate_stat`, `too_many_updates` | an update is malformed, names a stat twice, or has more than 25 |
| 400 | `stat_out_of_range` | a sum would leave ±(2^53 - 1); nothing changed |
| 400 | `stat_out_of_bounds` | a write would leave the stat's own `min` or `max` (`index`, `name`, `min`, `max`); nothing changed |
| 400 | `stat_change_too_large` | a write would move the stat further than its `maxChange` (`index`, `name`, `maxChange`); nothing changed |
| 409 | `account_being_deleted` | the player's account is being deleted right now; nothing was written. Send it again in a moment |
| 410 | `account_deleted` | the player's account was deleted while the write was on its way; what it wrote was removed again |
| 400 | `invalid_limit`, `invalid_offset`, `invalid_radius`, `invalid_period` | a leaderboard parameter out of range (`min`, `max`) |
| 400 | `stat_wrong_entity` | a player stat written through an entity, or an entity stat through the player or another type (`index`, `name`, `entity`); nothing changed |
| 400 | `entity_leaderboard` | around me or friends of a leaderboard that ranks entities (`name`, `entity`) |
| 403 | `server_only` | a player's write to a stat only your server writes (`index`, `name`) |
| 403 | `stat_limit` | your server's write would create a stat past the 50 a project may have (`limit`, `index`, `name`); nothing changed |
| 404 | `unknown_stat` | no stat of that name is defined (or it was removed): a player's write, or a leaderboard read |
| 409 | `definitions_changed` | the definitions kept changing while the update was written; nothing changed: send it again |

The full list is on [Limits & errors](limits-and-errors.md).
