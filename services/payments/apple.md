# Apple App Store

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

Buy with Unity IAP as usual. When the purchase comes back, send its signed transaction (StoreKit 2's JWS) before confirming it:

```csharp
var result = await purchases.RedeemAsync(PurchaseReceipt.Apple(signedTransaction));
if (result.success) storeController.ConfirmPurchase(order); // only now: until then Apple keeps it for you
```

If the game closes before `RedeemAsync` answers, Apple hands the unconfirmed purchase back the next time the game starts, and redeeming it then grants it (once).

## Testing in the sandbox

1. App Store Connect → **Users and Access → Sandbox → Test Accounts**: create a sandbox tester.
2. On the iPhone: **Settings → App Store → Sandbox Account**, sign in with the tester.
3. Run your game from Xcode or TestFlight and buy: nothing is charged, and the order is marked sandbox.

Xcode's local StoreKit testing (a `.storekit` file) does **not** work with the backend: those purchases are signed by Xcode, not Apple, and are refused. Use a sandbox tester.

Sandbox purchases never grant in `production`.
