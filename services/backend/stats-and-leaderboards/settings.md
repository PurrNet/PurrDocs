---
description: Every setting of a stat, what happens to the saved values when you change one, and how to define stats from a script.
---

# Every setting of a stat

You set these on the dashboard under **Progression → Stats & leaderboards**, or from a script.

| Setting | | Default |
| --- | --- | --- |
| `name` | 1 to 64 letters, digits, `.`, `_` or `-`, starting with a letter or digit | Required |
| `aggregation` | `set`, `max`, `min` or `sum`: what happens to a new value | Required |
| `order` | `desc`: the highest value ranks first. `asc`: the lowest | `desc` |
| `reset` | When every player starts over: `never`, `daily`, `weekly`, `monthly` or `season` | `never` |
| `writes` | `server`, or `player` to let the player's game write it too | `server` |
| `min`, `max` | The lowest and highest value it can hold | None |
| `maxChange` | The most a single write can change it, up or down | None |
| `entity` | Keep it for each [entity](../entities.md) of this type, such as `characters`, instead of each player | Each player |
| `description` | A note of up to 200 characters. Players can see it | |

## When a stat starts over

All times are UTC.

| `reset` | Starts over | `period` in an answer |
| --- | --- | --- |
| `never` | Never | `all` |
| `daily` | 00:00 | `2026-11-17` |
| `weekly` | Monday at 00:00 | `2026-W47` |
| `monthly` | The 1st at 00:00 | `2026-11` |
| `season` | When each [season](../inventory/seasons.md) starts | `season:s1@…` |

The current and the previous period are kept. Older ones are removed. Between two seasons, a season stat can't be written, and a write fails with `no_season`.

## Limits on a value

A write that goes past `min` or `max` fails with `stat_out_of_bounds`. For a `sum`, the new total counts. For the others, the value you send counts, even if it wouldn't have been kept.

A write that changes the value by more than `maxChange` fails with `stat_change_too_large`. A player without a value counts as 0, so a best time in milliseconds needs a `maxChange` at least as high as the first time.

{% hint style="warning" %}
`maxChange` only slows a cheater down, because they can send many writes. If a stat matters, let your game server write it.
{% endhint %}

## When you change a stat

| Change | The saved values |
| --- | --- |
| Remove the stat, or change its `reset` or `entity` | Are deleted |
| Anything else | Stay, even those outside a new `min` or `max` |

A change works right away.

## Create a stat by writing it

If your game server writes a stat that doesn't exist, it is created with `set`, `desc`, `never` and `server`. You can change that on the dashboard later. If you need a `sum` or `max` from the first write, define the stat first. A player's game can never create one. It gets `unknown_stat`.

## From an editor script

```csharp
var admin = BackendAdminClient.FromEnvironment();   // PURR_ADMIN_KEY

var saved = await admin.SetStatDefinitionsAsync(new StatDefinitions
{
    stats = new[]
    {
        new StatDefinition
        {
            name = "highscore",
            aggregation = StatAggregation.Max,
        },
        new StatDefinition
        {
            name = "besttime",
            aggregation = StatAggregation.Min,
            order = StatOrder.Asc,
            writes = StatWriter.Player,
            min = 1000,
        },
    },
});
if (!saved.success) Debug.LogError(saved.error);   // names each problem
```

This replaces the whole list, so a stat you leave out is removed with its values. `GetStatDefinitionsAsync` reads the list.

Over HTTP, use `GET`, `PUT` and `DELETE` on `/api/admin/stats` with the admin key. `POST /api/admin/stats/check` tells you which stats would lose their values, without changing anything. `/api/schema/stats` has the format.

## Next

* [Stats & leaderboards](../stats-and-leaderboards.md): write stats and show them.
* [Entities](../entities.md): a level for each character.
* [Limits & errors](../limits-and-errors.md): every limit and error code.
