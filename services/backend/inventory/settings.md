---
description: Every field of an item and a currency, which changes take items away from players, and how to set the catalog from a script.
---

# Every setting of an item

You set these on the dashboard under **Inventory**, on the **Currencies** and **Items** tabs. The names below are the ones in the JSON.

| Field | | Default |
| --- | --- | --- |
| `name` | 1 to 64 letters, digits, `.`, `_` or `-`, starting with a letter or digit | Required |
| `kind` | `item` or `currency`. Only a currency can be used in a price | `item` |
| `maxStack` | The most one player can have | 1 for an item, no limit for a currency |
| `price` | What it costs, such as `{ "gold": 50 }`, in 1 to 4 currencies. Without one, it can't be bought | None |
| `consume` | Who can use it up: `server`, or `player` for the game too | `server` |
| `description` | A note of up to 200 characters. Players can see it | |
| `listed` | `false`: not in the catalog players read, and nobody can buy it, not even your server | `true` |
| `purchaseLimit` | `{ "count": 1, "per": "ever" }`: how many a player can buy `ever`, `daily`, `weekly` or `monthly`, 1 to 1000 | None |
| `contents` | Makes it a pack that gives other items instead: 1 to 10 of them, with an amount each | None |
| `consumeGrants` | What a player gets for using one up: 1 to 10 items, with an amount each | None |
| `duration` | Makes it timed: how many seconds it lasts, from 60 to 315 360 000 (10 years) | None |
| `instanced` | `true`: each one has its own data. See [Gear](gear.md) | `false` |
| `data` | What each new piece of gear starts with, a JSON object of up to 4096 bytes. Players can see it | `{}` |
| `tradable` | `true`: players can [trade](trading.md) it | `false` |
| `entity` | Keep it for each [entity](../entities.md) of this type, such as `characters`, instead of each player | Each player |
| `paid` | Only for a currency. `true`: players buy it with real money, so your shop should show what a price in it is worth in money | `false` |

Some of them don't go together:

* A currency can't be timed, a pack or gear.
* A timed item or a pack can't have `consumeGrants`, or a `maxStack` above 1.
* A pack or a chest can give up to 25 pieces of gear.

If you lower `maxStack`, players keep what they have over it, but can't get more.

## Changes that take items away

These delete the item from every player, along with its purchase counts:

* Removing the item.
* Changing its `entity`.
* Turning it into a timed item, a pack or gear, or back.

The dashboard names the items and asks you to confirm. Every other change leaves players' items alone. The **Danger zone** at the bottom of the page removes the whole catalog and everything players have.

## From a script

The catalog is one JSON document:

```json
{ "version": 1, "items": [
  { "name": "gold", "kind": "currency" },
  { "name": "gems", "kind": "currency", "maxStack": 100000 },
  { "name": "potion", "maxStack": 20, "price": { "gold": 50 },
    "consume": "player" },
  { "name": "membership", "duration": 2592000, "price": { "gems": 500 } },
  { "name": "starter.pack", "price": { "gems": 100 },
    "contents": { "gold": 1000, "potion": 5 },
    "purchaseLimit": { "count": 1, "per": "ever" } },
  { "name": "chest", "maxStack": 10, "consume": "player",
    "consumeGrants": { "gold": 250 } },
  { "name": "sword.rune", "instanced": true, "maxStack": 10,
    "price": { "gems": 50 }, "data": { "level": 1, "durability": 100 } }
] }
```

The dashboard shows yours under **Catalog as JSON**, and `/api/schema/items` has the format. In an editor script, `BackendAdminClient` reads and replaces it with your admin key:

| Call | HTTP, under `/api/admin/items` | |
| --- | --- | --- |
| `GetItemCatalogAsync` | `GET` | Read the catalog |
| `SetItemCatalogAsync` | `PUT` | Replace it. An item you leave out is removed |
| `CheckItemCatalogAsync` | `POST …/check` | Find mistakes, and which items players would lose, without saving |
| `GetItemPlayerViewAsync` | `GET …/player-view` | What players can read, and what is left out |
| `ResetItemCatalogAsync` | `DELETE` | Remove everything |

Call `CheckItemCatalogAsync` before you replace a live catalog, because `SetItemCatalogAsync` doesn't ask you to confirm. Every change is in the project's **Change history**.

## Next

* [Shops, chests and crafting](shop.md): what to use these for.
* [More about seasons and passes](season-details.md): battle passes in the catalog.
* [Every trading setting](trading-settings.md): the `trading` part of the catalog.
