# Steam

> **Coming soon.** [Payments](README.md) are not live yet. This page shows how they will work.

Players pay in the Steam overlay, in their own Steam currency, with their Steam Wallet or any method Steam offers. Steam sells to the player and handles tax.

| | |
| --- | --- |
| You need | your App ID and a publisher Web API key (the same key as [Steam sign-in](../sign-in/steam.md)) |
| Where | Steam builds |
| Per product on Steam | nothing: your product's own `prices` are charged, in the player's Steam currency |
| Refunds | not taken back automatically yet: record one with your game server (`RefundAsync`) |
| Tested with a real account | Steam's sandbox, 2026-12-09: checkout, overlay approval, payment, grant |

## Setting it up

1. Steamworks → **Users & Permissions → Manage Groups**: copy the group's **publisher** Web API key (a personal key does not work).
2. Save it with your App ID, and `sandbox: "true"` while you test:

   ```
   set_payment_provider  provider: steam  scope: staging  enabled: true
     settings: { appId: "480000", publisherKey: "...", sandbox: "true" }
   ```

3. `test_payment_provider` checks the key and the App ID.
4. Add `"steam": {}` to the `stores` of each product, and give each product a price in every currency your players may have on Steam (`USD`, `EUR`, `GBP`, ...). A player whose currency the product has no price in is refused (`currency_unavailable`) before anything is charged.

## Buying

With Steamworks.NET in your game:

```csharp
// A player who signed in with Steam needs nothing more; anyone else sends a Steam ticket so we know their Steam id.
var fields = signedInWithSteam ? null : PurchaseFields.SteamCheckout(ticketHex); // GetAuthTicketForWebApi("purrnet")
var started = await purchases.CheckoutAsync("steam", "gems_500", fields);
// Steam opens the overlay. When MicroTxnAuthorizationResponse_t arrives:
var done = await purchases.FinishAsync(started.data.order.id, PurchaseFields.SteamFinish(callback.m_bAuthorized == 1));
```

`FinishAsync` asks Steam whether the order was approved and only then takes the money (`FinalizeTxn`): what the client says is never trusted. If the player could not receive the product any more (its `limit`), Steam is never asked to take the money.

## Testing in the sandbox

With `sandbox: "true"` the backend uses Steam's sandbox API: purchases go through the overlay as usual and nobody is charged. Test with Steam accounts in your Steamworks partner group, running your app through Steam. Sandbox purchases never grant in `production`.

A build you start yourself with a `steam_appid.txt` next to it is not started by Steam, so Steam's overlay may not draw in it and the purchase window never appears. In our test the overlay drew in such a build when it ran on OpenGL Core (`-force-glcore`, with OpenGL Core in the Windows graphics APIs), not on Direct3D 11. Starting the game from Steam avoids this.

## Going live

Save the same settings with `sandbox: "false"` in your `production` scope.
