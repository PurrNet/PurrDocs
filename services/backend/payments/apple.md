---
description: How selling through Apple's App Store with Unity IAP will work, from the product setup to redeeming a purchase.
---

# Apple App Store (coming soon)

{% hint style="info" %}
This store can't be switched on yet. It is built, but no real sandbox purchase has been made with it. This page shows how it will work.
{% endhint %}

Players buy with Apple's own purchase sheet, through Unity IAP. The game sends the signed purchase to the backend, which checks it and gives the player the product.

## Set it up

1. In App Store Connect, open your app's **In-App Purchases** and create the products, for example `com.studio.game.gems500`. Apple sets their prices.
2. On the dashboard, open **In-game purchases** and click **Apple**. Enter the **Bundle ID** and the **Apple ID of the app**, a number from **App Information**, and press **Save**. You now see a webhook URL.
3. On the **Products** tab, tick Apple under **Sold through** and enter Apple's product id.
4. For refunds, open **App Information → App Store Server Notifications** in App Store Connect. Choose Version 2 and paste the webhook URL.

## Buy

With Unity IAP 5, prepare the store right before each purchase:

```csharp
var purchases = PurrServices.purchases;
var store = UnityIAPServices.StoreController();

var ready = await purchases.PrepareStoreAsync(
    PaymentProviderIds.Apple, new UnityIapStoreBuyer(store));
if (ready.success)
    store.PurchaseProduct("com.studio.game.gems500");
```

When the purchase comes back in `store.OnPurchasePending`, redeem it before you confirm it:

```csharp
var redeemed = await purchases.RedeemAsync(
    PurchaseReceipt.Apple(order.Info.Apple.jwsRepresentation));

if (PurchaseReceipt.NextStep(redeemed) == ReceiptNextStep.Confirm)
    store.ConfirmPurchase(order);
```

[Redeem Apple and Google purchases](receipts.md) explains the other answers.

## Test it

1. In App Store Connect, create a sandbox tester under **Users and Access → Sandbox → Test Accounts**.
2. On the iPhone, sign in with it under **Settings → App Store → Sandbox Account**.
3. Run the game from Xcode or TestFlight and buy something. Nothing is charged.

Xcode's local StoreKit testing (a `.storekit` file) doesn't work, because Xcode signs those purchases instead of Apple.

## Good to know

* **Subscriptions aren't supported yet.** You can sell consumables and non-consumables.
* **Restoring a purchase on another device** never gives the product a second time.
* **A purchase shared through Family Sharing** only counts for the player who bought it.
