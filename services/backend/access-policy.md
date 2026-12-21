---
icon: shield-halved
---

# Access policy

The access policy decides what a **player's own game client** may do with that player's data and files. Your game server, using the secret key, is never restricted by it.

## Why a server-authoritative game needs it

A player's client is in the player's hands. If it may write `coins`, anyone can give themselves coins with a modified client or a few lines of HTTP. In a server-authoritative game your server writes what matters (currency, rank, unlocks, bans) and the client reads it at most. The access policy is what makes the service hold the client to that.

## The default: by name, nothing to configure

| Name | The player's client can | Use it for |
| --- | --- | --- |
| `server.*` | read | currency, rank, unlocks, an authoritative save |
| `private.*` | nothing: answered exactly like a name that does not exist | bans, anti-cheat notes, a hidden rating |
| anything else | read, write, delete | settings, a loadout, a local save slot |

The same rules apply to data keys and to file names. So with no setup at all:

```csharp
// Your game server (secret key) writes the balance.
await server.Data(playerId).SetAsync("server.coins", 250);

// The game reads it...
var coins = await PurrServices.data.GetAsync<int>("server.coins");

// ...and can't change it.
var cheat = await PurrServices.data.SetAsync("server.coins", 999999);
// cheat.errorCode == PlayerDataErrors.ServerOnly (403)
```

A hidden (`private.*`) value is answered `not_found` and left out of lists, exactly as if it were not there. A refused write (`server_only`) is the same whether the value exists or not. Neither tells a player anything they could not already see.

## Your own policy

On the dashboard: your project → **Backend** → **Player access policy**. Enter the scope and **Open**, edit the rules in the form, **Save**. Each field in the form explains itself, and **Show JSON** shows the same policy as JSON for your own tooling. Only the project's owner can see and change it.

A policy has a section for data and one for files. Each has a `default` (what a player may do with a name no rule matches) and `rules`, checked from top to bottom: **the first rule that matches decides**.

```json
{
  "version": 1,
  "data": {
    "default": "write",
    "rules": [
      { "match": "private.ban", "player": "none", "retain": "fraud_prevention" },
      { "match": "server.*", "player": "read", "description": "Written by the game server." },
      { "match": "private.*", "player": "none" }
    ]
  },
  "files": { "default": "write", "rules": [] }
}
```

| Field | |
| --- | --- |
| `match` | an exact name (`coins`), a prefix followed by `*` (`server.*`), or `*` alone for everything |
| `player` | `"write"` (read, write, delete), `"read"` (read only) or `"none"` (hidden) |
| `retain` | optional: keep what this rule matches when the player deletes their account. See [Deleting & exporting accounts](accounts.md#keeping-something-after-a-deletion) |
| `description` | optional: a note for whoever reads the policy next, up to 200 characters. No effect |

- Put specific rules above general ones. A rule that repeats an earlier `match` is refused: it would never apply.
- At most **50 rules** per section.
- For a fully server-authoritative game, set `default` to `"read"`: the player changes nothing unless a rule says so.
- Each [scope](README.md#scopes) has its own policy. Try a change in the editor scope first.
- An invalid policy changes nothing. The answer lists every problem with where it is and what is allowed there (`invalid_policy`).
- A change takes **up to 10 seconds** to reach every server of the service.
- **Reset to default** goes back to the table above.

{% hint style="info" %}
If a stored policy ever can't be read, players are locked out of their data rather than let in to everything. Your game server keeps working and can fix it.
{% endhint %}

## Friends and entities

The policy also holds two more sections. Both are optional; left out, they are the defaults below.

```json
{
  "version": 1,
  "data": { "default": "write", "rules": [] },
  "files": { "default": "write", "rules": [] },
  "friends": { "mode": "mutual", "player": "write" },
  "entities": [
    { "name": "characters", "player": "read", "maxPerPlayer": 3, "public": false }
  ]
}
```

| Section | Decides | Default |
| --- | --- | --- |
| `friends` | two-way friends, one-way follows, or both (`mode`), and whether the player's client may change them or only your server (`player`). See [Friends](friends.md#modes) | two-way; the client does everything |
| `entities` | which kinds of entity a player can have (characters, pets, save slots), how many, who creates them, and whether other players see them. At most **8** types. See [Entities](entities.md#declaring-types) | `characters`: 3 per player, made by your server only |
| `players` | players' display names: unique (`uniqueNames`, `releaseAfter`), who renames (`rename`: `player` or `server`), how often (`renameCooldown`), and whether players find each other by name (`findByName`). Standalone backend only. See [Unique player names](sign-in/README.md#unique-player-names-standalone-backend) | names may repeat |

What an entity holds follows the data and files rules above, exactly like the player's own: a `server.*` key on a character is read-only for the player.

In Unity they are `policy.friends` (`PlayerFriendsSettings`) and `policy.entities` (`PlayerEntityType[]`).

## From your own tooling

Every change can also be made with the project's **admin key**, for example from a deploy script or CI. In Unity, `BackendAdminClient` is editor-only, so it can't end up in a build:

```csharp
using PurrNet.Services;
using PurrNet.Services.Editor;

// The key comes from the environment (PURR_ADMIN_KEY), never from a file in the project.
var admin = BackendAdminClient.FromEnvironment(scope: "production");

var policy = new PlayerAccessPolicy();
policy.data.defaultAccess = PlayerAccess.Read;
policy.data.rules = new[]
{
    new PlayerAccessRule { match = "settings", player = PlayerAccess.Write },
    new PlayerAccessRule { match = "private.*", player = PlayerAccess.None },
};

var saved = await admin.SetPolicyAsync(policy);
if (saved.errorCode == PlayerDataErrors.InvalidPolicy) Debug.LogError(saved.error);

var current = await admin.GetPolicyAsync();   // current.data.isDefault says whether one was ever set
await admin.ResetPolicyAsync();               // back to the default
```

Over HTTP: `GET`, `PUT` and `DELETE /api/admin/policy` with `Authorization: Bearer <admin key>` and `X-Purr-Scope`. The format, with a description of every field, is published as a JSON Schema at `GET /api/schema/policy` (no key needed).

To check a policy without saving it, `POST /api/admin/policy/check` answers what saving would: valid or the problems, and changes nothing.

Admin requests have their own budget: **60 per minute** per project and scope.

You can also make these changes by asking an [AI assistant](ai-assistants.md): it shows you a change to production before making it.

## Who changed it

Every change to the policy and to [shared data](shared-data.md) is kept with who made it (your name on the dashboard, your name "via MCP" for an [AI assistant](ai-assistants.md) connected from the dashboard, or the admin key's label) and when, never the values themselves. See it on the **Backend** page under **Change history**, or read it with the admin key: `BackendAdminClient.GetConfigLogAsync()` in an editor script, or `GET /api/admin/config-log`. The newest **1000** changes are kept.
