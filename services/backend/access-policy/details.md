---
description: The friends, entities and players sections of the access policy, how to change it from a script or over HTTP, and who changed it.
---

# Every field of the access policy

[Access policy](../access-policy.md) shows the rules for data and files. The policy has three more sections, and you can also change it from a script.

## All sections

Only `data` and `files` are required:

```json
{
  "version": 1,
  "data": { "default": "write", "rules": [] },
  "files": { "default": "write", "rules": [] },
  "friends": { "mode": "mutual", "player": "write" },
  "entities": [
    { "name": "characters", "player": "read", "maxPerPlayer": 3 }
  ]
}
```

| Section | Decides | Without it |
| --- | --- | --- |
| `friends` | Two-way friends, one-way follows or both, and whether the player's game can change them. See [Follows](../friends/follows.md) | Two-way, and the player's game does everything |
| `entities` | What kinds of things a player can have, how many, and who creates them. See [Entities](../entities.md#declare-your-own-types) | `characters`: 3 per player, created by your server |
| `players` | Display names: unique or not, who can rename, how often, and finding players by name. Only on a backend you run yourself. See [Player names](../self-hosting/player-names.md) | Names can repeat |

What a character holds follows the `data` and `files` rules too. A `server.` key on a character is read-only for its player.

## From an editor script

With the project's [admin key](../README.md#three-keys-three-jobs), a script or a build step can change the policy:

```csharp
using PurrNet.Services;
using PurrNet.Services.Editor;

// Reads the key from the PURR_ADMIN_KEY environment variable
var admin = BackendAdminClient.FromEnvironment(scope: "production");

var policy = new PlayerAccessPolicy();
policy.data.defaultAccess = PlayerAccess.Read;
policy.data.rules = new[]
{
    new PlayerAccessRule { match = "settings", player = PlayerAccess.Write },
    new PlayerAccessRule { match = "private.*", player = PlayerAccess.None },
};

var saved = await admin.SetPolicyAsync(policy);
if (saved.errorCode == PlayerDataErrors.InvalidPolicy)
    Debug.LogError(saved.error);   // names each problem
```

`GetPolicyAsync` reads the policy, and `ResetPolicyAsync` goes back to the default. The client is editor-only, so your admin key can't end up in a build.

{% hint style="warning" %}
`SetPolicyAsync` replaces the whole policy. The C# classes don't have the `players` section or the name settings of entities (`uniqueNames`, `renameCost`, `renameCooldown`). If you use those, change the policy on the dashboard or over HTTP.
{% endhint %}

## Over HTTP

Send the admin key as `Authorization: Bearer <key>`, and the scope as `X-Purr-Scope`:

| Request | |
| --- | --- |
| `GET /api/admin/policy` | Read it |
| `PUT /api/admin/policy` | Replace it |
| `DELETE /api/admin/policy` | Go back to the default |
| `POST /api/admin/policy/check` | Check one without saving it |
| `GET /api/schema/policy` | The format as a JSON Schema. No key needed |

An admin key can send 60 requests a minute. An [AI assistant](../ai-assistants.md) can make these changes for you too.

## Who changed it

**Change history** on the dashboard shows who changed the policy, and when. It never shows the values themselves. It also lists changes to stats, items, seasons and shared data, and keeps the newest 1000. In a script, use `GetConfigLogAsync`.

## Good to know

* **If you repeat a `match`,** the policy is refused, because the second rule would never be used.
* **If a stored policy can't be read,** players can't reach their data until you save a new one. Your server still can.

## Next

* [Friends](../friends.md): requests, codes and blocks.
* [Entities](../entities.md): characters, pets and save slots.
* [AI assistants](../ai-assistants.md): change the policy in plain words.
