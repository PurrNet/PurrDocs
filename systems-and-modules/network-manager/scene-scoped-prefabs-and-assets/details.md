---
description: How PurrNet Lion looks up a prefab or asset that belongs to a scene, when its memory is freed, and how to read its scope in code.
---

# More about scene scoped prefabs

What happens behind [scene scoped prefabs and assets](../scene-scoped-prefabs-and-assets.md). You only need this page if something isn't found, or to look prefabs up in code.

## Where Lion looks for a prefab

When you `Instantiate` a prefab, the first list that has it is used:

1. The list on the Network Manager.
2. The lists of the scene the object is created in.
3. The lists of any other loaded scene, with a warning the first time.

Assets you send are looked up the same way, with the scene of the object that sends them. A static RPC has no object, so it skips step 2.

The number that is sent includes the scene, so the receiver looks in that scene's list. Scenes always arrive before the objects in them.

A scene can have several lists, and a scene's list can link others.

## When memory is freed

When the scene unloads, its lists, its pool and the instances waiting in that pool are dropped. Unity frees the memory the next time it cleans up unused assets: on a scene load, or when you call `Resources.UnloadUnusedAssets`.

## Read the scope in code

`scopedPrefabId` on a Network Identity says which prefab it came from, and which scene that belongs to. The inspector shows it as `index@scene`.

```csharp
var id = identity.scopedPrefabId;

if (id.isSceneScoped)
    Debug.Log($"Prefab {id.value} from scene {id.scope.Value}");
```

To look up a prefab for a scene yourself:

```csharp
var resolver = networkManager.prefabResolver;

if (resolver.TryGetPrefabData(prefab, sceneId, out var data))
    Debug.Log($"Found as {data.prefabId}");
```

`networkManager.networkAssetResolver` does the same for assets, with `TryGetId` and `TryGetAsset`.
