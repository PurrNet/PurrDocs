---
description: Redeem Apple and Google Play purchases once, know when to confirm them to the store, and tie each purchase to its player.
---

# Redeem Apple and Google purchases

[Apple](apple.md) and [Google Play](google-play.md) hand the purchase to your game first. The game redeems it with the backend and then confirms it to the store. Neither store can be switched on yet.

## What to do after redeeming

`PurchaseReceipt.NextStep(redeemed)` tells you what to do with the purchase:

| Answer | What to do |
| --- | --- |
| `Confirm` | Confirm it to the store. The player has the product |
| `RetryLater` | Leave it alone. The store hands it to your game again on the next start, and you redeem it then |
| `Refused` | It will never be granted. Don't confirm it, and don't redeem it again |

Never confirm a purchase before it is redeemed. Until then the store keeps it, so nothing is lost when the player closes the game halfway.

## The buyer token

`PrepareStoreAsync` gives the store a token that stands for the signed-in player. The store keeps it with the purchase, so nobody can redeem it on another account.

Call it right before every purchase, and don't start the purchase if it fails. It needs Unity IAP (`com.unity.purchasing`) 5.0.0 or newer. For another store SDK, implement `IStoreBuyerTarget`, or read the token with `PurrServices.purchases.GetBuyerToken(provider)` after `GetOptionsAsync`.

Purchases without a token are accepted, for example from an older build. When no such build is left, turn on **Require the buyer token** for the store on the dashboard.

## Errors

| `errorCode` | |
| --- | --- |
| `receipt_other_buyer` | Another player bought it |
| `receipt_buyer_missing` | It has no buyer token, and you require one |
| `receipt_family_shared` | It was shared through Apple's Family Sharing |
| `receipt_used` | It was already redeemed by another player, or in another scope |

`NextStep` answers `Refused` for all of them.

## Next

* [Orders & refunds](orders.md): what happens after a purchase.
* [Payments](README.md): the stores you can use today.
