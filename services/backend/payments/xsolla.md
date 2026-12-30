# Xsolla

Players pay on Xsolla's Pay Station, with hundreds of local payment methods. Xsolla is the merchant of record: it sells to the player and handles sales tax and VAT, for a share of each sale.

| | |
| --- | --- |
| You need | an Xsolla Publisher Account with one project |
| Where | web and desktop builds. Not Steam, iOS or Android: those stores require their own payments |
| Per product in Xsolla | nothing: your product's own `prices` are charged |
| Refunds | taken back automatically |
| Tested with a real account | yes, in sandbox mode: pay and grant; refunds tested with a signed notification |

## Setting it up

1. Sign up at [publisher.xsolla.com](https://publisher.xsolla.com/signup) and create a project.
2. Note two numbers. Both are in the address bar once you open the project: `publisher.xsolla.com/<merchant id>/projects/<project id>`.
3. **Company settings → API keys → Create API key** (for all projects). Copy it at once: Xsolla shows it only once.
4. On your project's dashboard, **In-game purchases → Stores → Xsolla** in your test scope (`staging`): enter both numbers and the API key, set **Sandbox mode** to Yes and save. The page then shows the **webhook URL**.
5. In Xsolla, your project → **Project settings → Webhooks**: turn webhooks on, paste the webhook URL, save. Copy the **secret key** shown there into **Webhook secret key** on the dashboard, tick **On** and save.
6. **Test settings** checks the API key and the project.
7. Under **Products**, tick Xsolla for each product.

The project's **"Use external ID"** option (Integration settings → Payments) can stay as it is: either way works.

## Testing in the sandbox

1. Buy a product through Xsolla in your game (or the sample's Store page, started with `-purrScope staging`): it opens Pay Station.
2. Pay with one of [Xsolla's test cards](https://developers.xsolla.com/dev-resources/testing/test-cards/): an expiry date is required, a CVV is not.
3. The order turns `granted` within a few seconds.

Good to know:

- What the order records as paid is what the player paid Xsolla, which can be more than your price: Xsolla adds sales tax where it applies.
- Sandbox payments do not show in the Publisher Account's transaction list, so a sandbox refund cannot be made from there.
- Before a payment Xsolla asks your webhook whether the player exists: if Pay Station shows error 2207, the webhook URL or secret key is not set right.

## Going live

When Xsolla has approved your account, save the same settings in your `production` scope with **Sandbox mode** set to No. Sandbox payments never grant in `production`.

## Selling Xsolla Store items instead

To charge a price you set up in Xsolla's Store, use `{ "sku": "gems_500" }` as the product's Xsolla entry. Xsolla then needs the player's country: pass it at checkout as a `country` field (ISO code such as `US`):

```csharp
await purchases.CheckoutAsync("xsolla", "gems_500", new Dictionary<string, object> { ["country"] = "US" });
```

The item must be enabled and shown in the store. Xsolla refuses the checkout of a hidden item with "Cart is empty", which your game gets as `store_unavailable`.

The game sends this country, so a player who changes it can get another region's price. Set regional prices in Xsolla with that in mind.
