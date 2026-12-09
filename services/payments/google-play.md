# Google Play (coming soon)

> **Coming soon.** Built from Google's documentation and tested against recordings, but no real sandbox purchase has gone through it yet, so the dashboard does not switch it on. The rest of this page is how it will work.

Players buy with Google Play's own purchase sheet, through Unity IAP. The game hands us the purchase token; we ask Google about it, grant, and then tell Google it is done.

| | |
| --- | --- |
| You need | your package name and a Google Cloud service account with access to your app |
| Where | Android |
| Per product in Play Console | one in-app product; Google sets its price |
| Refunds | not taken back automatically yet: record one with your game server (`RefundAsync`) |
| Tested with a real account | not yet |

## Setting it up

1. Play Console → your app → **Monetize → Products → In-app products**: create the products, for example `gems_500`.
2. Google Cloud console: create a project (or use one), enable the **Google Play Android Developer API**, create a **service account** and download a **JSON key** for it.
3. Play Console → **Users and permissions**: invite the service account's email, with **View financial data** and **Manage orders and subscriptions** for your app.
4. Save the package name and the key file's contents:

   ```
   set_payment_provider  provider: google-play  scope: staging  enabled: true
     settings: { packageName: "com.studio.game", serviceAccountJson: "<the JSON file>" }
   ```

5. `test_payment_provider` checks that the service account can reach your app (Google can take a while to apply new permissions).
6. Name Google's product in each product: `"google-play": { "productId": "gems_500" }`.

## Buying

Right before each purchase, hand Google Play the player's **buyer token**, then buy with Unity IAP 5 as usual, and send the product id and purchase token before confirming it:

```csharp
var store = UnityIAPServices.StoreController();

// 1. Right before buying: this player's buyer token, as Play's obfuscated account id.
var ready = await purchases.PrepareStoreAsync(PaymentProviderIds.GooglePlay, new UnityIapStoreBuyer(store));
if (!ready.success) return; // nothing was set: don't start the purchase
store.PurchaseProduct("gems_500");

// 2. In store.OnPurchasePending:
var redeemed = await purchases.RedeemAsync(PurchaseReceipt.GooglePlay(productId, order.Info.Google.PurchaseToken));
switch (PurchaseReceipt.NextStep(redeemed))
{
    case ReceiptNextStep.Confirm: store.ConfirmPurchase(order); break;
    case ReceiptNextStep.RetryLater: break; // leave it open: redeem it again later
    case ReceiptNextStep.Refused: break;    // refused for good: don't confirm, don't redeem again
}
```

The backend marks the purchase consumed with Google only after it granted it. If anything fails before that, Google keeps the purchase open, refunds it by itself after three days, and the game can redeem it again meanwhile. If the grant landed but telling Google failed, the player keeps what they bought and the backend tells Google again by itself, every 30 minutes for those three days, whether or not the game redeems the purchase again.

### The buyer token

A purchase is bound to the player who made it, so a purchase token can't be handed to another account and redeemed there.

- **What it is**: a token per player, a keyed hash of your project and the player id (never the id itself). For Google Play it is 43 URL-safe characters. It is the same in every scope of the project and different in another project.
- **Where the game gets it**: `GET /api/payments/options` answers it for the signed-in player, as `buyerToken` on the Google Play provider (`PaymentProviderOption.buyerToken`).
- **The call**: `purchases.PrepareStoreAsync(PaymentProviderIds.GooglePlay, store)` reads the options if it has none for this player, then hands the token to the store. PurrServices reads them again by itself when another player signs in.
- **What it calls in Unity IAP**: `UnityIapStoreBuyer` (in PurrServices, compiled only when `com.unity.purchasing` 5.0.0 or later is installed) calls `store.Google.SetObfuscatedAccountId(token)`. Google keeps it on the purchase as `obfuscatedExternalAccountId`. With another store SDK, implement `IStoreBuyerTarget` with its own call.

The backend then refuses:

| Code | When |
| --- | --- |
| `receipt_other_buyer` (400) | the purchase carries another player's token: it was bought for another account. Nothing is granted or consumed, and the purchase stays its buyer's |
| `receipt_buyer_missing` (400) | the purchase carries no token, and you switched on `requireBuyerToken` |

Purchases without a token (from builds made before you set it) are accepted, unless you set the provider's `requireBuyerToken` setting to `"true"` once every build in players' hands sets it (your other settings stay as they are):

```
set_payment_provider  provider: google-play  scope: production  settings: { requireBuyerToken: "true" }
```

**One purchase is redeemed once in your whole project**, across all its scopes: a purchase granted in `staging` is `receipt_used` in `production`. `receipt_other_buyer`, `receipt_buyer_missing` and `receipt_used` are refusals for good: `PurchaseReceipt.NextStep` answers `Refused`, and the game neither confirms the purchase nor redeems it again.

## Testing in the sandbox

1. Upload a build with billing to the **Internal testing** track: Google only sells in apps on a track.
2. Play Console → **Settings → License testing**: add the Google accounts you test with.
3. Install the build from the testing track on a phone signed in with such an account and buy: test cards are offered, nothing is charged, and the order is marked sandbox.

Sandbox purchases never grant in `production`.
