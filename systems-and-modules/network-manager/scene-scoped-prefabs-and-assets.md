---
description: Give a scene its own list of prefabs and assets in PurrNet Lion, so they load and unload with that scene.
---

# Scene Scoped Prefabs & Assets

The [Network Prefabs](network-prefabs.md) and [Network Assets](network-assets.md) on your Network Manager stay in memory for the whole game, even those that only one level uses. If your levels have a lot of content each, give a scene its own list. It loads and unloads with the scene, and you spawn from it with `Instantiate` as usual.

## Set it up

1. Create a list for the scene with **Create > PurrNet > Network Prefabs > Prefabs**. For assets, use **Create > PurrNet > Network Assets**.
2. Set its **Folder / Scene** to the scene. The list then holds everything that scene uses. With **Auto generate** on, it updates when you save the scene.
3. In the scene, add an empty GameObject with a **NetworkScenePrefabs** component and drag the list into it. For assets, use **NetworkSceneAssets**.

<figure><img src="../../.gitbook/assets/network-prefabs-scene-source.png" alt="A Network Prefabs asset with a scene in its Folder / Scene field"><figcaption><p>A Network Prefabs list that takes its prefabs from a scene</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/scene-registry-components.png" alt="NetworkScenePrefabs and NetworkSceneAssets on one GameObject"><figcaption><p>Both components on one object in the scene</p></figcaption></figure>

## Good to know

* **Keep the scene's prefabs out of the global list.** If they are in both, the global one is used and they stay in memory. Point the global list at a folder with only the prefabs every scene needs.
* **Spawn the object into its own scene**, for example under a parent that is in it. In another scene it still spawns, with a warning, because players without the prefab's scene can't create it.
* **An asset from a scene's list needs that scene.** A player who has unloaded the scene receives `null` for it. Watch out for this with objects in `DontDestroyOnLoad`.
* **Pooled objects leave with the scene.** Each scene list has its own [pool](../network-identity/pooling.md).

## Next

* [More about scene scoped prefabs](scene-scoped-prefabs-and-assets/details.md): the lookup order, memory, and reading the scope in code
* [Scene Management](../scene-module.md): load scenes for your players
