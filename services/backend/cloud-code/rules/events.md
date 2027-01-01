---
description: Every event a rule can wait for, with its fields, and the conditions you can check on them.
---

# Every event

These are the events a [rule](../rules.md) can wait for. An event fires after the change was saved, and never for a request that was refused.

| Event | When | Fields |
| --- | --- | --- |
| `stat.changed` | A [stat](../../stats-and-leaderboards.md) got another value | `stat`, `previous` (null if there was none in this period), `value`, `period` |
| `inventory.changed` | A player got, bought, used up or lost an item, once for each item | `op` (`grant`, `purchase`, `consume` or `revoke`), `item`, `delta`, `count` |
| `payment.paid` | A [payment](../../payments/README.md) arrived and its items were given | `provider`, `product`, `orderId`, `quantity`, `amount` in cents, `currency`, `sandbox` |
| `payment.refunded` | A store reported a refund | The same as `payment.paid` |
| `trade.done` | A [trade](../../inventory/trading.md) went through, once for each player | `tradeId`, `with` |
| `friend.added` | Two players became [friends](../../friends.md), once for each | `with` |
| `player.active` | A player's first request of the day (UTC), good for a login reward | `day` |
| `player.deleted` | A player deleted their account | None |
| `custom.<name>` | Your game server [sent it](../rules.md#send-your-own-events) | What your server sent |

`with` is the id of the other player.

## What the function gets

```json
{
  "id": "evt_...",
  "type": "stat.changed",
  "at": "2026-11-23T12:00:00.000Z",
  "playerId": "steam:76561198000000000",
  "entity": null,
  "source": "player",
  "data": { "stat": "kills", "previous": 99, "value": 100, "period": "..." }
}
```

| Field | |
| --- | --- |
| `playerId` | The player it is about. Null for an event about nobody |
| `entity` | The `type` and `id` of the player's [entity](../../entities.md) if the stat or item belongs to one |
| `source` | Who caused it: `player`, `server`, `backend` (payments) or `test` |

## Conditions

A rule can have up to 8 conditions, and all of them have to be true. Each compares one of the fields above, or `entity.type`:

| Operator | |
| --- | --- |
| `eq`, `ne` | Is, or isn't, this value |
| `gt`, `gte`, `lt`, `lte` | Greater or less than a number |
| `in` | One of up to 20 values |
| `exists` | `true`: the field is there and isn't null |

For a custom event, you can use any field on the top level of its data.
