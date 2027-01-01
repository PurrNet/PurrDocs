---
description: Sell your products in the Steam overlay, with the player's Steam Wallet and in their own currency.
---

# Steam

Players pay in the Steam overlay, in their own currency, with their Steam Wallet or any method Steam offers. Steam sells to the player for you and handles taxes.

## Set it up

1. In Steamworks, open **Users & Permissions → Manage Groups** and copy the group's publisher Web API key. A personal key doesn't work. It is the same key as for [Steam sign-in](../sign-in/steam.md).
2. On the dashboard, open **In-game purchases**, choose the scope you test in and click **Steam**.
3. Enter the **App ID** and the **Publisher Web API key**, set **Sandbox** to **Yes**, tick **On** and press **Save**.
4. Press **Test settings**.
5. On the **Products** tab, tick Steam under **Sold through** for each product.

Give each product a price in every currency your players may use on Steam, such as USD, EUR and GBP. Without one for the player's currency, the purchase is refused with `currency_unavailable`.

## Buy

With Steamworks.NET in your game, start the checkout and finish it when Steam says what the player chose:

```csharp
private Callback<MicroTxnAuthorizationResponse_t> _answered;
private string _orderId;

private void Start() => _answered =
    Callback<MicroTxnAuthorizationResponse_t>.Create(OnAnswered);

public async Task Buy(string productId)
{
    var started = await PurrServices.purchases.CheckoutAsync(
        "steam", productId);
    if (started.success)
        _orderId = started.data.order.id;   // Steam opens the overlay
}

private async void OnAnswered(MicroTxnAuthorizationResponse_t answer)
{
    var done = await PurrServices.purchases.FinishAsync(_orderId,
        PurchaseFields.SteamFinish(answer.m_bAuthorized == 1));

    if (done.success
        && done.data.order.state == PurchaseOrderState.Granted)
        Debug.Log("Thank you!");
}
```

The backend asks Steam whether the player really approved it, and only then takes the money.

This works for players who [signed in with Steam](../sign-in/steam.md). For anyone else, pass `PurchaseFields.SteamCheckout(ticketHex)` to `CheckoutAsync`, with a ticket from `GetAuthTicketForWebApi("purrnet")`.

## Test it

With **Sandbox** on, purchases use the overlay as usual and nobody is charged. Use Steam accounts from your Steamworks partner group and start the game from Steam. In a build you start yourself with a `steam_appid.txt`, the overlay may not show.

## Go live

Enter the same settings in the `production` scope with **Sandbox** set to **No**.

## Good to know

* **Refunds on Steam aren't reported.** When Steam refunds a player, [tell the backend](orders.md#refunds) from your server.

## Next

* [Orders & refunds](orders.md): what each order state means.
* [Product settings](products.md): prices in several currencies.
