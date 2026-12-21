---
icon: people-group
---

# Entities

An entity is something a player has under their account, with its own values, files and stats: a character, a pet, a save slot. Which kinds exist is your project's choice, declared in the [access policy](access-policy.md#friends-and-entities). There is one level only: an entity never has entities of its own.

```csharp
var entities = PurrServices.entities;

var characters = await entities.ListAsync(PlayerEntityTypes.Characters);
foreach (var c in characters.data.entities)
    Debug.Log($"{c.name} ({c.id})");

// What one entity holds: the same interfaces as the player's own.
var hero = entities.Entity(characters.data.entities[0]);
await hero.data.SetAsync("loadout", new Loadout { hat = "wizard" });
var level = await hero.data.GetAsync<int>("server.level");
```

| | |
| --- | --- |
| Entity types per project and scope | **8** |
| Entities of one type per player | `maxPerPlayer`, **1 to 16** |
| Entities per player, of all types together | **16** |
| What one entity holds | the player's own limits, per entity: **100** keys, **20** files, **50 MiB** |
| Entity name | 1 to 64 characters of plain text |
| Looking an id up | **60 per minute** per player, on top of their requests |

## Server-authoritative by default

With nothing configured, a project has one type, `characters`: three per player, which the player's game lists and reads but only your [game server](game-servers.md) creates, renames and deletes. The player's own create, rename and delete fail with 403 `server_only`.

Your server manages them with the secret key, through `server.Entities(playerId)`, the same interface:

```csharp
IPlayerEntitiesClient chars = server.Entities(playerId);
var created = await chars.CreateAsync(PlayerEntityTypes.Characters, "Hero");
if (created.errorCode == PlayerDataErrors.EntityLimit)
    Debug.Log($"At most {created.errorDetail.limit} characters");

await chars.Entity(created.data).data.SetAsync("server.level", 1);
```

## Declaring types

In the `entities` list of the access policy:

```json
"entities": [
  { "name": "characters", "player": "read", "maxPerPlayer": 3, "public": false },
  { "name": "pets", "player": "write", "maxPerPlayer": 2, "public": true, "description": "Shown on the profile." }
]
```

