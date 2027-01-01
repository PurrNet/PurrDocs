---
description: Try your shop before you have a store account, with a pretend store where the player presses Approve or Cancel.
---

# Test store

A pretend store: the player presses Approve or Cancel instead of paying. Use it to build your shop before you have an account with a real store. It works on every platform and in every [scope](../README.md#scopes) but `production`.

## Set it up

1. On the dashboard, open **In-game purchases** and choose the scope you test in.
2. Click **Test store**, tick **On** and press **Save**.
3. On the **Products** tab, tick the test store under **Sold through** for each product.

## Buy

Show your own Approve and Cancel buttons, then finish the order with the answer:

```csharp
var purchases = PurrServices.purchases;

var started = await purchases.CheckoutAsync("test", "gems_500");
if (!started.success) return;

bool approve = await AskPlayer();
var done = await purchases.FinishAsync(
    started.data.order.id, PurchaseFields.TestFinish(approve));
```

Approve gives the player the product. Cancel ends the order as `failed`.

## Next

* [Payments](README.md): the shop and the code for every store.
* [Stripe](stripe.md): take real money in web and desktop builds.
