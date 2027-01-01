---
icon: chart-line
description: Count daily players, purchases and your own events, and chart them on your project's Telemetry dashboard.
---

# Analytics

See how many people play each day, how many come back, what they buy, and anything else you want to count. The numbers come from your game and from the backend, and you chart both on the dashboard under **Telemetry**.

{% hint style="info" %}
PurrNet turns Telemetry on for you. [Ask on Discord](https://discord.gg/NP9tP9Qx9R) and say which project it is for.
{% endhint %}

## Send events from your game

Give the event a name, and add what you want to filter by later:

```csharp
using PurrNet.Services;
using PurrNet.Services.Telemetry;

public static class GameAnalytics
{
    public static void MatchFinished(string map, int seconds)
    {
        PurrTelemetry.Track("match.finished", PurrTelemetryProps.Rent()
            .With("map", map)
            .With("seconds", seconds)
            .With("player_id", PurrServices.auth.playerId));
    }
}
```

With `player_id`, you can count players instead of events. It also lets PurrNet delete the player's events together with their account.

Events are sent in groups, every 30 seconds. **Tools → PurrNet → PurrTelemetry** has a button that sends a test event.

## Send events from the backend

The backend already knows about purchases, stats and daily players, so you need no code for those. On the dashboard, open **Telemetry → Event forwarding** and pick the [scope](README.md#scopes).

Press **Make the dashboard** for a start. It gives you a dashboard with:

* daily active players
* players who come back after 1, 7 and 30 days
* players who pay within a week
* revenue and purchases, without test payments
* trades and deleted accounts

To pick events yourself, press **Add event**:

| Event | When |
| --- | --- |
| `player.active` | A player's first request of the day |
| `stat.changed` | A stat has a new value |
| `inventory.changed` | A player got, bought, used or lost an item |
| `payment.paid`, `payment.refunded` | A payment went through, or was refunded |
| `trade.done` | Two players traded |
| `friend.added` | Two players became friends |
| `player.deleted` | An account was deleted |
| `custom.<name>` | Your [game server](game-servers.md) sent it |

You can add conditions, for example to send `stat.changed` only for the stat `kills`.

## Ask an AI assistant

[Connect an assistant](ai-assistants.md) with the permission **Telemetry**, and ask: "How many players were active each day this week?" or "What did we earn in November, without test payments?"

## Good to know

* **Events arrive within a few seconds.** Only new ones are sent, not what happened before you added the event.
* **You can add 30 entries** for every scope.
* **Test in your own scope.** Each event has its `scope`, so you can leave the editor's events out of a chart.
* **Privacy.** Deleting an account deletes the player's events too, and [their export](accounts.md#give-the-player-a-copy-of-their-data) has them.

## Next

* [More about analytics](analytics/details.md): what each event carries, retention and funnel charts, and setting it up from a script.
* [Rules](cloud-code/rules.md): run a function when one of these events happens.
