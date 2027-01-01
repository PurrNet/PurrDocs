---
description: Make character names unique, check if a name is free, and limit how often a player can rename a character.
---

# Names of characters

A name is 1 to 64 characters of plain text, and two characters can have the same one. You can change that for each type on the dashboard, under **Players → Friends & characters**.

## Make names unique

Turn on **Unique names**. A name somebody already uses is then refused:

```csharp
var made = await PurrServices.entities.CreateAsync("heroes", typedName);
if (made.errorCode == PlayerDataErrors.NameTaken)
    Debug.Log("That name is taken");
```

`Ash` and `ASH` are the same name. Full-width letters and invisible characters don't make a new name either. The character keeps the spelling the player typed.

## Check a name while the player types

```csharp
var check = await PurrServices.account.CheckNameAsync(typedName, "heroes");
if (check.success && !check.data.available)
    Debug.Log("That name is taken");
```

For a rename, pass the character's id as the third argument, so its own name counts as free. A player can check 30 names a minute.

## Limit how often a player can rename

Set **Rename cooldown** in seconds, up to a year. A rename that is too soon fails with `rename_cooldown`, and `errorDetail.until` says when it works again. Choosing the first name doesn't count.

## Make a rename cost something

Set **Rename cost** to an item from your [inventory](../inventory.md) and an amount. Each rename then takes it from the player. If they don't have enough, it fails with `rename_item_required` and the name stays.

The first name is free. The item has to be a normal item or a currency kept for each player, and not timed, a pack, gear, a battle pass or a chest. In the player's [history](../inventory/details.md#history), a paid rename is a `consume` whose `ref` is `rename:` and the character's id.

## Keep an old name for a while

A name is free for others as soon as its character is renamed or deleted. **Release after** keeps it for the same player after a rename, for up to 90 days, so they can change their mind.

## Share names between types

Give two types with unique names the same **Name group**, such as `living`. A pet then can't have the name of a hero.

## From your server

Your [game server](../game-servers.md) can rename any character. The cooldown and the cost don't apply, unless you ask for them:

```csharp
await server.Entities(playerId)
    .RenameAsync("heroes", heroId, "Ash", charge: true);
```

To find out who has a name, or to free one that is kept after a rename:

```csharp
var holder = await server.GetNameHolderAsync("Ash", "heroes");
await server.ReleaseNameAsync("Ash", "heroes");
```

A name that is in use can't be freed. Rename the character instead.

## Good to know

* **Turning on unique names** doesn't change names that are already the same. Only new names are checked.
* **A player can change `Ash` to `ASH`.** It is still their name.
* **Character names and player names are separate.** See [player names](../sign-in/README.md#the-players-name).
* **If you remove the item from your catalog,** paid renames fail with `rename_cost_unavailable`.

In the [access policy](../access-policy/details.md), these settings are `uniqueNames`, `renameCooldown`, `renameCost`, `releaseAfter` and `nameGroup`:

```json
{ "name": "heroes", "player": "write", "uniqueNames": true,
  "renameCooldown": 604800,
  "renameCost": { "item": "name-change", "amount": 1 } }
```

## Next

* [Entities](../entities.md): create, show and delete characters.
* [More about entities](details.md): stats, other players' characters and all calls.
