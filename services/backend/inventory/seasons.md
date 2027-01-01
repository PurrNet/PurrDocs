---
description: Run seasons with a start and an end, and give players a battle pass whose rewards they unlock as they play.
---

# Seasons and battle passes

A season has a name, a start and an end. Ranked leaderboards can start over with each one, and each can have a battle pass: rewards that players unlock as they earn progress, with a free and a premium track.

## Add a season

On the dashboard, open your project and go to **Progression → Seasons**. Pick the scope, press **Add season** and give it a name, such as `s1`, a start and an end.

Show the running season with a countdown:

```csharp
var now = await PurrServices.seasons.GetSeasonsAsync();
if (now.success && now.data.current != null)
{
    var season = now.data.current;
    Debug.Log($"{season.name} ends {season.endsAt}");
}
```

`upcoming` and `previous` are there too, and `now.data.at` is the server's time. Use it for a countdown, because the clock of a player's device can be wrong. Each of the three seasons is null if there is none.

## Reset a leaderboard each season

Set the **reset** of a [stat](../stats-and-leaderboards.md) to `season`. Everyone starts from nothing when a season starts.

## Add a battle pass

1. Under **Progression → Stats & leaderboards**, add a stat for the progress, such as `xp`: aggregation `sum`, reset `season`, written by the server.
2. Under **Inventory → Items**, add the item that unlocks the premium rewards, such as `s1.pass`, with a price. Keep it a normal **Item**.
3. Under **Inventory → Battle passes**, press **Add battle pass**. Pick the season, the stat and the item, then add the tiers. Each tier has the progress that unlocks it, and free rewards, premium rewards or both.

## Give progress

Your [game server](../game-servers.md) adds to the stat, for example after a match:

```csharp
await server.Stats(playerId).UpdateAsync(new[]
{
    new StatUpdate("xp", 120),
});
```

## Show the pass and claim rewards

```csharp
var passes = await PurrServices.seasons.GetPassesAsync();
var pass = passes.data.Find("s1");
if (pass == null || pass.misconfigured) return;

Debug.Log($"{pass.progress} xp, next tier at {pass.NextTier()?.at}");

if (pass.ClaimableTiers().Length > 0)
{
    var claim = await PurrServices.seasons.ClaimAsync("s1");
    foreach (var reward in claim.data.claimed)
        Debug.Log($"tier {reward.tier} ({reward.track})");
}
```

`ClaimAsync("s1")` claims everything the player has unlocked. To claim only some tiers, pass their numbers: `ClaimAsync("s1", new[] { 3, 4 })`.

## Sell the premium pass

It is a normal item, so players buy it like any other:

```csharp
await PurrServices.inventory.PurchaseAsync("s1.pass");
```

A player who buys it late can still claim the premium rewards of every tier they have unlocked.

## Good to know

* **The pass can only be bought or given while its season runs.** The player has it until the season ends.
* **Players have 7 more days to claim** after a season ends. `pass.claimsUntil` has the time.
* **Progress only grows.** A negative write to the stat of a pass fails with `stat_only_grows`.
* **You can't change what has started.** The name and start of a running season are fixed, but you can still move its end. An ended season can't be changed at all, and can be removed 7 days after its end.
* **`misconfigured` is true** if the stat or the season doesn't fit the pass. Check that the stat resets each season and that only your server writes it.

## Next

* [More about seasons and passes](season-details.md): JSON, rules, errors, and passes for each character.
* [Stats & leaderboards](../stats-and-leaderboards.md): write stats and rank players.
* [Shops, chests and crafting](shop.md): starter packs, memberships and purchase limits.
