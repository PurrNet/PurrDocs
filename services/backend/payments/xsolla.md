---
description: Sell your products through Xsolla in web and desktop builds, with local payment methods and taxes handled for you.
---

# Xsolla

Players pay on Xsolla's page in their browser, with hundreds of local payment methods. Xsolla sells to the player for you and handles sales tax and VAT, for a share of each sale. Use it for web and desktop builds. Steam, iOS and Android require their own payments.

## Set it up

1. Sign up at [publisher.xsolla.com](https://publisher.xsolla.com/signup) and create a project.
2. Open the project and note both numbers in the address bar: `publisher.xsolla.com/<merchant id>/projects/<project id>`.
3. Under **Company settings → API keys**, create an API key for all projects. Copy it now, because Xsolla shows it only once.
4. On the dashboard, open **In-game purchases**, choose the scope you test in and click **Xsolla**.
5. Enter the **Merchant ID**, **Project ID** and **API key**, set **Sandbox mode** to **Yes** and press **Save**. You now see a webhook URL.
6. In Xsolla, open your project's **Project settings → Webhooks**, paste the URL, turn webhooks on and save.
7. Copy the secret key from that page into **Webhook secret key** on the dashboard, tick **On** and press **Save**.
8. Press **Test settings**.
9. On the **Products** tab, tick Xsolla under **Sold through** for each product.

You don't create products in Xsolla. The page charges the prices of [your products](products.md).

## Buy

Use the [`Buy` method](README.md#buy) from the Payments page with the store `"xsolla"`.

## Test it

Buy a product in your game and pay with one of [Xsolla's test cards](https://developers.xsolla.com/dev-resources/testing/test-cards/). The order is `granted` a few seconds later.

Sandbox payments don't show up in Xsolla's transaction list, so you can't refund them there.

## Go live

When Xsolla has approved your account, enter the same settings in the `production` scope with **Sandbox mode** set to **No**.

## Good to know

* **Error 2207 on Xsolla's page** means that the webhook URL or the secret key isn't right.
* **The amount in the order** can be higher than your price, because Xsolla adds sales tax where it applies.
* **To charge a price from Xsolla's own store,** enter its SKU in the product. Then pass the player's country when they buy:

```csharp
await PurrServices.purchases.CheckoutAsync("xsolla", "gems_500",
    new Dictionary<string, object> { ["country"] = "US" });
```

## Next

* [Orders & refunds](orders.md): what happens on a refund.
* [Product settings](products.md): prices in several currencies.
