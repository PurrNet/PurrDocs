# Google Play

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

Buy with Unity IAP as usual, then send the product id and purchase token before confirming it:

```csharp
var result = await purchases.RedeemAsync(PurchaseReceipt.GooglePlay(productId, purchaseToken));
if (result.success) storeController.ConfirmPurchase(order);
```

The backend marks the purchase consumed with Google only after it granted it. If anything fails before that, Google keeps the purchase open, refunds it by itself after three days, and the game can redeem it again meanwhile.

## Testing in the sandbox

1. Upload a build with billing to the **Internal testing** track: Google only sells in apps on a track.
2. Play Console → **Settings → License testing**: add the Google accounts you test with.
3. Install the build from the testing track on a phone signed in with such an account and buy: test cards are offered, nothing is charged, and the order is marked sandbox.

Sandbox purchases never grant in `production`.
