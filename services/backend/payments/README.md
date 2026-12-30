# Payments (coming soon)

{% hint style="info" %}
**Coming soon.** In-game purchases are not live on PurrNet Backend yet, so the dashboard has nothing to set up. These pages show how they will work.
{% endhint %}

Sell things for real money (gems, a starter pack, a membership) and the backend checks the payment with the store and gives the player what they bought, once. Your game needs no server of its own for it.

| Provider | How players pay | Where | Set up in the store |
| --- | --- | --- | --- |
| [Test store](test-store.md) | an Approve / Cancel button | anywhere except `production` | nothing |
| [Stripe](stripe.md) | Stripe's checkout page | web, desktop | nothing per product |
| [Xsolla](xsolla.md) | Xsolla's Pay Station | web, desktop | nothing per product |
| [Steam](steam.md) | the Steam overlay | Steam | nothing per product |
| [Apple App Store](apple.md) (coming soon) | Apple's purchase sheet (Unity IAP) | iOS | one product per product |
| [Google Play](google-play.md) (coming soon) | Google's purchase sheet (Unity IAP) | Android | one product per product |

Stripe, Xsolla and Steam come first. Each has been tried with a real sandbox purchase. Apple and Google Play follow later: they are built, but no real sandbox purchase has gone through them yet.

## Products

A **product** is what money buys. It lives in your item catalog next to your items, with its own prices:

```json
"products": [
  { "id": "gems_500", "title": "500 gems", "grants": { "gems": 500 },
    "prices": { "USD": 499, "EUR": 459 },
    "stores": { "stripe": {}, "xsolla": {}, "steam": {},
                "apple": { "productId": "com.studio.game.gems500" },
                "google-play": { "productId": "gems_500" } } },
  { "id": "starter", "title": "Starter pack", "grants": { "gems": 100, "sword.iron": 1 }, "limit": 1,
    "prices": { "USD": 199 }, "stores": { "stripe": {}, "steam": {} } }
]
```

- `grants`: any items or currencies of your catalog, so money can buy gems, an item directly, or both.
- `prices`: in cents (the smallest unit of each currency). Stripe, Xsolla and Steam charge these, so `{}` under `stores` is all they need.
- Apple and Google set prices in their own consoles: their entry names the product id you created there.
- `limit`: how many times one player may buy it (a starter pack: `1`). Nobody is sent to pay for one past the limit. A checkout still waiting counts too. On Stripe and Xsolla, where the player pays on the store's page and the store tells us later, a waiting checkout keeps counting until the store says it was paid or ended, however long that takes: a payment heard late is still granted. An Xsolla checkout the player left open is never ended by Xsolla, so it keeps its place.

Mark a currency players buy with `"paid": true`. Nothing changes in how it works; your shop can then show what an item priced in it costs in real money. The EU's consumer authorities ask for that when a currency is sold for money (their [key principles on in-game virtual currencies](https://esportslegal.news/wp-content/uploads/2025/03/Key-principles-on-in-game-virtual-currencies.pdf), March 2025).

## Your shop

Ask what you can offer here, and build the shop from the answer: no list to keep by hand.

```csharp
var purchases = PurrServices.purchases;
var options = await purchases.GetOptionsAsync(); // pass PaymentPlatform.Steam in a Steam build

foreach (var provider in options.data.providers)
foreach (var product in provider.products)
    AddButton(product.title, product.PriceIn("USD")?.ToString(), () => Buy(provider.id, product.id));
```

Only providers you switched on that fit the platform are listed. Unity cannot tell a Steam build apart from any other desktop build, so a Steam game passes `PaymentPlatform.Steam` itself.

### A web checkout (Stripe, Xsolla)

```csharp
var started = await purchases.CheckoutAsync("stripe", "gems_500");
Application.OpenURL(started.data.next.url);
var done = await purchases.WaitForOrderAsync(started.data.order.id, TimeSpan.FromMinutes(10));
if (done.data.order.state == PurchaseOrderState.Granted) ShowGems();
```

### Steam, Apple, Google

See each provider's page: Steam goes through the overlay, Apple and Google through Unity IAP, whose receipt you hand to `RedeemAsync`. **Confirm a purchase to Apple or Google only after `RedeemAsync` succeeded**: until then the store keeps it, so nothing is lost if the player closes the game halfway.

For Apple and Google, three calls around every purchase:

