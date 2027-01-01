---
description: Publish a web game from a build script or the command line, pass a room code in the link, and keep a temporary game.
---

# More about web games

You don't need this page to [publish a web game](../web-games.md). It has the rest.

## Publish from your own build script

```csharp
using PurrNet.Services.Editor;
using UnityEditor;
using UnityEngine;

public static class PublishGame
{
    [MenuItem("Tools/Publish Tank Duel")]
    static async void Publish()
    {
        string problem = WebGamePublisher.Build();
        if (problem != null)
        {
            Debug.LogError(problem);
            return;
        }

        var game = await WebGamePublisher.PublishAsync(title: "Tank Duel");
        Debug.Log(game.ok ? game.url : game.error);
    }
}
```

`Build()` puts the build in `Builds/WebGame`. If your project is on another platform, the first call only switches it to Web. Call it again when Unity has compiled.

## Options of the script

`node publish-game.mjs "<build folder>"` takes these:

| Option | |
| --- | --- |
| `--title "Tank Duel"` | The game's name |
| `--new` | Makes a new link instead of updating the last one |
| `--list` | Lists the game on [the games site](games-site.md) |
| `--by "Your name"` | The name to show there |
| `--description "…"` | The text to show there |
| `--tags multiplayer,action` | Up to 5 tags |
| `--cover cover.jpg` | A JPEG up to 1280 × 720 pixels and 500 KB |

Without a key, the script publishes a temporary game. To publish to a project, set `PURRNET_PUBLISH_KEY`. Your [assistant](../ai-assistants.md) can get a key for you, which works for an hour.

The script remembers the game in `.purrnet-web-game-<build folder>.json`, next to the build folder. For a temporary game, this file also has the token that controls it, so don't put it in a public repository.

## Pass a room code in the link

Add it to the link, and read it in the game:

```
https://<your game>/?join=ABCD
```

```csharp
var query = new Uri(Application.absoluteURL).Query;
if (query.StartsWith("?join="))
    JoinRoom(query.Substring("?join=".Length));
```

## Keep a temporary game

* **You have no account yet.** Open the keep link anyway. Your browser remembers the game, and your dashboard offers to add it when you sign up.
* **You published from Unity.** Sign in under **Tools → PurrNet → Publish Web Game**. The window lists the games of this Unity project, with a **Keep in** button.
* **You used the script.** The keep link has your last 5 temporary games, whatever folder they came from.

You can have 5 temporary games from one network.

## Good to know

* **Compressed Unity builds** (Brotli or Gzip) work as they are.
* **Hidden files** such as `.env` and `.git`, and private keys, are never uploaded.
* **Files from other sites** may not load in Safari and on iPhones, unless that site allows it. Files in your build always load.
* **Players first see a page** with the game's name and a **Play** button.

## Next

* [Web games](../web-games.md): publish and update a game.
* [Show your game on the games site](games-site.md): let everyone find it.
