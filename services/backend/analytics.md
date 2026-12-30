---
icon: chart-line
---

# Analytics

Your game already sends its own analytics with `PurrTelemetry.Track`, and you chart them on the dashboard's **Telemetry** page. Analytics adds what happens in the backend: stats changing, purchases, inventory, trades, friends, daily active players and your game server's own events. You pick which ones, and they show up in Telemetry next to your game's events, ready for the same widgets and filters.

## Turn it on

1. Make sure **Telemetry** is on for the project (**Add-ons**). During early access PurrNet switches it on: ask on Discord and say which project. Until then, events are kept for a short while as unclaimed and become yours once it is on; if Telemetry was paused or stopped, they are refused.
2. Open **Backend > Events**, pick a scope (`production`, `editor`, ...) and press **Add event**.
3. Pick the event, and optionally conditions so you only send what you will chart. Save.

From the next event on, it reaches Telemetry within a few seconds, as an event named by its type (like `stat.changed`) with source `backend`. Nothing is sent until you add an entry, and your game needs no code for it. The page says at the top whether Telemetry is on for the project.

{% hint style="info" %}
**Daily active players** takes one click: **Send daily active players** adds `player.active`. On the Telemetry page, chart a **unique** count of `player_id` on `player.active`, by day.
{% endhint %}

## A dashboard in one click

On **Backend > Events**, **Make the dashboard** (it needs Telemetry on) sends what it needs from the scope and makes a Telemetry dashboard with daily active players, how many come back after 1, 7 and 30 days (retention), how many active players paid within a week (a funnel), revenue by currency (without sandbox payments), purchases by product, items bought, trades and account deletions. It is an ordinary dashboard: change any chart.

Two chart types are made for this: **Retention** (players who did a start event for the first time on a day, and the share back exactly 1, 7, 30... days later; days not over yet show a dash) and **Funnel** (steps in order, each with its own filters, counting players who reach each step within a window of days). Both read at most 90 days and work with any events that carry a player id, the game's own too.

## Ask in plain words

Connect an AI assistant to the project (**Manage > Connect AI**, see [AI assistants](ai-assistants.md)) with a token with **Telemetry** ticked, and ask: "how many players were active each day this week?", "what did we earn per currency in November, without test payments?". It answers with `query_telemetry`, which fills in the same settings a dashboard chart uses: no query language, read only, this project only, at most 90 days at a time.

## What you can send

Three kinds of events end up in Telemetry, and the **Events** page handles two of them:

- **PurrNet Backend's events**: what happens on the backend, recorded for you (stats, purchases, inventory, trades, friends, daily activity).
- **Your game server's events**: `custom.<name>` events your server sends with its secret key.
- **Your game's own analytics** (`PurrTelemetry.Track`) go straight to Telemetry and need nothing on this page.

Every event of [rules](cloud-code/rules.md#events), with the same fields:

| Event | Sent when |
| --- | --- |
| `player.active` | a player's first signed-in request of the day (UTC) |
| `stat.changed` | a stat's value changed |
| `inventory.changed` | a grant, purchase, consume or revoke |
| `payment.paid`, `payment.refunded` | a real-money order was paid, or refunded |
| `payment.stuck` | a real-money order was paid but could not be granted (`reason`) |
| `trade.done` | a trade was carried out |
| `friend.added` | two players became friends |
| `player.deleted` | an account was deleted (sent without the player's id: a count) |
| `custom.<name>` | your game server sent it (`POST /api/server/events`, `Events.SendAsync`) |
| `custom.*` | every event your game server sends |

Conditions work as in rules: `stat.changed` where `stat` is one of `kills, wins` sends only those two stats instead of every stat write.

## What arrives in Telemetry

Each event arrives with source `backend` and its type as the event name. Its fields become properties, plus:

| Property | |
| --- | --- |
| `player_id` | the player it is about |
| `scope` | the scope it happened in, so you can filter `production` from `editor` |
| `event_id` | the event's id |
| `caused_by` | `player`, `server`, `backend` (payments) or `rule` (written by a rule's function) |
| `entity_type`, `entity_id` | for an event about one of the player's entities |

## Privacy

- Another player's id is never sent: `trade.done` and `friend.added` arrive without `with`.
- Only PurrNet Backend sends with source `backend`: your game's own `PurrTelemetry.Track` events can't use it, so a chart filtered on it shows what the backend saw.
- When a player's account is deleted, their events are erased from Telemetry with it, like the events your game sent with their id.
- When a player downloads their data (`account.ExportAsync()`), the export's `telemetry` part covers their Telemetry events too. They are copied in the background: the first export usually says `preparing`, and a later one has a `download` link (valid 7 days).
- The backend keeps none of these events itself.

## From your own tools

The same settings are in the Admin API (`GET`, `PUT`, `DELETE /api/admin/events/analytics` with an admin key; schema `GET /api/schema/events/analytics`) and in the [AI assistant tools](ai-assistants.md) `get_analytics`, `set_analytics` and `delete_analytics`:

```json
{
  "version": 1,
  "track": [
    { "event": "player.active" },
    { "event": "payment.paid" },
    { "event": "stat.changed", "when": [{ "field": "stat", "op": "in", "value": ["kills", "wins"] }] },
    { "event": "custom.*" }
  ]
}
```

## Limits

- Up to 30 entries per scope.
- Sending is best effort: an event that cannot reach Telemetry within two minutes is dropped, and the project's Telemetry quota applies.