1. **Right before buying**, `await purchases.PrepareStoreAsync(provider, new UnityIapStoreBuyer(storeController))`. It hands the store the signed-in player's **buyer token** (from `GET /api/payments/options`, `buyerToken`): Unity IAP 5's `Apple.SetAppAccountToken` or `Google.SetObfuscatedAccountId`. The store keeps it in the purchase, and the backend refuses that purchase for any other account (`receipt_other_buyer`). If it fails, don't buy. `UnityIapStoreBuyer` compiles only when Unity IAP 5 (`com.unity.purchasing` 5.0.0 or later) is installed; PurrServices does not depend on it.
2. **The purchase**, then `RedeemAsync` with its receipt.
3. **`PurchaseReceipt.NextStep(redeemed)`**: `Confirm` (confirm it to the store now), `RetryLater` (leave it; the store hands it back on the next start) or `Refused` (refused for good: neither confirm nor redeem it again).

A purchase without a token, from a build made before you set it, is still accepted until you set the provider's `requireBuyerToken` setting to `"true"` (then 400 `receipt_buyer_missing`). The token is a keyed hash of your project and the player, never the player id.

## Orders

Every purchase is an order the player can list (`ListAsync`):

| State | Means |
| --- | --- |
| `pending` | checkout started, not paid yet (reads `failed` after a day) |
| `granted` | paid, and the player got what it grants |
| `paid` | paid, but it could not be granted right now (for example the player holds the most allowed). It is granted when the player or your server tries again, or you refund it |
| `failed` | cancelled or never paid |
| `refunded` | the store gave the money back; what the player still held of it was taken back, and anything already spent is listed as `owed` |

- **A store's payment grants once**: a receipt sent twice, by anyone, grants nothing more, in any scope of your project (one redeemed in `staging` is `receipt_used` in `production`). That stays true after the account is deleted.
- **Restores never grant twice**: an App Store non-consumable restored on another device is still one purchase (it is keyed on its `originalTransactionId`).
- **Family Sharing**: a purchase shared with the family is not redeemed (`receipt_family_shared`); only the buyer's own grants.
- **Refunds** take back what was granted, as far as the player still has it, never below zero. Stripe chargebacks count once you lose the dispute.
- **Sandbox payments never grant in the `production` scope.** Test in another scope (`staging`, `editor`); see each provider's page for its sandbox.

### A paid order that wasn't granted

When the grant is refused (the player holds the most of an item allowed, the product left the catalog), the order stays `paid` and `grantRefused` on the result says why. Nothing is lost:

- **From the game,** reading the order tries the grant again: `await PurrServices.purchases.GetAsync(orderId)` answers `granted` when it landed, or still `paid` with `grantRefused`. Read it again after the player made room.
- **From your server,** after you made room (raised a stack's cap, put the product back in the catalog), `RetryGrantAsync`:

```csharp
var orders = server.Purchases(playerId);
var retried = await orders.RetryGrantAsync(orderId);
if (retried.success && retried.data.order.state == PurchaseOrderState.Granted) Debug.Log("granted");
```

A `granted` order answers as it is; any other state than `paid` fails with `order_closed`.

### Refunds

A refund made through the store's own notification (Apple, Stripe, Xsolla) needs no call: the order turns `refunded` by itself. For one made elsewhere (in a store's dashboard, or by you to settle a support ticket), record it from your server:

```csharp
await server.Purchases(playerId).RefundAsync(orderId);
```

The order becomes `refunded`, what the player still holds of what it granted is taken back (never below zero), and what was already spent is listed in `owed`. Recording it again answers the order as it is.

### On a game server

`PlayerServerClient.Purchases(playerId)` (secret key) lists a player's orders (`ListAsync`, `GetAsync`), retries a `paid` one (`RetryGrantAsync`) and records a refund made elsewhere (`RefundAsync`).

### The buyer token

`PrepareStoreAsync` handles the buyer token for you. If you call the store yourself, `PurrServices.purchases.GetBuyerToken(provider)` gives the signed-in player's token for that store from the options last read (`GetOptionsAsync`); `null` before they were read, or for a store without one. PurrServices reads the options again by itself whenever another player signs in, so the token is always the current player's.

## Setting a provider up

There is no dashboard page for payments yet: set providers up from your [AI assistant](../ai-assistants.md) (`set_payment_provider`, then `test_payment_provider`), or with the admin key:

```bash
curl -X PUT https://backend.purrnet.dev/api/admin/payments/stripe \
  -H "authorization: Bearer ak_..." -H "x-purr-scope: staging" \
  -d '{"enabled":true,"settings":{"secretKey":"sk_test_..."}}'
```

Secrets are stored encrypted and never shown again. The answer gives the provider's **webhook URL**, for the stores where you paste it yourself. Settings are per scope: set up your sandbox accounts in `staging`, and your live accounts in `production`.
