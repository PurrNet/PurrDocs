---
description: Characters other players can see, stats for each character, looking up an id, and every call.
---

# More about entities

## Show a character to other players

Turn on **Visible to other players** for the type. Other players can then read the values and files on it that are [public](../player-data.md):

```csharp
var pet = PurrServices.players.Entity(otherPlayerId, "pets", petId);
var look = await pet.data.GetAsync<PetLook>("look");
```

They can't change anything. For a type that isn't visible, every read fails with `not_found`.

## Stats for each character

Set the `entity` of a [stat](../stats-and-leaderboards/settings.md) to the type, such as `characters`. Write and read it through the character:

```csharp
var hero = server.Entities(playerId).Entity("characters", characterId);
await hero.stats.UpdateAsync(new[] { new StatUpdate("character.level", 5) });
```

Its leaderboard ranks characters. An entry has the character's `entityId` and `type`, and its `name` if the type is visible to other players. `displayName` is the player's name. Such a stat has no leaderboard of friends and none around the player.

## Show a create button only where it works

`ListTypesAsync` tells the game which types there are and what it can do with each:

```csharp
var types = await PurrServices.entities.ListTypesAsync();
foreach (var type in types.data.types)
{
    if (type.player == PlayerAccess.Write)
        Debug.Log($"Can create {type.name}");
}
```

## Find out what an id is

```csharp
var what = await PurrServices.entities.LookupAsync(someId);
if (what.success && what.data.kind == IdKind.Entity)
    Debug.Log($"{what.data.name} of {what.data.playerId}");
```

A player can look up their own characters, and other players' if the type is visible. Your server can look up all of them with `server.LookupAsync(id)`. A player's id only gives `kind: "player"`, even if no such player exists. Each player can do 60 lookups a minute.

## Every call

`PurrServices.entities` has these for the player, and `server.Entities(playerId)` for your server:

| Call | |
| --- | --- |
| `ListTypesAsync()` | The types, and what the game can do with each |
| `ListAsync(type)` | The player's entities of a type, oldest first |
| `GetAsync(type, id)` | One of them |
| `CreateAsync(type, name)` | Create one. The game needs `write` |
| `RenameAsync(type, id, name)` | Rename it. The game needs `write` |
| `DeleteAsync(type, id)` | Delete it with everything on it. The game needs `write` |
| `Entity(type, id)`, `Entity(entity)` | Its `data`, `files`, `stats`, `inventory` and `passes`. Sends nothing |

An entity has an `id`, a `type`, a `name` and `createdAt`. An id is `ent_` and 22 characters.

## Declare types in the access policy

The types are the `entities` list of the [access policy](../access-policy/details.md):

```json
"entities": [
  { "name": "characters", "player": "read", "maxPerPlayer": 3 },
  { "name": "pets", "player": "write", "maxPerPlayer": 2, "public": true }
]
```

If you leave the list out, players have `characters`. An empty list means no types at all.

## What deleting does

* **Deleting a player** deletes their entities.
* **A value you [keep after a deletion](../accounts.md#keeping-something-after-a-deletion)** protects its character: the player's own delete fails with `entity_retained`, and only your server can delete it.
* **Put a ban on the player,** not on a character. Once the account is deleted, nothing can read what was kept on a character, except your own export of the player.

## Good to know

* **A type that isn't declared** fails with `unknown_entity_type`, for your server too. The game gets the same answer for a type with access `none`.
* **A character of another player** fails with `not_found`, like one that doesn't exist.
* **Every error** is on [Limits & errors](../limits-and-errors.md).

## Next

* [Entities](../entities.md): create, show and delete characters.
* [Names of characters](names.md): unique names, and renames that cost something.
