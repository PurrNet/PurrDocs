---
icon: sliders
description: Values that all players of one game share, such as an XP boost or a kill switch, and that your servers can change while the game runs.
---

# Project data

Project data is shared by all players of one game: an XP boost, the end of an event, today's rotation, a kill switch. Every player can read it, and only your servers and your own scripts can change it. For values that all your games read, use [shared data](shared-data.md).

## Read it in the game

```csharp
public class XpBoost { public float multiplier; }

public class XpBoostLabel : MonoBehaviour
{
    async void Start()
    {
        var boost = await PurrServices.projectData
            .GetAsync<XpBoost>("xp-boost");
        if (boost.success)
            Debug.Log($"XP x{boost.data.value.multiplier}");
        else if (boost.errorCode != PlayerDataErrors.NotFound)
            Debug.LogWarning(boost.error);
    }
}
```

`ListAsync` reads all of them. The player has to be signed in.

## Write it from your game server

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"),
    PurrServices.environmentScope);

await server.ProjectData.SetAsync("xp-boost",
    new XpBoost { multiplier = 2 });
await server.ProjectData.DeleteAsync("old-event");
```

If several servers can change the same value, pass the version you read, as for [player data](player-data.md#dont-overwrite-a-newer-save):

```csharp
var current = await server.ProjectData.GetAsync<int>("bosses-killed");
var saved = await server.ProjectData.SetAsync("bosses-killed",
    current.data.value + 1, ifVersion: current.data.version);
// VersionConflict: another server was first, so read it again and retry
```

`UpdateAsync` sets and removes up to 25 keys together, all or none.

## Write it from a script

With the project's admin key, an editor script or a build step can write it too:

```csharp
var admin = BackendAdminClient.FromEnvironment(scope: "production");

await admin.SetProjectDataAsync("event", new { name = "winter" });
await admin.SetProjectDataAsync("kill-switch.trading", false);
var all = await admin.ListProjectDataAsync();
```

Over HTTP, use `GET`, `PUT` and `DELETE` on `/api/admin/project/data/<key>` with the admin key, or on `/api/server/project/data/<key>` with the secret key.

## Good to know

* **Every signed-in player can read these values.** Start a name with `private.` to keep it for your servers.
* **There can be 200 keys of up to 64 KiB each** for every [scope](README.md#scopes). Names follow the same rule as [player data](player-data.md#good-to-know).
* **You can read it each time the game starts.** A value that didn't change isn't downloaded again.
* **Don't put anything about a player in it.** It isn't part of a player's export, and deleting a player doesn't remove it.
* **Change history shows the changes made with an admin key.** It doesn't show those made by your servers.

## Next

* [Game servers](game-servers.md): everything the secret key can do.
* [Scheduled functions](cloud-code/schedules.md): start and end an event at a set time.
* [Shared data](shared-data.md): values for all your games.
