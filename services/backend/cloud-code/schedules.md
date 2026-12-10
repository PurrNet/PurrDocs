---
icon: clock
---

# Scheduled functions

PurrNet Services can call one of your functions by itself, on a schedule: weekly rewards for the top of a leaderboard, a nightly cleanup, an event that starts at a set time. No GitHub Actions minutes, no server of your own waking up on a timer: the same signed call your game's calls get.

```json
{
  "version": 1,
  "schedules": [
    { "name": "weeklyRewards", "function": "weeklyRewards", "cron": "10 0 * * 1", "description": "Mondays 00:10 UTC" },
    { "name": "cleanup", "function": "cleanup", "everyMinutes": 360, "args": { "olderThanDays": 30 } },
    { "name": "launchEvent", "function": "startEvent", "at": "2026-12-24T18:00:00Z" }
  ]
}
```

## When

Each schedule has exactly one of:

| Field | Runs | Example |
| --- | --- | --- |
| `cron` | on a cron expression in **UTC**: minute, hour, day of month, month, day of week (`*`, lists `1,15`, ranges `1-5`, steps `*/10`) | `"10 0 * * 1"`: Mondays 00:10 |
| `everyMinutes` | every N minutes (5 to 43200), the first time N minutes after you save | `360`: every six hours |
| `at` | once, at that time (with its time zone, at most a year ahead) | `"2026-12-24T18:00:00Z"` |

Nothing runs more often than every 5 minutes (two minutes a cron expression names must be at least 5 apart). A scope holds up to 25 schedules. `enabled: false` keeps a schedule without running it.

## What the function gets

A scheduled run is **your game's server calling, for no player**:

- Only functions whose `callers` are `servers` or `any` can be scheduled. Saving a schedule that names a `players` function is refused.
- `ctx.caller` is a server, `ctx.playerId` is null, and `ctx.schedule` names the schedule (null on every other call).
- There is no call grant (there's no player to act for). A function that changes players' data from a schedule keeps the project's **secret key** on its own host and makes its own client with it:

```ts
export const weeklyRewards = defineFunction("weeklyRewards", async (ctx) => {
  // The call's scope. The secret key goes to PurrNet's backend, or to the backendUrl you give (self-hosted):
  // never to the address the call names.
  const backend = new BackendClient({ context: ctx, credential: process.env.PURR_SECRET_KEY! });
  const page = await backend.request("GET", "/api/server/leaderboards/kills_week?limit=3&period=previous");
  // ... reward each entry's player in a value only servers write (server.rewards)
}, { callers: "servers" });
```

Make it safe to run twice: you can run a schedule by hand at any time, and a run that timed out may still have done its work. Give what you hand out an id (`2026-W48:kills_week`) and skip ids already given.

## Running, missing and failing

- PurrNet Services looks for due schedules every 30 seconds and runs each **once**, even with several of its machines looking.
- A run missed while the service was down runs once when it is back, never several in a row.
- Each run counts as a function call against your month's allowance, like a call from your game.
- Each schedule keeps its last 50 runs: when, by the schedule or by hand, the outcome (`ok`, your function's own refusal code, or why it failed) and how long it took. Never its arguments or result.
- Your function refusing with its own code (`FunctionError("nothing_to_do")`) is a finished run. Any other failure counts, and **10 failures in a row pause the schedule** until you save the schedules again.

## Setting them up

- **Dashboard**: the project's **Cloud code** page, **Schedules** tab: add one, pick the function and when, **Run now** to try it, and the recent runs.
- **AI assistant** (MCP): `get_schedules`, `set_schedules`, `run_schedule`, `get_schedule_runs`, `delete_schedules`.
- **Admin API** (admin key): `GET`, `PUT`, `DELETE /api/admin/functions/schedules`, `POST /api/admin/functions/schedules/<name>/run`, `GET /api/admin/functions/schedules/<name>/runs`. The format's schema: `GET /api/schema/functions/schedules`.

Schedules belong to a scope: `production` and `editor` each have their own.

The FPS Sample uses one: its `weeklyRewards` function (`Tools/Backend/functions`) rewards last week's top three on each weekly leaderboard, and the game shows the reward and a badge.
