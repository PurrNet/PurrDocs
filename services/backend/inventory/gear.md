---
description: Give each sword its own level and durability, change it from your server, and bind it to a player.
---

# Gear with its own stats

Potions are all the same, so a count is enough. For gear, each piece can have its own data, such as a level or a rolled bonus.

## Add the item

On the dashboard, go to **Inventory → Items**, add an item and set **What it is** to **Instanced**. **Data of a new instance** is what each new piece starts with:

```json
{ "level": 1, "durability": 100 }
```

Set **Most one holder may have** as well, up to 500. The default is 1.

## Give a piece

On your [game server](../game-servers.md), give one with the starting data, or pass your own for a drop with rolled stats:

```csharp
await server.Inventory(playerId).GrantAsync("sword.rune");

await server.Inventory(playerId).GrantAsync("sword.rune", 1,
    new SwordStats { level = 5, durability = 80 });
```

```csharp
[Serializable]
public class SwordStats
{
    public int level;
    public int durability;
}
```

Players can also buy it, if it has a price.

## Show the pieces

```csharp
var mine = await PurrServices.inventory.GetAsync();
foreach (var sword in mine.data.InstancesOf("sword.rune"))
{
    var stats = sword.DataAs<SwordStats>();
    Debug.Log($"{sword.id}: level {stats.level}");
}
```

Each piece has an `id`. Use it when you need to name one of them, for example to use it up:

```csharp
await PurrServices.inventory.ConsumeInstancesAsync(
    "sword.rune", new[] { swordId });
```

## Upgrade a piece

Only your server can change the data of a piece:

```csharp
var inventory = server.Inventory(playerId);
var held = await inventory.GetAsync();
var sword = held.data.InstancesOf("sword.rune")[0];

var stats = sword.DataAs<SwordStats>();
stats.level++;

var updated = await inventory.UpdateInstanceAsync(
    sword.id, stats, ifVersion: sword.version);

if (updated.errorCode == PlayerDataErrors.VersionConflict)
    Debug.Log("Changed in the meantime. Read it again and retry");
```

Every change raises `version` by 1. With `ifVersion`, two servers that change the same piece never overwrite each other.

## Bind a piece to its player

A bound piece can't be [traded](trading.md):

```csharp
await server.Inventory(playerId).UpdateInstanceAsync(sword.id, bound: true);
```

## Good to know

* **A player can have 500 pieces** of all such items together, and one call can create or name 25.
* **The data is a JSON object** of up to 4096 bytes.
* **If you change the starting data,** only new pieces get it.
* **You can't use one up by count.** `ConsumeAsync("sword.rune")` fails with `instances_required`.
* **Turning an item into gear, or back, takes it from every player.** Choose before you ship.

## Next

* [Trading](trading.md): let players swap their gear.
* [More about the inventory](details.md): history, characters, limits and errors.
