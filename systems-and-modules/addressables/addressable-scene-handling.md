---
description: Load an Addressable scene on the server and for the players, and unload it again.
---

# Addressable Scene handling

You load an Addressable scene on the server, and the players load it too. It works like [Scene Management](../scene-module.md), but the scene doesn't have to be in your build settings.

## Load a scene

```csharp
[SerializeField] private AssetReference arena;

// Call this on the server
private void LoadArena()
{
    var settings = new PurrSceneSettings
    {
        mode = LoadSceneMode.Additive,
        isPublic = true
    };
    networkManager.sceneModule.LoadAddressableSceneAsync(arena, settings);
}
```

Set `isPublic` to `true`, or no player joins the scene automatically. Instead of the reference you can pass its GUID.

## Unload a scene

```csharp
// Call this on the server
private void UnloadArena()
{
    var scenes = networkManager.sceneModule;
    scenes.UnloadAddressableSceneByGuid(arena.AssetGUID);
}
```

If the scene is loaded several times, this unloads all of them. To unload one, pass its `SceneID` to `UnloadSceneAsync`.

## Know when it's ready

`sceneModule` has two events, each with the scene, its GUID and whether this is the server:

| Event | When it runs |
|---|---|
| `onAddressableSceneStartLoading` | Loading has started. A good moment for a loading screen |
| `onAddressableSceneLoaded` | The scene has loaded |

```csharp
networkManager.sceneModule.onAddressableSceneLoaded +=
    (scene, guid, asServer) => Debug.Log($"Loaded {guid}");
```

`IsAddressableSceneLoaded(guid)` and `IsAddressableSceneLoading(guid)` tell you the current state. `TryGetSceneIdByAddressableGuid(guid, out var scene)` finds its `SceneID`.

## Next

* [Scene Management](../scene-module.md): put some players in their own scene.
* [Spawning & despawning](addressable-spawning-and-despawning.md): spawn Addressable prefabs.
