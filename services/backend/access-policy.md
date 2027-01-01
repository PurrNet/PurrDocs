---
icon: shield-halved
description: Choose what a player's game can read and change in their own saved data and files, and what only your server can.
---

# Access policy

The access policy decides what a player's game can do with that player's [data](player-data.md) and [files](player-files.md). It keeps coins, ranks and unlocks out of the hands of a player with a modified game. Your [game server](game-servers.md) uses the secret key, so the policy never limits it.

## The default rules

You don't have to set anything up. The start of a name decides who can use it:

| Name | The player's game can | Use it for |
| --- | --- | --- |
| `server.*` | read | Coins, a rank, unlocks, a save your server writes |
| `private.*` | do nothing, and never sees it | Anti-cheat notes, a hidden rating |
| Anything else | read, write and delete | Settings, a loadout, a local save |

```csharp
// Your game server writes the coins
await server.Data(playerId).SetAsync("server.coins", 250);

// The game can read them, but not change them
var coins = await PurrServices.data.GetAsync<int>("server.coins");
var cheat = await PurrServices.data.SetAsync("server.coins", 999999);
// cheat.errorCode == PlayerDataErrors.ServerOnly
```

A hidden value answers `not_found`, exactly like one that doesn't exist.

## Change the rules

On the dashboard, open your project and go to **Players → Save permissions**. Pick the scope, edit the rules and press **Save**. Only the project's owner can do this.

There is one list of rules for data and one for files. The first rule that matches a name decides, and `default` covers every other name. **Show JSON** shows the same policy as text:

```json
{
  "version": 1,
  "data": {
    "default": "read",
    "rules": [
      { "match": "settings", "player": "write" },
      { "match": "private.*", "player": "none" }
    ]
  },
  "files": { "default": "write", "rules": [] }
}
```

In this example, the player can only change `settings`. That is a good start for a game where the server decides everything.

| Field | |
| --- | --- |
| `match` | A name (`coins`), the start of one (`server.*`), or `*` for everything |
| `player` | `"write"`, `"read"` or `"none"` (hidden) |
| `description` | A note for your team |
| `retain` | [Keep it](accounts.md#keeping-something-after-a-deletion) when the player deletes their account |

## Friends and entities

The same policy also holds how [friends](friends.md) work and which [entities](entities.md) a player can have, such as characters or pets. You change those under **Players → Friends & characters**. [Every field of the policy](access-policy/details.md) lists them.

## Good to know

* **Your own rules replace the default ones.** If you write your own list, add `server.*` and `private.*` to it if you still want them.
* **Put special rules above general ones,** since the first match decides. There can be 50 rules for data and 50 for files.
* **A change takes up to 10 seconds** to reach every player.
* **Each [scope](README.md#scopes) has its own policy.** Try a change in your editor scope first.

## Next

* [Every field of the policy](access-policy/details.md): friends, entities, and changing it from a script.
* [Game servers](game-servers.md): write the values that players can't.
* [Deleting & exporting accounts](accounts.md): what happens to the data when a player leaves.
