---
description: How selling through Google Play with Unity IAP will work, from the product setup to redeeming a purchase.
---

# Google Play (coming soon)

{% hint style="info" %}
This store can't be switched on yet. It is built, but no real sandbox purchase has been made with it. This page shows how it will work.
{% endhint %}

Players buy with Google Play's own purchase sheet, through Unity IAP. The game sends the purchase token to the backend, which asks Google about it and gives the player the product.

## Set it up

1. In the Play Console, open your app's **Monetize → Products → In-app products** and create the products, for example `gems_500`. Google sets their prices.
2. In the Google Cloud console, turn on the **Google Play Android Developer API**, create a service account and download a JSON key for it.
3. In the Play Console, open **Users and permissions** and invite the service account's email. Allow it to view financial data and to manage orders and subscriptions for your app.
4. On the dashboard, open **In-game purchases** and click **Google Play**. Enter the **Package name**, paste the key file into **Service account key (JSON)** and press **Save**.
5. Press **Test settings**. Google can take a while to apply new permissions.
6. On the **Products** tab, tick Google Play under **Sold through** and enter Google's product id.

## Buy

With Unity IAP 5, prepare the store right before each purchase:

```csharp
var purchases = PurrServices.purchases;
var store = UnityIAPServices.StoreController();

var ready = await purchases.PrepareStoreAsync(
    PaymentProviderIds.GooglePlay, new UnityIapStoreBuyer(store));
if (ready.success)
    store.PurchaseProduct("gems_500");
```

When the purchase comes back in `store.OnPurchasePending`, redeem it before you confirm it:

```csharp
var redeemed = await purchases.RedeemAsync(PurchaseReceipt.GooglePlay(
    productId, order.Info.Google.PurchaseToken));

if (PurchaseReceipt.NextStep(redeemed) == ReceiptNextStep.Confirm)
    store.ConfirmPurchase(order);
```

[Redeem Apple and Google purchases](receipts.md) explains the other answers.

## Test it

1. Upload a build with billing to the **Internal testing** track. Google only sells in apps on a track.
2. In the Play Console, add your testers' Google accounts under **Settings → License testing**.
3. Install the build from the track with such an account and buy something. Google offers test cards, and nothing is charged.

## Good to know

* **A purchase that is never redeemed** is refunded by Google after three days.
* **Refunds on Google Play aren't reported yet.** [Tell the backend](orders.md#refunds) from your server.
