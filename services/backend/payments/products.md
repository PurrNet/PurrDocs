---
description: Every field of a product you sell for real money, how to limit purchases, and how to set stores and products up from a script.
---

# Product settings

A product is what a player buys with real money. You edit products on the dashboard, under **In-game purchases → Products**.

| Field | |
| --- | --- |
| **Id** | How your game and the orders name it. It can't change later |
| **Title** | What players see, up to 80 characters |
| **Description** | Shown with the title, up to 200 characters |
| **Grants** | What the player gets: 1 to 10 currencies or items, with an amount each |
| **Prices** | An amount in cents for each currency, such as 499 USD |
| **Purchases per player** | How often one player can buy it. Use 1 for a starter pack |
| **Sold through** | The stores that sell it. Stripe, Xsolla and Steam use the prices above |

A product can't give a timed item, a pack, [gear](../inventory/gear.md) or a battle pass. For a membership, sell a currency and give the membership a price in it.

## Limits per player

A checkout that isn't paid yet counts toward **Purchases per player** too. On Xsolla, a page the player left open keeps counting, because Xsolla never ends it.

## Let the player choose the currency

Stripe and Xsolla pick one of your prices for the player. You can choose it yourself:

```csharp
await PurrServices.purchases.CheckoutAsync(
    "stripe", "gems_500", PurchaseFields.Currency("EUR"));
```

## Mark a currency as paid

Set `paid` on a [currency](../inventory/settings.md) that players buy with real money. Nothing changes in how it works, but your shop can then show what an item is worth in money. The EU's consumer authorities [ask for that](https://esportslegal.news/wp-content/uploads/2025/03/Key-principles-on-in-game-virtual-currencies.pdf).

## From a script

Products are part of the [inventory's JSON](../inventory/settings.md#from-a-script), next to `items`:

```json
"products": [
  { "id": "gems_500", "title": "500 gems",
    "grants": { "gems": 500 },
    "prices": { "USD": 499, "EUR": 459 },
    "stores": { "stripe": {}, "steam": {} } },
  { "id": "starter", "title": "Starter pack",
    "grants": { "gems": 100, "sword.iron": 1 }, "limit": 1,
    "prices": { "USD": 199 },
    "stores": { "stripe": {}, "steam": {} } }
]
```

Set a store up with your admin key:

```bash
curl -X PUT https://backend.purrnet.dev/api/admin/payments/stripe \
  -H "authorization: Bearer ak_..." -H "x-purr-scope: staging" \
  -d '{"enabled":true,"settings":{"secretKey":"sk_test_..."}}'
```

An [AI assistant](../ai-assistants.md) can do it too, with `set_payment_provider` and `test_payment_provider`.

## Good to know

* **A project can have 50 products** in each scope, with prices in up to 40 currencies.
* **Everyone can read your products.** Don't put anything secret in them.
* **Store keys are encrypted** and never shown again.

## Next

* [Payments](README.md): show the shop and buy something.
* [Orders & refunds](orders.md): what happens after the payment.
