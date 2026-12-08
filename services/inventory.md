---
icon: box-open
---

# Inventory & currencies

Items and currencies players hold: gold and gems, potions, a sword with its own stats, a membership that runs out, a starter pack. You declare them once in a **catalog**; each player (and each [entity](entities.md), such as a character) then holds **stacks**: an item and a count. A currency is an item with a balance, so a purchase (less gold, one more potion) is one atomic step.

The same catalog drives **seasons and battle passes** and **trades** between players, further down this page.

{% hint style="info" %}
**The client asks, the server decides.** A player's game may buy what has a price and consume what you allow it to. It never grants: loot, match rewards, starting gold and anything bought with real money are given by your [game server](game-servers.md) with the secret key. A modified client can send anything, so nothing a client sends ever adds an item.
{% endhint %}

| | |
| --- | --- |
| Items and currencies per catalog | **200** |
| Operations in one change | **25**, each item once; each counts as one request of the rate limit |
| Instances one holder may have | **500**, of all items together |
| Instance data | a JSON object of at most **4096 bytes** |
| History kept per holder | the newest **1000** entries, **365 days** at most |
| Battle passes | **20** per catalog, **100** tiers each |
| Requests | **120 per player per minute**, **1200** per minute for your game server |

## On the dashboard

Your project → **Backend** → **Inventory**. Enter the scope and press **Open**: start with `staging`, so what you try never touches live players, and set up your live scope (`production` by default) the same way when you are ready. Each [scope](README.md#scopes) has its own catalog. Only the project's owner sees and changes it.

The page has a tab per kind of entry:

| Tab | |
| --- | --- |
| **Currencies** | gold, gems: what prices are paid in |
| **Items** | everything else; **What it is** picks an **Item** (held in stacks, like a potion), **Timed** (active for a while, like a membership), **Bundle** (gives other items, like a starter pack) or **Instanced** (each one has its own data, like gear) |
| **Battle passes** | one per season, see [Seasons & battle passes](#seasons-and-battle-passes) |
| **Products** | what real money buys, see [Payments](payments/README.md) |
| **Trading** | whether and how players trade, see [Trading](#trading) |
| **Player view** | exactly what players read of the catalog, and each item left out with why |

Press **Add currency** or **Add item**, fill in the form and save. An item's form is grouped as **What it is**, **Shop** (price, purchase limit, listed) and **Holding and use** (entity, who consumes it, what consuming it grants, tradable). Pick the name with care: it is how your game refers to the item, so it cannot change once saved.

Before anything is stored, the backend checks the change. If saving it would delete stacks players hold (see [Changes that delete stacks](#changes-that-delete-stacks)), the page says which and asks you to confirm. **Catalog as JSON** shows the whole catalog as your own tooling reads it, and the **Danger zone** removes the whole catalog of the scope, every stack included, once you type the scope's name.

{% hint style="warning" %}
**The catalog is public.** Every signed-in player of your game reads it, prices, descriptions and instance `data` included: a shop needs them. Put nothing secret in it. Players' inventories are not public: other players never see one.
{% endhint %}

### From your own tooling

The same catalog with the **admin key**, from an editor script or a deploy step (`BackendAdminClient` is in the editor assembly): `GetItemCatalogAsync`, `SetItemCatalogAsync`, `CheckItemCatalogAsync` (judges a catalog as saving it would and names the items whose stacks it would delete, storing nothing), `ResetItemCatalogAsync` and `GetItemPlayerViewAsync`. Over HTTP: `GET`, `PUT`, `DELETE /api/admin/items`, `POST /api/admin/items/check` and `GET /api/admin/items/player-view`. The format is published at `/api/schema/items`, every field with what it does. Catalog changes are in the project's change history.

```json
{ "version": 1, "items": [
  { "name": "gold", "kind": "currency" },
  { "name": "gems", "kind": "currency", "maxStack": 100000 },
  { "name": "potion", "maxStack": 20, "price": { "gold": 50 }, "consume": "player" },
  { "name": "sword.iron", "price": { "char.gold": 300 }, "entity": "characters" },
  { "name": "membership", "duration": 2592000, "price": { "gems": 500 } },
  { "name": "starter.pack", "price": { "gems": 100 }, "contents": { "gold": 1000, "potion": 5 }, "purchaseLimit": { "count": 1, "per": "ever" } },
  { "name": "chest", "maxStack": 10, "consumeGrants": { "gold": 250 }, "consume": "player" },
  { "name": "sword.rune", "instanced": true, "maxStack": 10, "price": { "gems": 50 }, "data": { "level": 1, "durability": 100 } }
] }
```

## The catalog

| Field | | Default |
| --- | --- | --- |
| `name` | how your game refers to it: 1 to 64 characters, letters, digits, `.` `_` `-`, starting with a letter or digit; each once | required |
| `kind` | `item` or `currency`; only a currency can be named in a price | `item` |
| `maxStack` | the most of it one holder may have, from 1 to 2^53 - 1 | `1` for an item, 2^53 - 1 for a currency |
| `price` | `{ currency: amount }`: 1 to 4 currencies, amounts from 1 to 2^53 - 1. Given: it can be bought at that price. Left out: it is only ever granted | none |
| `consume` | who may take it away: `server` (your game server only) or `player` (the player's own game too) | `server` |
| `entity` | an entity type your [access policy](access-policy.md) declares (`"characters"`): kept per entity of that type instead of per player | per player |
| `description` | a note, at most 200 characters; every player sees it | |
| `duration` | a [timed item](#timed-items): seconds, 60 to 315 360 000 (ten years) | none |
| `contents` | a [bundle](#bundles): `{ item: amount }`, 1 to 10 items | none |
| `consumeGrants` | what consuming one gives, in the same step (a chest): `{ item: amount }`, by the same rules as `contents` | none |
| `purchaseLimit` | `{ count: 1-1000, per: "ever" \| "daily" \| "weekly" \| "monthly" }`: how many one holder may buy per UTC period. Only on an item with a `price` | none |
| `instanced` | `true`: an [instanced item](#instanced-items), each unit with its own id and data | `false` |
| `data` | the JSON object a new instance starts with, at most 4096 bytes. Only on an instanced item; every player sees it | `{}` |
| `tradable` | `true`: players may [trade](#trading) it | `false` |
| `listed` | `false`: left out of the catalog players read, and bought by nobody, your server included | `true` |

- **A price is paid by the same holder**, in currencies kept at the same level as the item: an item kept per character is paid with a currency kept per character (`char.gold` above).
- **`listed: false`** is for an item retired from the shop, or one that is only ever granted or found. It is still held, granted, consumed and traded, and given by a listed bundle or a battle pass; a purchase of it is refused with 400 `not_listed`. Its holders still see it: its stack carries the item's `definition`, so your game can show what it is.
- **`purchaseLimit`** counts per holder and per UTC period (a day, an ISO week from Monday, a calendar month, or `ever`), in the same atomic step as the purchase, so two purchases at once never pass the limit together. A purchase past it is 409 `purchase_limit` with `limit` and `per`. Only purchases count, your server's included; your server's grants never do. For an item kept per entity, `per: "ever"` is once per entity, so a new character may buy it again: make the item per player to limit it per account.
- **A lowered `maxStack` cuts nothing** already held; it holds from the next change that adds to the stack.

### Timed items

A membership or a boost: an item with a `duration`. A holder has it once, with an end time (`expiresAt` on the stack, and `active` while it runs).

- A grant or purchase of `amount` **extends** it by `amount` x `duration`, from when it runs out, or from now when it is not active. More than ten years ahead of now is refused with 409 `duration_limit`.
- It is **never consumed** (400 `not_consumable`): it runs out, or your server revokes it (a refund) with `RevokeAsync`.
- One that ran out reads as not held everywhere your game reads it.
- Not on a currency or a bundle, and no `maxStack` (other than 1) or `consumeGrants`.

### Bundles

A starter pack: an item with `contents`. Granting or buying one adds its contents (times the amount) instead of itself, and pays its price once per bundle. A bundle is never held, so it is never consumed. Its contents keep their own rules: caps apply, timed items extend. Not on a currency; no `maxStack` (other than 1) or `consumeGrants`.

### Instanced items

Gear with its own stats: an item with `instanced: true`. Each unit held is an **instance** with its own `id` (`ins_` and 22 characters), `data` (a JSON object), `version` (from 1), `bound` and `createdAt`, listed under its stack, oldest first. The stack's `count` is how many instances there are, so `maxStack` (at most 500) bounds them.

- A grant or purchase creates one instance per unit, each with the catalog's `data`. Your server may grant instances with data of its own (a drop with rolled stats).
- An instance is **consumed by id**, never by amount (400 `instances_required`).
- Only your server changes an instance: its data, and `bound` (a bound instance is never traded, whatever its item says: soulbound gear). Every change adds 1 to its `version`. See [Changing an instance](#changing-an-instance).
- An id is only ever looked up under the caller's own holder: another player's id, one of another item or one nobody has all answer 404 `not_found`, the same answer, and nothing changes.
- At most 25 instances named or created in one change, and 500 per holder, of all items together (409 `instance_limit`).
- Changing an item's `data` in the catalog changes only instances created after.
- Not on a currency, a timed item or a bundle; a bundle's `contents` or an item's `consumeGrants` give at most 25 of it.

### Kept per entity

An item with `entity` is kept per [entity](entities.md) of that type: a character's sword, paid from the character's gold. It lives in the entity's inventory, never the player's. A change naming an item of the other level is refused with 400 `item_wrong_entity`. An item kept per a type closed to players, or not declared, does not exist for players: their catalog leaves it out, and a change naming it is 404 `unknown_item`.

### Changes that delete stacks

**Removing an item, changing its `entity`, or making it timed or not, a bundle or not, or instanced or not, deletes every stack held of it**, for every player and entity, at once, with its purchase counts and instances. The dashboard (and `CheckItemCatalogAsync`) names those items before you confirm. Any other change (a price, `maxStack`, `consume`, the description, a duration's length, `contents`, `consumeGrants`, `purchaseLimit`) keeps the stacks.

## In the game

`PurrServices.instance.inventory` is the signed-in player's inventory and the project's catalog. Sign in first: the same session is used.

```csharp
var inventory = PurrServices.instance.inventory;

var catalog = await inventory.GetCatalogAsync();   // every item players may see, prices included
var mine = await inventory.GetAsync();             // every stack the player has

if (mine.success)
{
    Debug.Log($"gold: {mine.data.CountOf("gold")}");
    foreach (var stack in mine.data.items)
        Debug.Log($"{stack.item} x{stack.count}{(stack.isTimed ? $" until {stack.expiresAt}" : "")}");
}
```

An item held 0 times has no stack: `CountOf` answers 0 for it. Every call returns an `HttpResult<T>`: check `success`, and switch on `errorCode` (constants in `PlayerDataErrors`), never on the `error` text.

### Buying at the price shown

Pass the catalog entry your shop showed: the purchase then carries the price the player saw, and if the catalog's price changed since, nothing is bought.

```csharp
ItemDefinition potion = catalog.data.Find("potion");
var bought = await inventory.PurchaseAsync(potion, amount: 2);

if (bought.success)
    Debug.Log($"potions: {bought.data.CountOf("potion")}, gold left: {bought.data.CountOf("gold")}");
else if (bought.errorCode == PlayerDataErrors.PriceChanged)
    ShowNewPrice(bought.errorDetail.price);          // the catalog's current price for one
else if (bought.errorCode == PlayerDataErrors.InsufficientItems)
    ShowNotEnough(bought.errorDetail.item);          // the currency the player is short of
else if (bought.errorCode == PlayerDataErrors.PurchaseLimit)
    ShowSoldOut(bought.errorDetail.limit, bought.errorDetail.per);
```

- The item and the price leave the same holder in one step: **two purchases at once never spend the same gold**.
- The answer holds every stack the purchase touched after it, the currency paid included.
- `PurchaseAsync("potion", 2)` buys by name at whatever the catalog says when it lands; `PurchaseAsync("potion", 2, expectedPrice)` checks a price of your own. `PurchaseAsync(item)` throws an `ArgumentException` for an item with no price, before anything is sent.
- An item with no price is 400 `not_for_sale`; an unlisted one, 400 `not_listed`.

For items sold for **real money**, see [Payments](payments/README.md): a store's purchase is verified on the server, then granted.

### Using items up

```csharp
await inventory.ConsumeAsync("potion");                                  // only items with consume: "player"
await inventory.ConsumeInstancesAsync("sword.rune", new[] { instanceId }); // an instanced one, by id
```

A player's game consumes only items defined with `consume: "player"`; any other is 403 `server_only`. Consuming more than held is 409 `insufficient_items`. Let players consume only what it does not matter if they waste: a potion, yes; a key that opens a reward chest, no (let your server consume it and grant the reward).

### Several changes as one

`UpdateAsync` takes 1 to 25 `InventoryOperation`s (`Purchase`, `Consume`, `ConsumeInstances`, and for your server `Grant`, `Revoke` and `Update`), each item once. They are applied in order against running totals, then judged as a whole: all or none. Gold granted earlier in a request pays a purchase later in it. A refusal names the operation in `errorDetail.index` and the item in `errorDetail.item`.

```csharp
var result = await inventory.UpdateAsync(new[]
{
    InventoryOperation.Purchase("potion", 1),
    InventoryOperation.Consume("chest", 1),
});
```

### An entity's inventory

A character's items are its own inventory, with the same calls:

```csharp
var hero = PurrServices.instance.entities.Entity("characters", characterId);
await hero.inventory.PurchaseAsync("sword.iron");   // paid from the character's own char.gold
```

## On your game server

Your [game server](game-servers.md) reaches any player's inventory with the secret key, and only it grants, revokes and changes instances.

First, make sure who connected. A player's game asks for a one-time [server ticket](game-servers.md#knowing-who-connected-server-tickets) and sends it to your server with its player id; your server checks it before it gives anything:

```csharp
// On the server only. The key comes from the server's environment.
var server = new PlayerServerClient(
    PurrServicesSettings.backendUrl,
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.instance.environmentScope);

var check = await server.VerifyTicketAsync(claimedPlayerId, receivedTicket);
if (!check.success || !check.data.valid) { Kick(); return; }   // PlayerDataErrors.TicketRejected

IServerInventoryClient inventory = server.Inventory(check.data.playerId);
```

### Granting and consuming

```csharp
await inventory.GrantAsync("gold", 250);                                        // a match reward
await inventory.GrantAsync("sword.rune", 1, new { level = 5, durability = 80 }); // an instance with rolled stats
await inventory.ConsumeAsync("chest");                                          // any item, whatever its consume
await inventory.RevokeAsync("membership");                                      // end a timed item now (a refund)

// The reward of opening a chest, as one step: the chest goes, the gold comes, or neither.
await inventory.UpdateAsync(new[]
{
    InventoryOperation.Consume("chest", 1),
    InventoryOperation.Grant("gems", 10),
});
```

- **An item that is not in the catalog is 404 `unknown_item` for your server too.** A secret key never adds to the catalog.
- A grant past the item's `maxStack` is 409 `stack_limit`, and nothing changes.
- A player need not have signed in yet: your server may grant to an id before its owner first plays.
- An item with `consumeGrants` gives those items in the same step as it is consumed, whoever consumes it.
- `server.EntityInventory(playerId, "characters", characterId)` is a character's inventory, with the same calls.

### Changing an instance

Read the instance, change its data, and write it back only at the version you read, so two changes at once never lose one:

```csharp
var held = await inventory.GetAsync();
InventoryInstance sword = held.data.InstancesOf("sword.rune")[0];
var stats = sword.DataAs<SwordStats>();
stats.level++;

var updated = await inventory.UpdateInstanceAsync(sword.id, stats, ifVersion: sword.version);
if (updated.errorCode == PlayerDataErrors.VersionConflict)
{
    // Changed since you read it: read again and retry.
}

await inventory.UpdateInstanceAsync(sword.id, bound: true);   // soulbound: never traded

[Serializable] class SwordStats { public int level; public int durability; }
```

`UpdateInstanceAsync` replaces the data, sets `bound`, or both, and adds 1 to `version`. A player's game can't change an instance (403 `server_only`); it only reads the data.

## History

Every change writes one entry per item it moved, in the same step: who (`actor`: `player`, `server` or `admin`), what (`op`), the item, how much (`delta`: what it added or took; for a timed item, in seconds), the instance (one entry per instance), what the holder had after (`count`, `expiresAt`) and what it refers to (`ref`).

| `op` | | `ref` |
| --- | --- | --- |
| `grant`, `consume`, `purchase`, `revoke` | the operations above | |
| `pay` | a price paid | what it bought |
| `bundle` | an item of a bundle's contents | the bundle |
| `use` | an item `consumeGrants` added | what was consumed |
| `update` | an instance's data or `bound` changed (`delta` 0) | |
| `claim` | a battle pass reward | the season |
| `trade_out`, `trade_in` | what a trade took and gave | the trade's id |
| `removed` | a stack a catalog change deleted (by `admin`) | |

```csharp
var page = await PurrServices.instance.inventory.GetHistoryAsync(limit: 20);   // newest first
foreach (var entry in page.data.entries)
    Debug.Log($"{entry.at} {entry.actor} {entry.op} {entry.item} {entry.delta:+#;-#;0}");
if (page.data.next != null)
    page = await PurrServices.instance.inventory.GetHistoryAsync(limit: 20, before: page.data.next);
```

A player reads their own history and their entities'; your server any player's with `server.Inventory(playerId).GetHistoryAsync()`. A page has 1 to 100 entries (50 by default). `next` opens only for the same holder: another holder's is 400 `invalid_cursor`. `ref` never names another player. A holder keeps its newest 1000 entries, for 365 days at most.

To chart purchases and grants across players, send `inventory.changed` to [Analytics](analytics.md).

## Seasons and battle passes

### Seasons

A project's **season calendar**: seasons one after another, each with a name, a start, an end (at most 366 days later) and an optional description. One calendar serves everything seasonal: stats with `reset: "season"` start over each season (ranked [leaderboards](stats-and-leaderboards.md)), and battle passes.

On the dashboard: your project → **Backend** → **Seasons**, scope `staging` first. With the admin key: `SetSeasonCalendarAsync`, `CheckSeasonCalendarAsync` and the rest on `BackendAdminClient`, or `/api/admin/seasons`.

```json
{ "version": 1, "seasons": [
  { "name": "s1", "startsAt": "2026-12-01T00:00:00Z", "endsAt": "2027-03-01T00:00:00Z", "description": "Winter" },
  { "name": "s2", "startsAt": "2027-03-01T00:00:00Z", "endsAt": "2027-06-01T00:00:00Z" }
] }
```

- At most **50** seasons, never overlapping (one may start the moment the one before ends), times in UTC ending in `Z`.
- **A season that has started is history.** Its name and start never change; while it runs, its end moves only to a moment still ahead (and every battle pass of it held moves with it); once it has ended, nothing of it changes. A new season, or a new start, must be ahead of now. Otherwise 409 `season_started`, and nothing changes.
- A season is removed only once its claims have closed (7 days after its end), and every battle pass claim of it goes with it.

In the game, enough to draw a countdown:

```csharp
var now = await PurrServices.instance.seasons.GetSeasonsAsync();
if (now.data.current != null)
    Debug.Log($"{now.data.current.name} ends {now.data.current.endsAt} (server time {now.data.at})");
```

`current`, `upcoming` and `previous` are each a season or `null`.

### Battle passes

A battle pass is defined in the item catalog (the **Battle passes** tab of the Inventory page) for one season:

```json
{ "version": 1, "items": [ ... ], "passes": [
  { "season": "s1", "stat": "xp", "pass": "s1.pass", "tiers": [
    { "at": 100, "free": { "gold": 50 } },
    { "at": 300, "free": { "gold": 50 }, "premium": { "s1.skin": 1 } }
  ] }
] }
```

| Field | |
| --- | --- |
| `season` | a season of the calendar |
| `stat` | the progress: the holder's value of this [stat](stats-and-leaderboards.md) in that season. It must have `reset: "season"`, `writes: "server"`, aggregation `sum` or `max`, and be kept at the pass item's level |
| `pass` | the **pass item**, whose holders also get the premium rewards: a plain item of the catalog (not a currency, timed, a bundle or instanced) |
| `tiers` | 1 to 100, `at` strictly increasing, each with `free`, `premium` or both: `{ item: amount }`, 1 to 10 items |

- **Progress is written by your server only.** A stat players write is whatever a modified client sends, and would claim every tier. Progress only grows: a negative write to a `sum` stat a battle pass reads is 400 `stat_only_grows`. A stat your server creates by writing it gets the defaults (`set`, never resets), which a battle pass can't use: define the stat first. A stat or season that does not fit shows the pass with `misconfigured: true`, and a claim is 409 `season_misconfigured`.
- **The pass item** is bought (give it a `price`) or granted like any item, in a bundle too, **only while its season runs** (else 409 `season_closed`), and held once, until the season's end. It reads like a timed item, is never consumed, and your server revokes it for a refund.
- At most one battle pass per season per level (per player, or per entity type), and 20 in all.

```csharp
var seasons = PurrServices.instance.seasons;
var passes = await seasons.GetPassesAsync();
var pass = passes.data.Find("s1");
if (pass != null && !pass.misconfigured)
{
    Debug.Log($"progress {pass.progress}, premium: {pass.passHeld}, next tier at {pass.NextTier()?.at}");
    if (pass.ClaimableTiers().Length > 0)
    {
        var claim = await seasons.ClaimAsync("s1");            // every unlocked tier with something left
        foreach (var c in claim.data.claimed) Debug.Log($"tier {c.tier} ({c.track})");
    }
}

await PurrServices.instance.inventory.PurchaseAsync("s1.pass");   // premium, while the season runs
```

- **Free rewards are claimed once; premium ones once by a holder of the pass.** They are recorded apart, so premium rewards passed by without the pass are not lost: buying the pass later lets them be claimed.
- Everything claimed is granted in one step with the record of the claim, so two claims at once never grant a tier twice.
- `ClaimAsync("s1", new[] { 3, 4 })` claims named tiers only. A tier not unlocked is 409 `tier_locked`; one with nothing left, 409 `tier_claimed`; one whose only rewards left are premium without the pass, 409 `pass_required`; a claim that would create more than 25 instances, 409 `claim_too_large` (claim fewer tiers at a time).
- **Claims stay open until 7 days after the season's end** (`claimsUntil`), the premium ones for whoever held the pass when the season ended.
- Your server writes progress with `server.Stats(playerId).UpdateAsync(...)` and may claim for any player with `server.Passes(playerId).ClaimAsync(...)` (a reward given at the end of a match). An entity's passes are `hero.passes` in the game and `server.EntityPasses(...)` on your server.

## Trading

Players trade **directly**: one offers some of their items (`give`) for some of the other's (`want`, or nothing: a gift), and the other accepts or declines. Without trading settings, nobody trades (403 `trading_disabled`). Set them on the **Trading** tab of the Inventory page, or as the catalog's `trading` object; every setting has a safe default:

```json
{ "version": 1, "items": [
  { "name": "gold", "kind": "currency", "tradable": true },
  { "name": "sword.rune", "instanced": true, "maxStack": 10, "tradable": true }
], "trading": { "with": "friends", "hold": 86400, "dailyLimit": { "gold": 100000 } } }
```

| Setting | | Default |
| --- | --- | --- |
| `with` | `none` (off), `friends` (only two [friends](friends.md)), `anyone` (any two players of the project and scope who did not block each other) | `none` |
| `approval` | `none`, or `server`: an accepted trade waits until your game server approves or rejects it | `none` |
| `approvalWindow` | seconds an accepted trade waits for approval, 300 to 604 800 | `3600` |
| `hold` | seconds what a player receives in a trade can't be traded on, consumed or spent by them, 0 to 2 592 000 (against quick resale of stolen items); your server still consumes it | `0` |
| `maxOpenOffers` | open offers one player may have sent, 1 to 50 | `10` |
| `maxOffersPerPair` | of those, how many to the same other player, 1 to 50 | `3` |
| `maxLines` | lines per side of an offer, 1 to 10 | `10` |
| `offerTtl` | seconds an offer stays open, 300 to 604 800 | `86400` |
| `dailyLimit` | `{ item: amount }`: the most of each tradable item one player may send in trades per UTC day | none |
| `currencies` | whether currencies are traded at all (each still needs `tradable`) | `true` |

**What is traded:** only items with `tradable: true`, kept per player (never an entity's), never a timed item, a bundle or a pass item, and a currency only while `currencies` is on. An instance your server marked `bound` is never traded. Anything else is 400 `not_tradable`.

```csharp
var trades = PurrServices.instance.trades;

// 500 gold for the other player's sword.
var offer = await trades.OfferAsync(friendId,
    give: new[] { TradeLine.Items("gold", 500) },
    want: new[] { TradeLine.Instance(theirSwordId) });

// The receiver's side.
var mine = await trades.GetAsync();             // incoming, outgoing, settled
foreach (var incoming in mine.data.incoming)
    ShowOffer(incoming.from, incoming.give, incoming.want);
var accepted = await trades.AcceptAsync(tradeId);   // or DeclineAsync; the sender's CancelAsync
```

- **Nothing is held in escrow.** The sender keeps using their items; everything is checked again when the receiver accepts. Both sides then move **in one step**: stacks and instances change hands (an instance moves with its id, data and version, never copied) and each side's history gets `trade_out` and `trade_in` entries. If anything is no longer as offered, the answer is 409 `trade_unavailable` (never which, nor on which side), nothing moves, and the offer stays open.
- An instance given is recorded as it was offered: the receiver accepts exactly what they read. A wanted one may name a `version` (`TradeLine.Instance(id, version)`) and is then taken only at that version.
- **What another player learns is limited, as with friends.** With `friends`, an offer to an id with no account, to someone who blocked the sender, or to anyone not their friend is the same 403 `trade_refused`. A receiver sees their newest 20 open offers.
- An offer not accepted by its `expiresAt` reads as `expired`. A trade's `state` is `open`, `pending_approval`, `done`, `cancelled`, `declined` or `expired`.
- Offers, accepts, cancels and declines have a budget of their own, **20 per player per minute**.

### Approval by your server

With `approval: "server"`, an accept checks everything and moves nothing: the trade waits as `pending_approval` for up to `approvalWindow`. Given the trade's id, your server reads it, then approves it (the same checks again, then the move) or rejects it:

```csharp
var trade = await server.Trades.GetAsync(tradeId);
if (LooksFair(trade.data.trade))
    await server.Trades.ApproveAsync(tradeId);   // done
else
    await server.Trades.RejectAsync(tradeId);    // declined, nothing moves
```

Your server never makes or accepts offers itself: it moves items with grants and consumes.

## Deleting and exporting

The inventory is the player's: its stacks, instances, history, purchase counts, battle pass claims and trades. [Deleting the account](accounts.md) deletes them all, and the export lists them (each entity's under its entity). Deleting an entity deletes its own inventory.

## Errors

| Status | `code` | Means |
| --- | --- | --- |
| 400 | `invalid_items` | the catalog does not validate (`problems` names each) |
| 400 | `invalid_item_name`, `duplicate_item`, `invalid_amount` | an item name breaks the rule, an item twice in one change, or an amount that is not 1 to 2^53 - 1 (`index`, `item`) |
| 400 | `not_for_sale` | a purchase of an item with no price (`index`, `item`) |
| 400 | `not_listed` | a purchase of an item with `listed: false` (`index`, `item`) |
| 409 | `price_changed` | the price sent is not the catalog's; `price` is the catalog's current one |
| 409 | `insufficient_items` | a count would go below 0: the item consumed, or the currency a purchase pays with (`index`, `item`) |
| 409 | `stack_limit` | a stack would pass its `maxStack` (`index`, `item`, `maxStack`) |
| 409 | `purchase_limit` | past the item's `purchaseLimit` this period (`index`, `item`, `limit`, `per`) |
| 409 | `duration_limit` | a timed item would run more than ten years from now (`index`, `item`, `max`) |
| 400 | `item_out_of_range` | a price times an amount, or a count, would pass 2^53 - 1 (`index`, `item`, `max`) |
| 400 | `not_consumable` | a consume of a timed item or a bundle |
| 400 | `not_timed` | a revoke of an item that is not timed |
| 400 | `item_wrong_entity` | an item changed through the wrong level, player or entity (`index`, `item`, `entity`) |
| 400 | `instances_required`, `not_instanced` | an instanced item consumed by amount; instances or data for an item that is not instanced |
| 400 | `invalid_instance`, `duplicate_instance`, `too_many_instances`, `invalid_instance_data` | a malformed instance id, one named twice, more than 25 in one change, or data that is not a JSON object of at most 4096 bytes |
| 409 | `instance_limit` | the holder would have more than 500 instances (`index`, `limit`) |
| 409 | `version_conflict` | an instance update's `ifVersion` is not the stored version (`instance`, `version`) |
| 409 | `item_held` | units received in a trade are still held (`index`, `item`, `instance`) |
| 403 | `server_only` | a player's grant, instance update, revoke, or consume of an item with `consume: "server"` |
| 404 | `unknown_item` | no such item in the catalog, for your server too (`index`, `item`) |
| 404 | `not_found` | an instance this holder does not hold (`index`, `instance`) |
| 400 | `invalid_cursor` | a history cursor that is not this holder's |
| 409 | `definitions_changed` | the catalog kept changing while the change was written; nothing changed: send it again |
| 409 | `season_started` | a calendar change to a season that has started (`season`, `problems`) |
| 409 | `season_closed` | a pass item outside its season, or a claim before its season or after its claims closed (`season`) |
| 404 | `unknown_season` | no battle pass of that season at this level (`season`) |
| 409 | `season_misconfigured` | the pass's season or stat does not fit a battle pass (`season`, `stat`) |
| 400 | `stat_only_grows` | a negative write to a `sum` stat a battle pass reads |
| 400 | `invalid_tiers` | `tiers` is not 1 to 100 distinct tier numbers of the pass |
| 409 | `tier_locked`, `tier_claimed`, `pass_required`, `claim_too_large` | see [Battle passes](#battle-passes) |
| 403 | `trading_disabled` | the game has trading off |
| 403 | `trade_refused` | these two may not trade; never says why |
| 400 | `not_tradable` | a line names an item that is not tradable (`side`, `index`, `item`) |
| 409 | `trade_unavailable` | what the trade moves is no longer as offered; the offer stays open |
| 409 | `trade_closed` | the offer is not open, or not waiting for approval (`state`) |
| 409 | `open_offer_limit`, `pair_offer_limit`, `daily_limit` | a trading limit (`limit`; `daily_limit` also `item`, `side`) |

The full list is on [Limits & errors](limits-and-errors.md).
