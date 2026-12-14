---
icon: sliders
---

# Project data

One game's shared state: a global XP boost, the end of an event, today's rotation, a kill switch. Every player of the game reads it; only your servers and your own tooling change it. Unlike [shared data](shared-data.md), it belongs to this game only, not to every game of your account.

| | |
| --- | --- |
| Who reads | every signed-in player of this project, its game servers, and its admin key |
| Who writes | your [game server](game-servers.md) (secret key) and your own tooling (admin key). Never a player's game |
| Values | **200 keys** per scope |
| Size of one value | **64 KiB** of JSON |
| Names | like data keys: 1 to 64 characters, letters, digits, `.` `_` `-` |

## Reading it in the game

```csharp
var boost = await PurrServices.projectData.GetAsync<XpBoost>("xp-boost");
if (boost.success) ApplyBoost(boost.data.value);
else if (boost.errorCode != PlayerDataErrors.NotFound) Debug.LogWarning(boost.error);

var everything = await PurrServices.projectData.ListAsync();
```

Entries are the same `PlayerDataEntry<T>` and `PlayerDataList` as [player data](player-data.md). The player must be signed in. Reads count against that player's budget (**120 per minute**).

Every game reads these when it starts, so reads are cheap: PurrServices sends the version it already has, and an unchanged value comes back as `304 Not Modified` with no body.

## Writing it from your game server

Project data is state the game changes while it runs, so your servers write it with the secret key:

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);
var project = server.ProjectData;

var current = await project.GetAsync<XpBoost>("xp-boost");
await project.SetAsync("xp-boost", new XpBoost { multiplier = 2 }, ifVersion: current.data.version);

await project.SetAsync("event", new { name = "winter" }, ifVersion: 0); // only if it does not exist yet
await project.DeleteAsync("old-event");
```

- **Pass `ifVersion`** from a read when several servers may change the same value. If another server changed it first, the write fails with `version_conflict` and nothing is lost: read again and retry. `0` means "only if the key does not exist yet".
- **Several changes as one:** `project.UpdateAsync(set, remove)` sets some keys and removes others, all or nothing; `project.RemoveAsync(keys)` only removes. For a condition per key, build the operations yourself and call `BatchAsync`, as for [player data](player-data.md#building-a-batch-by-hand). At most **25** keys together, each once.

## Writing it from your own tooling

With the project's admin key (editor only in Unity):

```csharp
var admin = BackendAdminClient.FromEnvironment(scope: "production");

await admin.SetProjectDataAsync("event", new { name = "winter", until = "2026-12-31" });
await admin.SetProjectDataAsync("kill-switch.trading", false, ifVersion: 0);
await admin.DeleteProjectDataAsync("old-event");
var all = await admin.ListProjectDataAsync();
```

Over HTTP: `GET`, `PUT` (`{ "value": ..., "ifVersion"?: n }`) and `DELETE` (`?ifVersion=n`) on `/api/admin/project/data/<key>` with the admin key, or `/api/server/project/data/<key>` with the secret key. Changes made with the admin key appear in the Backend page's **Change history**; a server's changes do not, since they are the game running.

Your [AI assistant](ai-assistants.md) can also list, read and write project data.

## Private values

A name that starts with `private.` is for your servers only. To a player's client it does not exist: `not_found`, and left out of lists. **Everything else can be read by any signed-in player of the game**, so never put a secret there.

## Good to know

- **It is not player data.** No player id reaches it; a player's export does not contain it and deleting a player does not touch it. Don't put anything about one player in it.
- Each [scope](README.md#scopes) has its own values: trying things in the editor scope never changes what the live game reads.
- A write that would go past 200 keys fails with 403 `key_limit`; a value over 64 KiB fails with 413 `value_too_large` (see [Limits & errors](limits-and-errors.md)).
- Values that every game of your account reads (news across games, a cross-promotion) belong in [shared data](shared-data.md) instead.
