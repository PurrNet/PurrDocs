---
icon: clock
description: Call a cloud function every night, every few minutes or once at a set time, without a server that waits for it.
---

# Scheduled functions

A schedule calls one of your functions by itself: weekly rewards, a cleanup every night, or an event that starts at a set time.

## Add a schedule

On the dashboard, open **Cloud code → Schedules**, add one and choose the function and when it runs. Press **Run now** to try it.

| When | Example |
| --- | --- |
| On a cron expression, in UTC | `10 0 * * 1`: Mondays at 00:10 |
| Every number of minutes, from 5 to 43,200 | `360`: every six hours |
| Once, at a time up to a year ahead | `2027-01-31T18:00:00Z` |

## Write the function

Nobody is playing when a schedule runs, so the function needs `callers` `Servers` or `Any`, and `ctx.playerId` is null. To change players, use your project's secret key on [your own host](deploying.md):

{% tabs %}
{% tab title="C#" %}
```csharp
[PurrFunction("weeklyRewards", callers = FunctionCallers.Servers)]
public static async Task WeeklyRewards(FunctionContext ctx)
{
    string key = Environment.GetEnvironmentVariable("PURR_SECRET_KEY");
    var server = PlayerServerClient.ForProject(key, ctx.scope);

    var top = await server.Leaderboards.GetLeaderboardAsync(
        "kills_week", limit: 3, previous: true);
    if (!top.success) throw new FunctionError("no_leaderboard");

    foreach (var entry in top.data.entries)
        await server.Inventory(entry.playerId).GrantAsync("gems", 100);
}
```
{% endtab %}
{% tab title="TypeScript" %}
```ts
export const weeklyRewards = defineFunction("weeklyRewards", async (ctx) => {
  const backend = new BackendClient({
    context: ctx,
    credential: process.env.PURR_SECRET_KEY!,
  });
  const top = await backend.request("GET",
    "/api/server/leaderboards/kills_week?limit=3&period=previous");
  // Reward each player in the answer
}, { callers: "servers" });
```
{% endtab %}
{% endtabs %}

A function [hosted by PurrNet](hosted.md) can run on a schedule too, for example to [call another service](hosted/secrets.md#call-another-service). It can't change players there, because it can't use your secret key.

## Good to know

* **Make it safe to run twice.** You can press **Run now** at any time, and a run that timed out may still have done its work. Save which week you already rewarded.
* **After 10 failures in a row,** the schedule stops until you save the schedules again. A `FunctionError` doesn't count as a failure.
* **A run that was missed** runs once when PurrNet is back.
* **The dashboard shows the last 50 runs** of each schedule, with the result and how long it took.
* **A scope can have 25 schedules,** and nothing runs more often than every 5 minutes. Each run counts toward your [calls per month](README.md#fair-use).

## From a script

With your admin key, `PUT /api/admin/functions/schedules` replaces all schedules of a scope:

```json
{
  "version": 1,
  "schedules": [
    { "name": "weeklyRewards", "function": "weeklyRewards",
      "cron": "10 0 * * 1" },
    { "name": "cleanup", "function": "cleanup",
      "everyMinutes": 360, "args": { "olderThanDays": 30 } },
    { "name": "launchEvent", "function": "startEvent",
      "at": "2027-01-31T18:00:00Z", "enabled": false }
  ]
}
```

An [AI assistant](../ai-assistants.md) can do it with `set_schedules` and `run_schedule`.

## Next

* [Rules](rules.md): call a function when something happens instead.
* [Stats & leaderboards](../stats-and-leaderboards.md): leaderboards that start again every week.
