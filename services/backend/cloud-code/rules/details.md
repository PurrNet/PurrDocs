---
description: How often a rule tries again, testing a rule's function, what happens to events of deleted players, and rules from a script.
---

# More about rules

The details behind [Rules](../rules.md).

## When a call fails

PurrNet tries again after 1, 5, 30 and 120 minutes, then gives up. A `FunctionError` is your answer, so it isn't tried again.

The dashboard shows each rule's last 50 calls and how many events were delivered, failed or dropped. A scope can have 10,000 events waiting. After that, new ones are dropped.

Don't rely on a rule for something that must never be missed. In rare cases an event is lost when a machine stops. A payment gives its items without any rule.

## Events without a player to change

`ctx.data` and the others don't work for `player.deleted`, an event about nobody and a **Test** from the dashboard.

## Test the function

Build the call with an event of your own:

{% tabs %}
{% tab title="C#" %}
```csharp
var e = FunctionEvent.ForTest("stat.changed",
    new { stat = "kills", previous = 99, value = 100 }, "steam:1");
var ctx = FunctionContext.ForTest(
    null, backend, @event: e, rule: "slayerBadge");
```
{% endtab %}
{% tab title="TypeScript" %}
```ts
const ctx = FunctionContext.forTest(null, {
  backend,
  event: {
    type: "stat.changed",
    playerId: "steam:1",
    data: { stat: "kills", previous: 99, value: 100 },
  },
  rule: "slayerBadge",
});
```
{% endtab %}
{% endtabs %}

## Deleted accounts

Deleting an account also deletes the events about that player that are still waiting. If you keep something about players elsewhere, add a rule for `player.deleted`: your function gets the player's id and can erase it.

Events aren't kept after their function ran. The list of calls on the dashboard has no player ids and no event data.

## Send events over HTTP

`POST /api/server/events` with your secret key and `{ "name", "playerId", "data" }`. Leave out `playerId` for an event about nobody. In TypeScript, use `backend.sendEvent(name, data, { playerId })`.

## From a script

With your admin key, `PUT /api/admin/events/rules` replaces all rules of a scope:

```json
{
  "version": 1,
  "rules": [
    {
      "name": "slayerBadge",
      "event": "stat.changed",
      "when": [
        { "field": "stat", "op": "eq", "value": "kills" },
        { "field": "value", "op": "gte", "value": 100 },
        { "field": "previous", "op": "lt", "value": 100 }
      ],
      "function": "grantSlayerBadge"
    }
  ]
}
```

| Field | |
| --- | --- |
| `name` | Letters, digits and `_`, starting with a letter. A scope can have 50 rules |
| `event` | One of [the events](events.md) |
| `when` | Up to 8 conditions. Leave it out for every event of that type |
| `function` | The function to call |
| `args` | Fixed arguments for the function, up to 16 KB of JSON |
| `perPlayerPerMinute` | 1 to 60. The default is 10 |
| `enabled` | `false` keeps the rule, but it doesn't wait for anything |
| `description` | A note for your team |

A rule you didn't change keeps its counts and stays paused if it was. One you changed starts again.

These routes work with the admin key too:

| Route | |
| --- | --- |
| `GET`, `DELETE /api/admin/events/rules` | Read or remove all rules |
| `POST /api/admin/events/rules/check` | Check rules without saving them |
| `POST /api/admin/events/rules/<name>/test` | Call the function with a made-up event |
| `GET /api/admin/events/rules/<name>/runs` | The last calls |
| `POST /api/admin/events/rules/<name>/resume` | Resume a paused rule |
| `GET /api/schema/events`, `GET /api/schema/events/rules` | The format as a schema |

An [AI assistant](../../ai-assistants.md) can do it too, with `set_rules`, `check_rules`, `test_rule` and `resume_rule`.
