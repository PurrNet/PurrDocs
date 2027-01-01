---
icon: box-open
description: Give players gold, potions, gear and memberships, and let them buy items in your shop.
---

# Inventory & currencies

The inventory keeps what each player has: gold, potions, a sword, a membership. You list your items and their prices on the dashboard. Players buy and use them from the game, and your server gives them as rewards.

## Add your items

On the dashboard, open your project and go to **Inventory**. Pick the scope `staging` to try things out. Then add two entries:

1. On the **Currencies** tab, press **Add currency** and name it `gold`.
2. On the **Items** tab, press **Add item** and name it `potion`. Set **Most one holder may have** to 20 and its **Price** to 50 gold. Set **Who may take it away** to `player`, so that the game can use it up.

An item without a price can't be bought. Only your server can give it.

{% hint style="info" %}
You can't rename an item later, because your code finds it by its name.
{% endhint %}

## Show what a player has

Once the player is [signed in](sign-in/README.md):

```csharp
var mine = await PurrServices.inventory.GetAsync();
if (!mine.success) return;

Debug.Log($"gold: {mine.data.CountOf("gold")}");
foreach (var stack in mine.data.items)
    Debug.Log($"{stack.item} x{stack.count}");
```

`CountOf` gives 0 for an item the player doesn't have.

## Buy an item

Get the catalog, which is the list of your items with their prices. Show it in your shop, then buy the entry the player picked:

```csharp
var catalog = await PurrServices.inventory.GetCatalogAsync();
var potion = catalog.data.Find("potion");

var bought = await PurrServices.inventory.PurchaseAsync(potion, 2);

if (bought.success)
    Debug.Log($"gold left: {bought.data.CountOf("gold")}");
else if (bought.errorCode == PlayerDataErrors.InsufficientItems)
    Debug.Log("Not enough gold");
else if (bought.errorCode == PlayerDataErrors.PriceChanged)
    Debug.Log("The price has changed");
```

The gold is taken and the potions are added together, so a player never pays for nothing. If you changed the price while the shop was open, the player isn't charged the new one: the purchase fails with `price_changed`.

## Use an item

```csharp
await PurrServices.inventory.ConsumeAsync("potion");
```

## Give an item

Only your [game server](game-servers.md) can give items, with the secret key:

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);

await server.Inventory(playerId).GrantAsync("gold", 250);
```

To know which player is connected to your server, check their [server ticket](game-servers.md#check-who-connected) first.

{% hint style="warning" %}
The game can never give itself items, because a player with a modified game could then have anything. Give match rewards, loot and starting gold from your server.
{% endhint %}

## Good to know

* **A player can have one of an item** unless you raise **Most one holder may have**. A currency has no limit.
* **Every player can read the catalog,** with prices and descriptions. Don't put secrets in it. Nobody can see another player's inventory.
* **Let players use up only what they may waste,** like a potion. If using an item earns a reward, do it on your server.
* **Each scope has its own catalog.** Add your items to your live scope too, `production` by default.
* **Removing an item takes it from every player.** The dashboard tells you before it does. See [what else does](inventory/settings.md#changes-that-take-items-away).

## Next

* [Shops, chests and crafting](inventory/shop.md): starter packs, memberships, purchase limits and recipes.
* [Gear with its own stats](inventory/gear.md): a sword with a level and durability.
* [Seasons and battle passes](inventory/seasons.md): rewards players unlock over a season.
* [Trading](inventory/trading.md): let players swap items.