| Field | | Default |
| --- | --- | --- |
| `name` | the type, used in every call (`"characters"`) | required |
| `player` | what the player's own client may do with the entities themselves. `write`: create, rename, delete. `read`: list and read; only your server manages them. `none`: to the client the type does not exist | `read` |
| `maxPerPlayer` | how many of this type one player may have, 1 to 16 | `3` |
| `public` | other signed-in players may look these up and read what was made public on them | `false` |
| `uniqueNames` | no two entities of this type hold the same name in the project and scope ([Unique names](#unique-names)) | `false` |
| `nameGroup` | with `uniqueNames`: types naming the same group share one pool of names | own pool |
| `renameCost` | `{ "item", "amount" }`: what a rename takes from the player's inventory ([Rename costs](#rename-costs)) | free |
| `releaseAfter` | with `uniqueNames`: seconds an old name stays its player's after a rename, up to 90 days | freed at once |
| `renameCooldown` | seconds between a player's own renames of one entity, up to a year ([Rename cooldown](#rename-cooldown)) | none |
| `description` | a note for whoever reads the policy next | |

- Left out, the list is the `characters` type above. `[]` means no types at all.
- A type that is not declared does not exist, for your server either: 404 `unknown_entity_type`. A type with `player: "none"` answers the same to a player's client, so the client can't tell the two apart.
- **Removing a type hides its entities**; nothing is deleted. Declare it again and they are back. They are still deleted and exported with their player.

The game can ask which types there are and what its client may do with each, so it shows "New character" only where it may create one:

```csharp
var types = await PurrServices.entities.ListTypesAsync();
foreach (var t in types.data.types)
    if (t.player == PlayerAccess.Write) ShowCreateButton(t.name);
```

It lists the policy's types only, the same for every player: no counts. From your server it lists every declared type, `none` ones included.

## Creating, renaming, deleting

| Call | |
| --- | --- |
| `ListTypesAsync()` | the types and what the client may do with each |
| `ListAsync(type)` | the player's entities of one type, oldest first. Each is a `PlayerEntity`: `id`, `type`, `name`, `createdAt` |
| `CreateAsync(type, name)` | a new entity. `write` types only from a player's client |
| `GetAsync(type, id)` | one entity |
| `RenameAsync(type, id, name)` | `write` types only from a player's client |
| `DeleteAsync(type, id)` | the entity and everything it holds. `write` types only from a player's client |
| `Entity(type, id)` or `Entity(entity)` | what it holds: `data`, `files`, `stats`. Sends nothing |

- **Ids are opaque**: `ent_` and 22 letters, digits, `_` or `-`. The type is not part of the id. An id of any other form is refused before anything is read (400 `invalid_entity_id`); PurrServices checks it before sending.
- An entity is always looked up under its own player. Another player's, one of another type than the one named, or one in another scope or project is 404 `not_found`, exactly like an id nothing has.
- Past `maxPerPlayer` the create fails with 403 `entity_limit`, past 16 of all types with `entity_total_limit` (both with `limit` and `type`). Two creates at once never pass a limit together.
- A name is cleaned to one line of plain text. Nothing left is 400 `invalid_entity_name`.

### Unique names

```json
{ "name": "heroes", "player": "write", "maxPerPlayer": 3, "uniqueNames": true }
```

- With `uniqueNames: true` no two heroes in the project and scope share a name. A taken name is 409 `name_taken` (with `field` and `pool`), and nothing is created or renamed.
- Names are compared ignoring case, look-alike forms (full-width letters) and invisible characters, so `Ash`, `ASH` and `Ａｓｈ` are one name. Each hero keeps the spelling its player typed.
- Renaming frees the old name at once. So does deleting the hero or the player's account. Changing only the case keeps the name.
- `releaseAfter: 86400` keeps an old name for its player for a day after a rename, so they can change their mind before someone else takes it.
- `nameGroup: "living"` on two types makes them share names: a pet can't take a hero's name.
- Turning it on keeps the duplicates you already have. Only names given from then on are checked.

```csharp
var made = await PurrServices.entities.CreateAsync("heroes", input.text);
if (made.errorCode == PlayerDataErrors.NameTaken) ShowError("That name is taken");
```

To say "taken" before the player submits, check first: `PurrServices.account.CheckNameAsync(input.text, "heroes", heroId)` answers `available` (pass the hero being renamed, or null for a new one). It never says who holds the name. With the secret key, `server.GetNameHolderAsync(name, "heroes")` does, for moderation, and `server.ReleaseNameAsync(name, "heroes")` frees a name kept after a rename (a name in use fails with `NameInUse`: rename its holder).

### Rename cooldown

```json
{ "name": "heroes", "player": "write", "maxPerPlayer": 3, "renameCooldown": 604800 }
```

- `renameCooldown` (seconds, up to a year) is the least time between a player's own renames of one hero. Sooner fails with 409 `rename_cooldown` (`PlayerDataErrors.RenameCooldown`), `errorDetail.until` says when, and nothing is taken.
- Naming a hero when it is created starts no cooldown. A rename from your server neither waits for it nor restarts it, unless it sends `"charge": true`, which counts as the player's own.
- It works with or without `uniqueNames` and `renameCost`.

### Rename costs

```json
{ "name": "heroes", "player": "write", "maxPerPlayer": 3, "renameCost": { "item": "name-change", "amount": 1 } }
```

- A rename takes `amount` of `item` from the player's own [inventory](inventory.md), in the same step as the rename. If the player has fewer, the rename fails with 402 `rename_item_required` (with `item` and `amount`) and nothing changes.
- Naming a hero when it is created is free. A rename from your server is free too, unless it sends `"charge": true` (`server.Entities(playerId).RenameAsync(type, id, name, charge: true)`).
- Hand the item out however you like: grant it from your server, sell it in the shop, or make it a season reward.
- The item must be in the catalog, held by the player (not per entity), and not a bundle, a timed item, an instanced item, a battle pass item or one that grants other items when consumed. A policy naming any other item can't be saved.
- The inventory history shows each paid rename as a `consume` whose `ref` is `rename:<entity id>`.

## What an entity holds

`hero.data`, `hero.files` and `hero.stats` are the same interfaces as `PurrServices.data`, `files` and `stats`, so code written for the player's own values works on a character's. They follow the same [access policy](access-policy.md) rules: a `server.*` key on a character is read-only for the player, a `private.*` one is hidden, and visibility works the same way.

### Stats per entity

A stat is kept per player, or per entity of one type. Declare it with `entity`:

```csharp
new StatDefinition { name = "character.level", aggregation = StatAggregation.Max, entity = PlayerEntityTypes.Characters }
```

- It is written through that entity's stats (`hero.stats.UpdateAsync(...)`), and its leaderboard ranks those entities. A leaderboard entry then also has `entityId`, `type` and `name` (the entity's name, only for a `public` type; `null` otherwise). `displayName` is its player's.
- Writing a player stat through an entity, or an entity stat through the player, is 400 `stat_wrong_entity`. Nothing is changed.
- Around me and the friends leaderboard are for player stats only (400 `entity_leaderboard`).
- **Changing a stat's `entity` removes its values.**
- A stat kept per a type that is not declared, or is `none`, is for your server only: to players it answers `unknown_stat`.

See [Stats & leaderboards](stats-and-leaderboards.md).

## Deleting

- **Deleting an entity deletes everything it holds**: values, files and stats; it leaves its leaderboards. A write racing the delete either lands first and is deleted with it, or is refused with `not_found`.
- **A player can't delete an entity that holds something the policy keeps** past account deletion (a `retain` rule, say a ban on a character): 409 `entity_retained`. Your server deletes it, everything included.
- **Deleting the player deletes every entity**, whoever asks. What the policy retains stays under the player's id with no entity left: no call reads or writes it, it is in your export of the player, and your own deletion of the player removes it. A ban that must bind whoever signs in under the id next belongs on the player, not on a character.
- Deleting an entity is a game action. It is not recorded in the privacy log.

## Other players' entities

For a type declared `public`, any signed-in player of your project can read another player's entity: only the values and files its owner or your server made public.

```csharp
var pet = PurrServices.players.Entity(otherPlayerId, "pets", petId);
var look = await pet.data.GetAsync<PetLook>("look");
```

For any other type every read is `not_found`, like an entity that does not exist. It is read-only.

## Looking an id up

`LookupAsync(id)` says what an id names:

```csharp
var what = await PurrServices.entities.LookupAsync(someId);
if (what.data.kind == IdKind.Entity) Debug.Log($"{what.data.name}, a {what.data.type} of {what.data.playerId}");
```

- **A player id** (`steam:765...`) is answered from its form alone: `kind: "player"`. Whether it has an account is never the answer.
- **An entity id** is looked up by the exact id only: no prefix, no name, nothing to list. A player sees their own, and another player's only when its type is `public`. Everything else is `not_found`, exactly like an id nothing has.
- Your server (`server.LookupAsync(id)`) sees any entity of its project and scope.
- `grp_...` is reserved for groups, which are not built yet: `not_found`. Any other form is 400 `invalid_id`.

## Errors

| Status | `code` (`PlayerDataErrors`) | Means |
| --- | --- | --- |
| 400 | `invalid_entity_id` (`InvalidEntityId`) | not `ent_` and 22 letters, digits, `_` or `-`; nothing was read |
| 400 | `invalid_id` (`InvalidId`) | a lookup of something that is neither a player id nor an entity id |
| 400 | `invalid_entity_name` (`InvalidEntityName`) | a name that is not 1 to 64 characters of plain text (`field`) |
| 400 | `stat_wrong_entity` (`StatWrongEntity`) | a stat written through the wrong level (`index`, `name`, `entity`); nothing was changed |
| 400 | `entity_leaderboard` (`EntityLeaderboard`) | around me or friends of a leaderboard that ranks entities (`name`, `entity`) |
| 403 | `server_only` | a player's create, rename or delete of a type that is not `write` |
| 403 | `entity_limit`, `entity_total_limit` | the most of this type, or of all types together (`limit`, `type`) |
| 402 | `rename_item_required` (`RenameItemRequired`) | the rename costs `amount` of `item`, and the player has fewer; nothing changed |
| 409 | `name_taken` (`NameTaken`) | another entity of the pool holds this name (`field`, `pool`); nothing changed |
| 409 | `rename_cooldown` (`RenameCooldown`) | the player renamed this entity sooner than `renameCooldown` allows (`until`); nothing changed |
| 409 | `rename_cost_unavailable` (`RenameCostUnavailable`) | the rename cost's item is no longer one the catalog can take (`item`): fix the catalog or the policy |
| 404 | `unknown_entity_type` (`UnknownEntityType`) | the type is not declared, or is closed to players' clients: the same answer |
| 404 | `not_found` | no such entity, or not one this caller may see |
| 409 | `entity_retained` (`EntityRetained`) | a player deleting an entity that holds something the policy keeps; only your server deletes it |
| 503 | `entities_unavailable` (`EntitiesUnavailable`) | this deployment of the service has no entities. Tell us: on PurrNet's own service it is a bug |

The full list is on [Limits & errors](limits-and-errors.md).
