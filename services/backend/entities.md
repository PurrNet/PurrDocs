---
icon: people-group
description: Give a player several characters, pets or save slots, each with its own saved data, items and stats.
---

# Entities

An entity is something a player has, with its own saved data: a character, a pet, a save slot. Use them when one player can have several of the same thing.

Every project starts with one type, `characters`. Each player can have three.

## Create a character

At first, only your [game server](game-servers.md) can create characters:

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);

var created = await server.Entities(playerId)
    .CreateAsync("characters", "Hero");

if (created.errorCode == PlayerDataErrors.EntityLimit)
    Debug.Log($"At most {created.errorDetail.limit} characters");
```

You can also let players create, rename and delete their own from the game. On the dashboard, open **Players → Friends & characters** and set the type's **Player access** to `write`. The game then uses `PurrServices.entities`:

```csharp
var created = await PurrServices.entities
    .CreateAsync("characters", "Hero");
```

## Show a player's characters

```csharp
var list = await PurrServices.entities.ListAsync("characters");
if (!list.success) return;

foreach (var character in list.data.entities)
    Debug.Log($"{character.name} ({character.id})");
```

The oldest comes first.

## Save something on a character

`Entity` gives you the character's own `data`, `files`, `stats` and `inventory`. They work like the player's:

```csharp
var hero = PurrServices.entities.Entity(character);

await hero.data.SetAsync("loadout", new Loadout { hat = "wizard" });
var loadout = await hero.data.GetAsync<Loadout>("loadout");
```

```csharp
[Serializable]
public class Loadout
{
    public string hat;
}
```

Save what the player must not change from your server, under a key that starts with [`server.`](player-data.md#values-the-player-cant-change):

```csharp
var hero = server.Entities(playerId).Entity("characters", characterId);
await hero.data.SetAsync("server.level", 5);
```

## Rename or delete a character

```csharp
await PurrServices.entities.RenameAsync("characters", characterId, "Ash");
await PurrServices.entities.DeleteAsync("characters", characterId);
```

Deleting a character deletes everything saved on it.

## Declare your own types

On the same dashboard page, press **Customize** under **Characters and other entities** to change `characters` or add types, such as `pets`:

| Field | | Default |
| --- | --- | --- |
| **Name** | What you use in code: 1 to 32 lower-case letters, digits or `-`, starting with a letter | Required |
| **Player access** | `write`: the game can create, rename and delete them. `read`: the game can only see them. `none`: only your server can see them | `read` |
| **Most per player** | 1 to 16 | 3 |
| **Visible to other players** | Others can read what is [public](entities/details.md#show-a-character-to-other-players) on them | Off |

Removing a type hides its entities. If you add it again, they are back.

## Unique names

Turn on **Unique names** for a type and no two players can have a character with the same name. [Names of characters](entities/names.md) shows how to check a name, limit renames or make them cost something.

## Good to know

* **A player can have 16 entities** of all types together, and a project 8 types.
* **Each one has the limits of a player:** 100 values, 20 files and 50 MiB.
* **An entity can't have entities.** A pet can't belong to a character, but you can save its id on the character.

## Next

* [Names of characters](entities/names.md): unique names, and renames that cost something.
* [More about entities](entities/details.md): characters other players can see, stats, and all calls.
* [The inventory of a character](inventory/details.md#the-inventory-of-a-character): items kept for each one.
