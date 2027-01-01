---
description: Let players offer each other items and gold, and have your server approve a trade before it happens.
---

# Trading

One player offers some of their items, and can ask for some of the other player's in return. The other player accepts or declines.

## Turn trading on

On the dashboard, open your project and go to **Inventory**:

1. On the **Trading** tab, set **Who trades with whom** to `friends` or `anyone`.
2. Turn on **Tradable** for each item and currency that players may trade.

With `friends`, only two [friends](../friends.md) can trade.

## Make an offer

```csharp
var offer = await PurrServices.trades.OfferAsync(friendId,
    give: new[] { TradeLine.Items("gold", 500) },
    want: new[] { TradeLine.Items("potion", 10) });

if (!offer.success)
    Debug.Log(offer.errorCode);
```

Leave out `want` to send a gift. For [gear](gear.md), name the piece with `TradeLine.Instance(pieceId)`.

## Answer an offer

```csharp
var mine = await PurrServices.trades.GetAsync();
foreach (var offer in mine.data.incoming)
    Debug.Log($"{offer.from} offers {offer.give.Length} items");
```

```csharp
var result = await PurrServices.trades.AcceptAsync(offer.id);
if (result.errorCode == PlayerDataErrors.TradeUnavailable)
    Debug.Log("One of you no longer has these items");
```

When a player accepts, both sides change hands together. `DeclineAsync` turns an offer down, and the sender can take it back with `CancelAsync`. `mine.data.outgoing` has the offers a player sent, and `settled` the ones that are over.

## Approve trades on your server

Set **Approval** to `server`. An accepted trade then waits for your [game server](../game-servers.md), which looks at it by its id:

```csharp
var trade = await server.Trades.GetAsync(tradeId);

if (LooksFair(trade.data.trade))
    await server.Trades.ApproveAsync(tradeId);
else
    await server.Trades.RejectAsync(tradeId);
```

The game has to send the id to your server. After an hour without an answer, the trade is over and nothing moves. You can change that time with **Approval window**.

## Good to know

* **An offer doesn't reserve the items.** The sender can still use them. If something is missing when the other player accepts, nothing moves and the offer stays open.
* **An offer is open for a day** by default.
* **Slow down thieves with Trade hold.** What a player gets in a trade then can't be used, spent or traded again for that time.
* **Some items can't be traded:** memberships, packs, battle passes, bound gear, and anything kept for a character.
* **`trade_refused` never says why,** so that a player can't find out that they are blocked.

## Next

* [Every trading setting](trading-settings.md): limits, defaults, states and errors.
* [Gear with its own stats](gear.md): bind a piece so it can't be traded.
* [Friends](../friends.md): let players add each other.
