---
icon: mountain-sun
description: Load a scene for every player, or put some players in their own scene, with PurrNet Lion's scene module.
---

# Scene Management

The scene module loads scenes on the server and for the players together. Players who join later load the right scenes by themselves. You can also put some players in one scene and some in another, for example for dungeons or separate matches.

{% embed url="https://youtu.be/2_15WJCEp7M" %}

## Load a scene for everyone

Call this on the server. The scene has to be in your build settings:

```csharp
private void StartMatch()
{
    if (isServer)
        networkManager.sceneModule.LoadSceneAsync("Arena");
}
```

This replaces the current scenes. To add a scene to them, pass `LoadSceneMode.Additive`:

```csharp
networkManager.sceneModule.LoadSceneAsync("Shop", LoadSceneMode.Additive);
```

`UnloadSceneAsync("Shop")` unloads it again for everyone.

{% hint style="warning" %}
Turn on **Dont Destroy On Load** on your Network Manager before you replace scenes. Otherwise it's unloaded with the old scene.
{% endhint %}

## Put some players in their own scene

Load the scene with `isPublic = false`, so nobody joins it automatically. When it has loaded, add the players:

```csharp
private SceneID _dungeon;
private List<PlayerID> _party;

// Call this on the server
private void EnterDungeon(List<PlayerID> party)
{
    var scenes = networkManager.sceneModule;
    scenes.LoadSceneAsync("Dungeon", new PurrSceneSettings
    {
        mode = LoadSceneMode.Additive,
        isPublic = false
    });

    _party = party;
    _dungeon = scenes.lastSceneId;
    scenes.onSceneLoaded += OnSceneLoaded;
}

private void OnSceneLoaded(SceneID scene, bool asServer)
{
    if (!asServer || scene != _dungeon) return;
    networkManager.sceneModule.onSceneLoaded -= OnSceneLoaded;

    foreach (var player in _party)
        networkManager.scenePlayersModule.AddPlayerToScene(player, scene);
}
```

The server keeps every scene loaded. A player only loads the scenes they're in, and only sees networked objects in those.

| Method on `scenePlayersModule` | What it does |
|---|---|
| `AddPlayerToScene(player, scene)` | The player loads this scene too |
| `RemovePlayerFromScene(player, scene)` | The player unloads it |
| `MovePlayerToSingleScene(player, scene)` | The player is in this scene and no other |
| `TryGetPlayersInScene(scene, out players)` | Lists the players who have loaded it |

## Scene settings

| Field of `PurrSceneSettings` | Default | What it does |
|---|---|---|
| `mode` | `Single` | `Single` replaces the current scenes, `Additive` adds to them |
| `isPublic` | `false` | Every player joins it automatically |
| `physicsMode` | `None` | [Separate physics](https://docs.unity3d.com/ScriptReference/SceneManagement.LocalPhysicsMode.html), for loading the same scene several times |

Without `PurrSceneSettings`, a scene is public.

## Know when a scene is ready

| Event | When it runs |
|---|---|
| `sceneModule.onSceneLoaded` | The scene has loaded on this machine |
| `sceneModule.onSceneUnloaded` | The scene has unloaded on this machine |
| `scenePlayersModule.onPlayerLoadedScene` | On the server: a player has loaded a scene. A good place to spawn their character |
| `scenePlayersModule.onPlayerLeftScene` | On the server: a player has left a scene |

## Good to know

* **Only the server loads and unloads scenes.** If a player should do it, call a [ServerRpc](remote-procedure-call-rpc/README.md).
* **A scene can be loaded several times.** A `SceneID` tells the copies apart. The `sceneId` of a networked object is the one it's in.
* **The scene of the Network Manager** can't be unloaded.

## Next

* [Addressable scenes](addressables/addressable-scene-handling.md): load scenes that aren't in the build settings.
* [Don't destroy on load](network-identity/dont-destroy-on-load.md): keep an object when the scene changes.
* [Network Visibility](network-manager/network-visibility/README.md): hide objects within a scene.
