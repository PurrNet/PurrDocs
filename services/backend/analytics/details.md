---
description: What each backend event carries, charts for retention and funnels, and changing the event list from a script.
---

# More about analytics

You don't need this page to [use analytics](../analytics.md). It has the details for building your own charts.

## What an event carries

The event's name is its type, such as `stat.changed`, and its source is `backend`. Its own fields are the same as in [rules](../cloud-code/rules/events.md). It also has:

| Property | |
| --- | --- |
| `player_id` | The player it is about. `player.deleted` doesn't have one. |
| `scope` | The scope it happened in |
| `caused_by` | `player`, `server`, `backend` (a payment) or `rule` (a function that a rule called) |
| `entity_type`, `entity_id` | The entity it is about, if there is one |
| `event_id` | The id of this event |

PurrNet leaves out the other player's id in `trade.done` and `friend.added`.

## Charts for players

* **Daily players:** a **unique** count of `player_id` on `player.active`, by day.
* **Retention:** of the players who first did something on a day, how many did it again exactly 1, 7 or 30 days later. A dash means that the day isn't over yet.
* **Funnel:** how many players did the first step, then the second, and so on, within the days you choose. Each step can have its own filters.

Retention and funnels look back 90 days at most. They work with your game's own events too, if those have a `player_id`.

## Send events from your game server

```csharp
await server.Events.SendAsync(
    "bossKilled", new { boss = "dragon" }, playerId);
```

The event is called `custom.bossKilled`. Add that name under **Event forwarding**, or `custom.*` for everything your server sends.

## Change the list from a script

The list is also in the admin API, at `/api/admin/events/analytics` with `GET`, `PUT` and `DELETE`, and in the [assistant's tools](../ai-assistants/tools.md):

```json
{
  "version": 1,
  "track": [
    { "event": "player.active" },
    {
      "event": "stat.changed",
      "when": [
        { "field": "stat", "op": "in", "value": ["kills", "wins"] }
      ]
    },
    { "event": "custom.*" }
  ]
}
```

## Good to know

* **An event can get lost.** One that can't reach Telemetry within two minutes is dropped, so don't use these numbers for accounting.
* **If Telemetry is off,** events wait a short while and arrive once it is on. If it is paused, they are dropped.
* **A name has 128 characters at most,** and an event's properties 8 KB.

## Next

* [Every event](../cloud-code/rules/events.md): the fields of each one.
* [Payments](../payments/README.md): what a payment event is about.
