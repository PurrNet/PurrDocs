---
description: Convert the code, prefabs and scenes of a FishNet project to PurrNet Lion.
icon: wand-magic-sparkles
---

# Conversion Tool

The Conversion Tool moves a project from FishNet to PurrNet Lion. It converts your code, prefabs and scenes, and leaves you a short list of things to finish by hand. For other libraries, you can [write a converter](creating-your-own-converter.md).

{% hint style="warning" %}
Convert a copy of your project, or commit everything first. The tool changes your files.
{% endhint %}

## Install it

Your project needs Lion, and FishNet has to stay in it until you're done.

1. Open **Tools > PurrNet > PurrNet Packages**.
2. Find **PurrConversion**, pick a version and press **Install**.

{% hint style="info" %}
You can also add it in Unity's Package Manager with this git URL: `https://github.com/PurrNet/PurrNet-Conversion-Tool.git?path=/Assets/PurrNet-Conversion`
{% endhint %}

## Convert your project

1. Open **Tools > PurrNet > Conversion Tool**.
2. Under **Convert from**, pick **FishNet**.
3. Set the script, prefab and scene folders to those of your game. If you leave them on `Assets`, the tool also converts FishNet itself and other packages in there.
4. Press **Convert Prefabs**, then **Convert Scenes**, then **Convert Code**. Code comes last, because the other two need a project that still compiles with FishNet.

Every change is listed in `ConversionChangelog.txt`, in the root of your project.

## Finish by hand

* **Network Manager.** Set its Network Rules and Network Prefabs, and the player prefab on the Player Spawner.
* **Objects that only had a `NetworkObject`.** It is removed, and nothing replaces it. Add a `NetworkIdentity` if the object is still networked.
* **`OnDestroy` in networked classes.** Write `protected override void OnDestroy()` and call `base.OnDestroy()`. Without it you only get a warning, but Lion doesn't clean up.
* **Compile errors.** These are common:

| Left from FishNet | Write this |
| --- | --- |
| `base.OnStartClient()` in `OnSpawned` | `base.OnSpawned(asServer)` |
| A SyncVar callback with the previous value | `onChangedWithOld` |
| The list of clients | `networkManager.players` |

Then remove FishNet and its `FISHNET` scripting define, and look for missing scripts in your scenes. If your Network Manager came from one of FishNet's own prefabs, unpack it first.

## Next

* [Converting from FishNet](../../getting-started/converting-to-purrnet/converting-from-fishnet.md): what is called what, and what works differently.
* [AI assistants](../../services/ai-assistants.md#move-a-game-to-purrnet): let one do all of this, up to the finished project.
* [Create your own converter](creating-your-own-converter.md): for another networking library.
