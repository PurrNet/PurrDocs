# Test store

> **Coming soon.** [Payments](README.md) are not live yet. This page shows how they will work.

A pretend store: the player presses Approve or Cancel instead of paying. Use it to build and try your shop before you have any store account.

| | |
| --- | --- |
| You need | nothing |
| Where | every platform, in any scope except `production` |
| Payments | always sandbox: never granted in `production` |

## Setting it up

Switch it on in a scope you test in, for example `staging`:

```
set_payment_provider  provider: test  scope: staging  enabled: true
```

and add `"test": {}` to the `stores` of each product it should sell (the product needs `prices`).

## Buying

```csharp
var started = await purchases.CheckoutAsync("test", "gems_500");
// next.type is "test": show your own Approve / Cancel dialog
var done = await purchases.FinishAsync(started.data.order.id, PurchaseFields.TestFinish(approve: true));
```

Approve grants the product once; Cancel leaves the order `failed`. The PurrNet Backend sample's Store page does exactly this.
