---
description: Sell starter packs and memberships, limit how often something can be bought, open chests and craft items.
---

# Shops, chests and crafting

You set all of these on the dashboard, in the form of an item under **Inventory → Items**.

## Sell a starter pack

Set **What it is** to **Bundle** and fill in **Bundle contents**, for example 1000 gold and 5 potions. A player who buys or gets the pack receives the contents. The pack itself is never in their inventory.

## Limit how often something can be bought

Turn on **Purchase limit** and pick how many, and per what: `ever`, `daily`, `weekly` or `monthly`. One starter pack per player is 1 per `ever`.

```csharp
var bought = await PurrServices.inventory.PurchaseAsync("starter.pack");
if (bought.errorCode == PlayerDataErrors.PurchaseLimit)
    Debug.Log($"Only {bought.errorDetail.limit} {bought.errorDetail.per}");
```

Periods start at 00:00 UTC, and a week starts on Monday. What your server gives doesn't count, but what it buys for a player does.

## Sell a membership or a boost

Set **What it is** to **Timed** and choose how long it lasts. Buying it again while it runs adds more time.

```csharp
var mine = await PurrServices.inventory.GetAsync();
foreach (var stack in mine.data.items)
{
    if (stack.isTimed && stack.active)
        Debug.Log($"{stack.item} until {stack.expiresAt}");
}
```

A timed item can't be used up. It ends when its time is over, or when your server ends it, for example after a refund:

```csharp
await server.Inventory(playerId).RevokeAsync("membership");
```

## Open a chest

Fill in **Consuming one grants** on the chest, for example 250 gold, and set **Who may take it away** to `player`. When the player uses up a chest, they get the gold in the same step.

```csharp
await PurrServices.inventory.ConsumeAsync("chest");
```

For a random reward, let your server open the chest and choose what is inside, as in crafting below.

## Craft an item

`UpdateAsync` makes up to 25 changes together. Either all of them happen or none. On your server:

```csharp
var result = await server.Inventory(playerId).UpdateAsync(new[]
{
    InventoryOperation.Consume("wood", 5),
    InventoryOperation.Consume("iron", 2),
    InventoryOperation.Grant("axe", 1),
});

if (result.errorCode == PlayerDataErrors.InsufficientItems)
    Debug.Log($"Not enough {result.errorDetail.item}");
```

An item can be in the list only once. The game can also call `UpdateAsync`, but only to buy items and use them up.

For a recipe without server code, make `wood` and `iron` currencies and give the axe a price in them. Players then craft it with `PurchaseAsync`. A price can have up to 4 currencies.

## Take an item out of the shop

Turn off **Listed**. Nobody can buy the item, and it is no longer in the catalog players read. Players who have it keep it, and your server can still give it. To show such an item, use `stack.definition`, which has its description and settings.

## Sell for real money

See [Payments](../payments/README.md). A product there gives items and currencies from this catalog.

## Good to know

* **Buy by name** with `PurchaseAsync("potion", 2)` to pay whatever the price is now. Pass a catalog entry to pay only the price you showed.
* **Items in a pack or chest keep their own rules.** If the player can't have more of one, the whole purchase fails with `stack_limit`.
* **Prices are paid by whoever gets the item.** An item kept for each character is paid with a currency kept for each character. See [the inventory of a character](details.md#the-inventory-of-a-character).

## Next

* [Every setting of an item](settings.md): all fields, and setting up the catalog from a script.
* [Gear with its own stats](gear.md): a sword with a level and durability.
* [More about the inventory](details.md): history, characters, limits and errors.
