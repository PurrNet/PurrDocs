---
description: Read the history of an inventory, give characters their own items, and look up every limit and error.
---

# More about the inventory

## History

Every change is written down: what a player got or lost, when, and who did it.

```csharp
var page = await PurrServices.inventory.GetHistoryAsync(limit: 20);
foreach (var entry in page.data.entries)
    Debug.Log($"{entry.at} {entry.op} {entry.item} {entry.delta:+#;-#;0}");
```

The newest entry comes first. For the next page, pass `before: page.data.next`. It is null on the last page. A page has up to 100 entries.

A player can read their own history. Your server can read anyone's, with `server.Inventory(playerId).GetHistoryAsync()`. The newest 1000 entries are kept, for up to 365 days.

| Field | |
| --- | --- |
| `actor` | `player`, `server` or `admin` |
| `op` | What happened, see below |
| `item`, `instance` | The item, and the piece if it is [gear](gear.md) |
| `delta` | How many were added or taken. For a timed item, seconds |
| `count`, `expiresAt` | What the player had after it |
| `ref` | What it belongs to, see below |

| `op` | | `ref` |
| --- | --- | --- |
| `grant`, `purchase`, `consume`, `revoke` | Given, bought, used up, or ended | |
| `pay` | The price of a purchase | What was bought |
| `bundle` | Came out of a pack | The pack |
| `use` | Came out of an item that was used up | That item |
| `update` | The data of a piece of gear changed, or it was bound | |
| `claim` | A battle pass reward | The season |
| `trade_out`, `trade_in` | Given and received in a trade | The trade's id |
| `removed` | Deleted by a change to the catalog | |

To count purchases across all players, send `inventory.changed` to [Analytics](../analytics.md).

## The inventory of a character

Set the `entity` of an item to a type such as `characters`, and each [character](../entities.md) has its own. The calls are the same:

```csharp
var hero = PurrServices.entities.Entity("characters", characterId);
await hero.inventory.PurchaseAsync("sword.iron");
```

On your server, use `server.EntityInventory(playerId, "characters", characterId)`.

Such an item is paid for with a currency that is also kept for each character. A `purchaseLimit` counts for each character too, so a new character can buy a starter pack again. Keep the item for each player to stop that.

## Give items before a player's first visit

Your server can give items to any player id, even if the player has never signed in.

## What a deleted account takes with it

[Deleting an account](../accounts.md) deletes its items, history, purchase counts, battle pass claims and trades. A data export has all of them. Deleting a character deletes its inventory.

## Limits

| | |
| --- | --- |
| Items and currencies in a catalog | 200 |
| Changes in one call | 25, and each counts as one request |
| Pieces of gear one player can have | 500 |
| Pieces of gear created or named in one call | 25 |
| Data of a piece of gear | 4096 bytes |
| A timed item | Can run up to 10 years from now |
| Requests | See [requests per minute](../limits-and-errors.md#requests-per-minute) |

## Errors

Check `errorCode` against the constants in `PlayerDataErrors`. `errorDetail` has more, such as the `item`, and the `index` of the change that failed.

| `code` | Status | |
| --- | --- | --- |
| `insufficient_items` | 409 | The player doesn't have enough of `item`, or can't pay for it |
| `price_changed` | 409 | The price isn't what you sent. `price` has the one now |
| `purchase_limit` | 409 | Bought as often as allowed. See `limit` and `per` |
| `stack_limit` | 409 | The player would have more than `maxStack` |
| `not_for_sale` | 400 | The item has no price |
| `not_listed` | 400 | The item isn't sold any more (`listed` is `false`) |
| `server_only` | 403 | Only your server can do this |
| `unknown_item` | 404 | The catalog has no such item, or it is kept for a type of entity players can't use |
| `item_wrong_entity` | 400 | The item is kept for each character and you used the player's inventory, or the other way round |
| `item_held` | 409 | The player got it in a trade, and it is still on hold |
| `not_consumable` | 400 | A timed item or a pack can't be used up |
| `not_timed` | 400 | Only a timed item can be revoked |
| `duration_limit` | 409 | A timed item would run for more than 10 years |
| `invalid_item_name`, `duplicate_item`, `invalid_amount` | 400 | A wrong name, an item twice in one call, or an amount below 1 |
| `item_out_of_range` | 400 | A total would go past 2^53 - 1 |
| `definitions_changed` | 409 | The catalog changed at the same moment. Nothing happened, so send it again |
| `invalid_cursor` | 400 | The `before` of a history page belongs to another player |
| `invalid_items` | 400 | The catalog you saved has mistakes. `problems` lists them |

For [gear](gear.md):

| `code` | Status | |
| --- | --- | --- |
| `not_found` | 404 | The player doesn't have a piece with this id |
| `version_conflict` | 409 | The piece has changed since you read it. `version` has the one now |
| `instances_required` | 400 | Use gear up by its id, not by count |
| `not_instanced` | 400 | You sent an id or data for an item that isn't gear |
| `instance_limit` | 409 | The player would have more than 500 pieces |
| `invalid_instance`, `duplicate_instance`, `too_many_instances` | 400 | A wrong id, one id twice, or more than 25 in one call |
| `invalid_instance_data` | 400 | Not a JSON object of up to 4096 bytes |

[Battle passes](season-details.md#errors-of-a-claim) and [trades](trading-settings.md#errors) have their own errors. The ones every service shares are on [Limits & errors](../limits-and-errors.md).

## Next

* [Shops, chests and crafting](shop.md): packs, memberships, limits and recipes.
* [Every setting of an item](settings.md): all fields of the catalog.
