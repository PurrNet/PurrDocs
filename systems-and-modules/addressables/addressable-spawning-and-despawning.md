---
description: Spawn and despawn networked prefabs that are Addressables, with Unity's own methods or with the NetworkManager.
---

# Addressable Spawning & Despawning

You spawn an Addressable prefab the way you do it without networking. Lion loads it for the other players and spawns it there.

## Register your prefabs

1. Create the list with **Create > PurrNet > Network Prefabs > Addressable Network Prefabs**.
2. Add your prefabs, or turn on **Auto Generate** and choose a folder.
3. Drag the list into your Network Manager.

By default the prefabs load when the game starts. Turn off **Preload At Startup** to load each one the first time it's spawned.

## Spawn one

`InstantiateAsync` spawns it for everyone:

```csharp
[SerializeField] private AssetReferenceGameObject enemyPrefab;

private async void SpawnEnemy(Vector3 position)
{
    var enemy = await enemyPrefab
        .InstantiateAsync(position, Quaternion.identity).Task;
    Debug.Log($"Spawned {enemy.name}");
}
```

`Addressables.InstantiateAsync` with a key or a GUID works too. To despawn, release it as usual:

```csharp
Addressables.ReleaseInstance(enemy);
```

## Spawn it with the NetworkManager

These do the same, without a handle to look after:

```csharp
var enemy = await networkManager.SpawnAddressableAsync(
    enemyPrefab, position);

networkManager.DespawnAddressable(enemy);
```

If the prefab is loaded already, `SpawnAddressable` returns the object right away, without `await`. To spawn by GUID, use `SpawnAddressableByGuidAsync` or `SpawnAddressableByGuid`.

## When prefabs load and unload

These settings are in your [Network Rules](../network-manager/network-rules.md):

| Setting | What it does |
|---|---|
| **Sync Load State** | Players tell the server which prefabs they have loaded |
| **Wait For Load Before Observer** | A player only sees the object once their prefab has loaded, so they miss no RPC |
| **Release When Last Despawned** | Unloads a prefab after the last one has despawned |
| **Release Delay** | How many seconds it waits before that |

You can also load all of them yourself with `LoadAllAsync()` on the list, for example behind a loading screen.

## Next

* [Addressable RPCs](addressable-rpcs.md): send a reference to a skin or a sound.
* [Spawning & Despawning](../network-identity/spawning-and-despawning/README.md): how spawning works, and who can do it.
