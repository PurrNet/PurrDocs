---
description: On a backend you run yourself, rename players, keep names unique, and find a player by name.
---

# Player names

On a [backend you run yourself](../self-hosting.md), the backend keeps the players' names. You can let players rename themselves, give each name to one player only, and find players by name.

{% hint style="info" %}
This needs your own backend. With PurrNet's sign-in, a player's name comes from [the way they sign in](../sign-in/README.md#the-players-name).
{% endhint %}

## Rename the player

```csharp
var renamed = await PurrServices.account.SetDisplayNameAsync("Ash");
if (renamed.success)
    Debug.Log(PurrServices.backendAuth.displayName);
```

A name has 1 to 64 characters.

## Give each name to one player only

Add a `players` section to the [access policy](../access-policy/details.md):

```json
"players": {
  "uniqueNames": true,
  "releaseAfter": 86400,
  "renameCooldown": 2592000,
  "findByName": true
}
```

| Field | |
| --- | --- |
| `uniqueNames` | Two players can't have the same name. |
| `releaseAfter` | How many seconds an old name stays reserved for its player after a rename, up to 90 days. |
| `renameCooldown` | How many seconds a player waits between two renames, up to a year. Works without `uniqueNames` too. |
| `rename` | `"player"` lets players rename themselves. `"server"` leaves it to your server. |
| `findByName` | Players can look each other up by their exact name. Needs `uniqueNames`. |

Capital letters, look-alike characters and invisible characters don't make a name different. A player who gives themselves a taken name gets the error `name_taken`:

```csharp
var renamed = await PurrServices.account.SetDisplayNameAsync("Ash");

if (renamed.errorCode == PlayerDataErrors.NameTaken)
    Debug.Log("That name is taken");
else if (renamed.errorCode == PlayerDataErrors.RenameCooldown)
    Debug.Log($"You can rename again at {renamed.errorDetail.until}");
```

## Check a name while the player types

```csharp
var check = await PurrServices.account.CheckNameAsync("Ash");
if (check.success && !check.data.available)
    Debug.Log("That name is taken");
```

It doesn't say who has the name. To check the name of a character, add the entity's type and id, as in `CheckNameAsync("Ash", "heroes", heroId)`. See [unique entity names](../entities.md#unique-names).

## Find a player by name

```csharp
var found = await PurrServices.players.FindByNameAsync("Ash");
if (found.success)
    Debug.Log(found.data.playerId);
```

This needs `findByName`. Without it, players find each other with a [friend code](../friends.md).

## Rename from your server

With `"rename": "server"`, only your [game server](../game-servers.md) or a [function](../cloud-code/README.md) renames a player, for example after they paid for it:

```csharp
await server.RenamePlayerAsync(playerId, "Ash", charge: true);
```

`charge: true` starts the player's cooldown, as if they had renamed themselves. Without it, the server's rename ignores the cooldown.

The server can also look up who has a name, and free one that is still reserved after a rename:

```csharp
var holder = await server.GetNameHolderAsync("Ash");
await server.ReleaseNameAsync("Ash");
```

## Good to know

* **A sign-in never fails because of a name.** A new player whose name is taken gets a short ending, like `Ash #1f3a`. A returning player keeps the name they had.
* **Players who already share a name keep it** when you turn unique names on.
* **Players and characters have separate names.** A character can have the name of another player.
* **Name checks and searches together** are limited to 30 a minute for each player.

## Next

* [Access policy](../access-policy.md): where these settings live.
* [Friends](../friends.md): add a player you found.
