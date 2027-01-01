---
description: What each order state means, what to do when a paid order could not be granted, and how refunds work.
---

# Orders & refunds

Every purchase is an order. A player can list their own, and your [game server](../game-servers.md) can read those of any player:

```csharp
var mine = await PurrServices.purchases.ListAsync();
var theirs = await server.Purchases(playerId).ListAsync();
```

| State | |
| --- | --- |
| `pending` | The checkout started, but the player hasn't paid. After a day it reads `failed` |
| `granted` | Paid, and the player has what they bought |
| `paid` | Paid, but the player couldn't get it yet |
| `failed` | Cancelled or never paid |
| `refunded` | The store gave the money back |

A player can have 10 checkouts waiting.

## Paid, but not granted

This happens when the player already has the most they can hold, or when you removed the product. `grantRefused` on the result says why. Nothing is lost:

* **In the game,** read the order again after the player made room. That gives them the product if it now fits.
* **On your server,** fix the cause and try again:

```csharp
// In the game
var order = await PurrServices.purchases.GetAsync(orderId);

// On your server
var retried = await server.Purchases(playerId).RetryGrantAsync(orderId);
```

## Refunds

Refund the player in the store. The backend then takes back what the player still has of the purchase. What they already spent is listed in `owed`.

| Store | |
| --- | --- |
| Stripe, Xsolla | Happens by itself. A Stripe chargeback counts once you lose the dispute |
| Steam | Tell the backend from your server |

```csharp
await server.Purchases(playerId).RefundAsync(orderId);
```

You can use the same call for a refund the store didn't report. Calling it twice is safe.

## Good to know

* **Deleting an account doesn't free its payments.** The same payment can't be used again on another account or in another scope.
* **`order_closed`** means that the order is already finished, so there is nothing to retry or refund.

## Next

* [Payments](README.md): start a purchase.
* [Error codes](../limits-and-errors/error-codes.md#payments): every payment error.
