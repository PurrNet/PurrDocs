---
icon: bullhorn
description: Values that every game of your account reads, such as news or a minimum version, and that you change on the dashboard.
---

# Shared data

Shared data belongs to your studio. Every game of your PurrNet account can read it, and only you can change it. Use it for news, a cross-promotion or a minimum version. For values of a single game, use [project data](project-data.md).

## Write a value

On the dashboard, open any of your projects and go to **Shared data**. Pick the scope, then add a name and its value as JSON:

```json
{ "title": "Winter event", "until": "2027-01-10" }
```

Only the account's owner can change these values, because they reach all of the owner's games.

## Read it in the game

```csharp
public class News { public string title; public string until; }

public class NewsPanel : MonoBehaviour
{
    async void Start()
    {
        var news = await PurrServices.publisher.GetAsync<News>("news");
        if (news.success)
            Debug.Log(news.data.value.title);
        else if (news.errorCode != PlayerDataErrors.NotFound)
            Debug.LogWarning(news.error);
    }
}
```

`ListAsync` reads all of them. The player has to be signed in. On a game server, use `server.Publisher`.

## Write it from a script

With a project's admin key, an editor script or a build step can write the same values:

```csharp
var admin = BackendAdminClient.FromEnvironment(scope: "production");

await admin.SetPublisherDataAsync("min-version", "1.4.0");
await admin.DeletePublisherDataAsync("old-promo");
var all = await admin.ListPublisherDataAsync();
```

Pass `ifVersion` to save only if nobody changed the value since you read it, and `ifVersion: 0` to save only a new one. Over HTTP, use `GET`, `PUT` and `DELETE` on `/api/admin/publisher/data/<key>`.

## Good to know

* **Every signed-in player of all your games can read these values.** Start a name with `private.` to keep it for your servers.
* **The admin key of one project can change the values for all your games.** Think of that before you give one to somebody.
* **There can be 200 keys of up to 64 KiB each** for every [scope](README.md#scopes). Names follow the same rule as [player data](player-data.md#good-to-know).
* **You can read it each time the game starts.** A value that didn't change isn't downloaded again.
* **Don't put anything about a player in it.** It isn't part of a player's export, and deleting a player doesn't remove it.
* **Changes are listed in Change history,** with who made them and when.

## Next

* [Project data](project-data.md): values of one game that your servers can change.
* [Player data](player-data.md): values of one player.
* [AI assistants](ai-assistants.md): change values in plain words.
