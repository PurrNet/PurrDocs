# Apple App Store (coming soon)

> **Coming soon.** Built from Apple's documentation and tested against recordings, but no real sandbox purchase has gone through it yet, so the dashboard does not switch it on. The rest of this page is how it will work.

Players buy with Apple's own purchase sheet, through Unity IAP. The game hands us the purchase Apple signed; we check Apple's signature and your app, and grant.

| | |
| --- | --- |
| You need | your app's bundle ID and its Apple ID (a number) |
| Where | iOS |
| Per product in App Store Connect | one in-app purchase (consumable or non-consumable); Apple sets its price |
| Refunds | taken back automatically, once App Store Server Notifications are set up |
| Not supported yet | subscriptions |
| Tested with a real account | not yet |

## Setting it up

1. App Store Connect → your app → **In-App Purchases**: create the products, for example `com.studio.game.gems500`.
2. Save your bundle ID and the app's **Apple ID** (App Store Connect → App Information):

   ```
   set_payment_provider  provider: apple  scope: staging  enabled: true
     settings: { bundleId: "com.studio.game", appAppleId: "1234567890" }
   ```

3. Name Apple's product in each product: `"apple": { "productId": "com.studio.game.gems500" }`.
4. For refunds: App Store Connect → App Information → **App Store Server Notifications**, Version 2, and paste the webhook URL from step 2's answer (the Sandbox URL in your test scope, the Production URL in `production`).

## Buying

Right before each purchase, hand Apple the player's **buyer token**, then buy with Unity IAP 5 as usual. When the purchase comes back, send its signed transaction (StoreKit 2's JWS) before confirming it:

```csharp
var store = UnityIAPServices.StoreController();

// 1. Right before buying: this player's buyer token, as StoreKit's appAccountToken.
var ready = await purchases.PrepareStoreAsync(PaymentProviderIds.Apple, new UnityIapStoreBuyer(store));
if (!ready.success) return; // nothing was set: don't start the purchase
store.PurchaseProduct("com.studio.game.gems500");

// 2. In store.OnPurchasePending:
var redeemed = await purchases.RedeemAsync(PurchaseReceipt.Apple(order.Info.Apple.jwsRepresentation));
switch (PurchaseReceipt.NextStep(redeemed))
{
    case ReceiptNextStep.Confirm: store.ConfirmPurchase(order); break; // only now: until then Apple keeps it for you
    case ReceiptNextStep.RetryLater: break;                            // leave it: Apple hands it back on the next start
    case ReceiptNextStep.Refused: break;                               // refused for good: don't confirm, don't redeem again
}
```

If the game closes before `RedeemAsync` answers, Apple hands the unconfirmed purchase back the next time the game starts, and redeeming it then grants it (once).

### The buyer token

A purchase is bound to the player who made it, so a receipt can't be handed to another account and redeemed there.

- **What it is**: a token per player, a keyed hash of your project and the player id (never the id itself). For Apple it is a lower-case UUID. It is the same in every scope of the project and different in another project.
- **Where the game gets it**: `GET /api/payments/options` answers it for the signed-in player, as `buyerToken` on the Apple provider (`PaymentProviderOption.buyerToken`, or `.appleAppAccountToken` as a `Guid`).
- **The call**: `purchases.PrepareStoreAsync(PaymentProviderIds.Apple, store)` reads the options if it has none for this player, then hands the token to the store. PurrServices reads them again by itself when another player signs in.
- **What it calls in Unity IAP**: `UnityIapStoreBuyer` (in PurrServices, compiled only when `com.unity.purchasing` 5.0.0 or later is installed) calls `store.Apple.SetAppAccountToken(Guid)`. Apple keeps it in the signed transaction as `appAccountToken`. With another store SDK, implement `IStoreBuyerTarget` with its own call.

The backend then refuses:

| Code | When |
| --- | --- |
| `receipt_other_buyer` (400) | the transaction carries another player's token: it was bought for another account. Nothing is granted, and the purchase stays its buyer's |
| `receipt_buyer_missing` (400) | the transaction carries no token, and you switched on `requireBuyerToken` |

Purchases without a token (from builds made before you set it) are accepted, unless you set the provider's `requireBuyerToken` setting to `"true"` once every build in players' hands sets it (your other settings stay as they are):

```
set_payment_provider  provider: apple  scope: production  settings: { requireBuyerToken: "true" }
```

### Family Sharing, restores and scopes

- **A purchase shared through Family Sharing is not redeemed** (400 `receipt_family_shared`): only the buyer's own transaction grants.
- **Restoring a non-consumable never grants twice.** A restore on another device is signed with a new transaction id, so the backend keys a non-consumable on its `originalTransactionId`: however often it is restored, it is one purchase. The same player in the same scope gets their order back; anyone else gets `receipt_used`.
- **One transaction is redeemed once in your whole project**, across all its scopes: a receipt granted in `staging` is `receipt_used` in `production`.

`receipt_other_buyer`, `receipt_buyer_missing`, `receipt_family_shared` and `receipt_used` are refusals for good: `PurchaseReceipt.NextStep` answers `Refused`, and the game neither confirms the purchase nor redeems it again.

## Testing in the sandbox

1. App Store Connect → **Users and Access → Sandbox → Test Accounts**: create a sandbox tester.
2. On the iPhone: **Settings → App Store → Sandbox Account**, sign in with the tester.
3. Run your game from Xcode or TestFlight and buy: nothing is charged, and the order is marked sandbox.

Xcode's local StoreKit testing (a `.storekit` file) does **not** work with the backend: those purchases are signed by Xcode, not Apple, and are refused. Use a sandbox tester.

Sandbox purchases never grant in `production`.
