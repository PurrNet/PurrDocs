---
description: The Network Prefabs asset lists the prefabs PurrNet Lion can spawn. Fill it from a folder, or add prefabs by hand or from code.
---

# Network Prefabs

To spawn an object for other players, Lion has to know its prefab. The Network Prefabs asset is that list. Everyone uses the same one, so everyone creates the same object.

## Create the list

1. On your [Network Manager](README.md), click **New** next to **Network Prefabs**.
2. Set **Folder / Scene** to the folder that holds your networked prefabs. Subfolders count too.
3. Leave **Auto generate** on. The list then follows the folder: a new prefab is added, and a removed one leaves the list.

<figure><img src="../../.gitbook/assets/image (10) (1).png" alt="A Network Prefabs asset filled with a project's prefabs"><figcaption><p>A list filled from the project's prefabs</p></figcaption></figure>

Every prefab in the list can now be [spawned](../network-identity/spawning-and-despawning/README.md) with `Instantiate`.

## Settings

| Setting | What it does |
| --- | --- |
| **Auto generate** | Keeps the list the same as the folder. Turn it off to fill the list by hand. |
| **Networked only** | Adds only prefabs with a Network Identity. Turn it off to spawn any prefab: the others get a `PrefabLink` component. |
| **Default pooling** | New entries start with **Pool** on. |
| **Folder / Scene** | Where to look for prefabs. With a scene, the list holds the prefabs that scene uses. |
| **Pool** and its number | Per prefab: [reuse instances](../network-identity/pooling.md) instead of destroying them, and how many to create ahead. |

An asset can also link other Network Prefabs assets, to split a long list.

## Add a prefab from code

For a prefab that isn't in the project, for example from a mod, add it on the server and on every client before you spawn it. Give it the same unique name everywhere:

```csharp
networkPrefabs.AddRuntimePrefab("mods/red-barrel", barrelPrefab);
```

## Good to know

* **"has no prefab info"** in the console means that the prefab isn't in the list.
* **The list has to match.** Make a new build for every player after you change it.
* **It doesn't update while your scripts have errors.** Fix the errors first. Editor clones don't update it either.

## Next

* [Spawning & Despawning](../network-identity/spawning-and-despawning/README.md): create and destroy objects for everyone
* [Pooling](../network-identity/pooling.md): reuse objects you spawn often
* [Scene Scoped Prefabs & Assets](scene-scoped-prefabs-and-assets.md): load a level's prefabs only with that level
