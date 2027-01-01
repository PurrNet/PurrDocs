---
description: Every setting of trading with its default, the states of a trade, and the errors an offer can return.
---

# Every trading setting

You set these on the dashboard under **Inventory → Trading**, or as `trading` in the [item catalog](settings.md#from-a-script).

| Setting | | Default |
| --- | --- | --- |
| `with` | `none`: nobody trades. `friends`: only two friends. `anyone`: any two players who haven't blocked each other | `none` |
| `approval` | `server`: an accepted trade waits for your game server. `none`: it happens right away | `none` |
| `approvalWindow` | How many seconds it waits, 300 to 604 800 (7 days) | 3600 |
| `hold` | For how many seconds a player can't trade on, use up or spend what they got, 0 to 2 592 000 (30 days). Your server still can | 0 |
| `maxOpenOffers` | Open offers one player can have sent, 1 to 50 | 10 |
| `maxOffersPerPair` | How many of those can be to the same player, 1 to 50 | 3 |
| `maxLines` | Different items on each side of an offer, 1 to 10 | 10 |
| `offerTtl` | How many seconds an offer is open, 300 to 604 800 | 86400 |
| `dailyLimit` | The most of an item one player can send each day (UTC), such as `{ "gold": 100000 }` | None |
| `currencies` | Whether currencies can be traded. Each one also needs `tradable` | `true` |

```json
{ "version": 1, "items": [
  { "name": "gold", "kind": "currency", "tradable": true },
  { "name": "sword.rune", "instanced": true, "tradable": true }
], "trading": {
  "with": "friends", "hold": 86400, "dailyLimit": { "gold": 100000 }
} }
```

## States of a trade

| `state` | |
| --- | --- |
| `open` | Waiting for the other player |
| `pending_approval` | Accepted, and waiting for your server |
| `done` | The items have changed hands |
| `cancelled` | The sender took it back |
| `declined` | The other player turned it down, or your server rejected it |
| `expired` | Nobody answered in time |

## Details of an offer

* **A shorter time:** pass `expiresInSeconds` to `OfferAsync`, from 300 up to your `offerTtl`.
* **Gear in an offer** is recorded with its data. If your server changes the piece before the trade, accepting fails with `trade_unavailable`.
* **A piece you ask for** can be named with its version, `TradeLine.Instance(id, version)`. The trade then only works if the piece hasn't changed.
* **A traded piece** keeps its id, data and version.
* **A player sees the newest 20 offers** they received.
* **Each player can do 20 things a minute:** offers, accepts, cancels and declines together.
* **Your server can't make or accept offers.** To move items, it uses `ConsumeAsync` and `GrantAsync`.

## Errors

| `code` | Status | |
| --- | --- | --- |
| `trading_disabled` | 403 | Trading is off |
| `trade_refused` | 403 | These two players can't trade. The same answer for a blocked player, someone who isn't a friend, and an id without a player |
| `not_tradable` | 400 | An item can't be traded. See `side`, `index` and `item` |
| `trade_unavailable` | 409 | Something in the trade is no longer there. The offer stays open |
| `trade_closed` | 409 | The offer is no longer open, or not waiting for approval. See `state` |
| `open_offer_limit` | 409 | The player has too many open offers |
| `pair_offer_limit` | 409 | Too many open offers to this player |
| `daily_limit` | 409 | Past the `dailyLimit` of an item. See `item` and `side` |
| `item_held` | 409 | The player got the item in a trade, and it is still on hold |

## Next

* [Trading](trading.md): turn it on, make an offer and answer one.
* [Every setting of an item](settings.md): the rest of the catalog.
