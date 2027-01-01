---
description: Sell gems, items and starter packs for real money through Stripe, Xsolla or Steam, without a server of your own.
---

# Payments

Sell gems, items and starter packs for real money. The backend checks each payment with the store and gives the player what they bought, so you don't need a server for it.

| Store | How players pay | Where |
| --- | --- | --- |
| [Test store](test-store.md) | Your own Approve and Cancel buttons | Everywhere but `production` |
| [Stripe](stripe.md) | Stripe's page in the browser | Web and desktop |
| [Xsolla](xsolla.md) | Xsolla's page in the browser | Web and desktop |
| [Steam](steam.md) | The Steam overlay | Steam |
| [Apple App Store](apple.md) | Coming soon | iOS |
| [Google Play](google-play.md) | Coming soon | Android |

## Set up your first product

Start with the test store, which needs no account:

1. On the dashboard, create a currency such as `gems` under **Inventory**. See [Inventory & currencies](../inventory.md).
2. Open **In-game purchases** and choose the [scope](../README.md#scopes) you test in, such as `editor`.
3. Click **Test store**, tick **On** and press **Save**.
4. On the **Products** tab, press **Add product**. Give it the id `gems_500`, a title, 500 `gems` under **Grants** and a price in cents, such as 499 for 4.99 USD.
5. Tick the test store under **Sold through** and press **Save product**.

## Show the shop

Ask the backend what you can sell here. You get each store that is switched on, with its products:

```csharp
var options = await PurrServices.purchases.GetOptionsAsync();
if (!options.success) return;

foreach (var store in options.data.providers)
    foreach (var product in store.products)
        AddButton($"{product.title}: {product.PriceIn("USD")}",
            () => Buy(store.id, product.id));
```

In a Steam build, call `GetOptionsAsync(PaymentPlatform.Steam)`.

## Buy

This covers the test store and the stores that open a web page:

```csharp
public async Task<bool> Buy(string store, string productId)
{
    var purchases = PurrServices.purchases;
    var started = await purchases.CheckoutAsync(store, productId);
    if (!started.success) return false;

    string orderId = started.data.order.id;
    HttpResult<PurchaseOrderResult> done;

    if (started.data.next.isOpenUrl)
    {
        // Stripe and Xsolla: the player pays in the browser
        Application.OpenURL(started.data.next.url);
        done = await purchases.WaitForOrderAsync(
            orderId, TimeSpan.FromMinutes(10));
    }
    else
    {
        // Test store: your own dialog
        bool approve = await AskPlayer();
        done = await purchases.FinishAsync(
            orderId, PurchaseFields.TestFinish(approve));
    }

    return done.success
        && done.data.order.state == PurchaseOrderState.Granted;
}
```

When the order is granted, the gems are in the player's [inventory](../inventory.md).

## Good to know

* **A payment is granted once,** however often it is reported and on whichever account.
* **Test payments never count in `production`.** Set up your sandbox accounts in a test scope and your live accounts in `production`.
* **A player can close the game while paying.** The order is still granted. Read the inventory when the game starts.
* **Only the project's owner** sees **In-game purchases** on the dashboard.

## Next

* [Product settings](products.md): prices, limits per player, currencies and setting it all up from a script.
* [Orders & refunds](orders.md): what each state means and how to handle a refund.
* [Stripe](stripe.md), [Xsolla](xsolla.md) or [Steam](steam.md): take real money.
