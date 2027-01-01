---
description: Load a scene with predicted objects, run several at the same time, and move a player from one to another.
---

# Scenes

Each scene with predicted objects has its own `PredictionManager`. It simulates the objects and the physics of its scene, and nothing in other scenes.

## Put a Prediction Manager in each scene

Leave it in the gameplay scene, and don't mark it as `DontDestroyOnLoad`. It wouldn't find your scene's objects there. The `NetworkManager` can stay in `DontDestroyOnLoad` as usual.

## Load a scene

Load it on the server with PurrNet's [Scene Module](../systems-and-modules/scene-module.md), so every client loads it too. When you load a scene next to others, give it its own physics:

```csharp
using UnityEngine.SceneManagement;

networkManager.sceneModule.LoadSceneAsync("Game", new PurrSceneSettings
{
    mode = LoadSceneMode.Additive,
    physicsMode = LocalPhysicsMode.Physics3D,
    isPublic = true
});
```

A 2D game uses `LocalPhysicsMode.Physics2D`. Without this setting, all your scenes share one physics world, and two Prediction Managers would both move the same bodies. A scene you load with `LoadSceneMode.Single` doesn't need it.

In a scene with its own physics, `Physics.Raycast` finds nothing. Use the [scene's own queries](scenes/physics-queries.md).

## Move a player to another scene

A predicted object can't change scenes. Delete it in the old one, and create it in the new one:

```csharp
// On the server, with the PredictionManager of each scene
var owner = player.owner;
var health = player.currentState.health;
oldScene.hierarchy.Delete(player);

if (newScene.hierarchy.TryCreateAndGet(
        playerPrefab, spawnPoint.position, spawnPoint.rotation,
        out Health moved, owner))
    moved.currentState.health = health;
```

The new object starts fresh, so read what you want to keep before you delete the old one.

## Good to know

* **Unity's own physics stands still.** A Prediction Manager that uses physics turns off Unity's automatic physics everywhere. Rigidbodies in a scene without a Prediction Manager stop moving while it is loaded.
* **Don't call `SceneManager.MoveGameObjectToScene`** on a predicted object.
* **`other` is `null` in a collision event?** The other object belongs to another scene's Prediction Manager, or it was [deleted while they touched](built-in-components/predicted-rigidbody-2d-and-3d/details.md#events).

## Next

* [Raycasts and overlaps](scenes/physics-queries.md): find the ground, or everything around a player.
* [Scene Module](../systems-and-modules/scene-module.md): load scenes, and choose which players are in them.
* [Spawning predicted objects](predicted-hierarchy.md): create the player in the new scene.
