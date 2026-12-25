---
description: Automate converting your project from other networking libraries to PurrNet Lion.
icon: wand-magic-sparkles
---

# Conversion Tool

Switching networking solutions mid-project is painful. The PurrNet Conversion Tool takes care of the heavy lifting for you, converting your code, prefabs, and scenes from other networking systems to PurrNet Lion.

It works through a recipe system where each source networking library has its own set of mappings and conversion logic. Right now, **FishNet** is supported out of the box, with more converters coming.

## What it does

The tool handles three layers of conversion:

**Code** uses Roslyn to parse your C# files and apply type, namespace, method, property, and attribute mappings. It also handles trickier cases like merging FishNet's separate `OnStartServer`/`OnStartClient` into PurrNet's unified `OnSpawned(bool asServer)`.

**Prefabs** finds networking components on your prefabs (like `NetworkTransform`, `NetworkAnimator`, `NetworkObject`) and swaps them out for the PurrNet equivalents, copying over relevant settings.

**Scenes** does the same for scene objects, including full `NetworkManager` conversion with transport setup and tick rate transfer.

Each step runs independently so you stay in control of the process.

## Installation

### Via PurrNet Package Manager

The easiest way. If you already have PurrNet installed, open the **PurrNet Package Manager** in Unity and install the Conversion Tool with a single click.

### Via git URL

You can also add the package through the Unity Package Manager using this git URL:

```
https://github.com/PurrNet/PurrNet-Conversion-Tool.git?path=/Assets/PurrNet-Conversion
```

Or add it directly to your `Packages/manifest.json`:

```json
"dev.purrnet.conversion": "https://github.com/PurrNet/PurrNet-Conversion-Tool.git?path=/Assets/PurrNet-Conversion"
```

### Requirements

You need [PurrNet Lion](https://github.com/PurrNet/PurrNet) (the **PurrNet** package) installed in your project. The source networking library you're converting from (e.g. FishNet) also needs to be present, since the tool reads its components during prefab and scene conversion.

## How to use it

Open the tool from **Tools > PurrNet > Conversion Tool**.

1. Select the networking system you're converting from in the dropdown
2. Set which folders to include for scripts, prefabs, and scenes. The default is the entire Assets folder: pick your game's own folders instead when the old library or other third-party code is in Assets, or the tool converts that too
3. Run **Convert Prefabs**, then **Convert Scenes**, then **Convert Code**. Code goes last: the other two need a project that compiles with the old library

The conversion log at the bottom of the window shows you what changed. A `ConversionChangelog.txt` file is also written to your project root with timestamped details of every modification.

## After the conversion

Expect to finish a few things by hand:

* **Compile errors.** Typical ones from FishNet: `base.OnStartClient()` left inside `OnSpawned` (use `base.OnSpawned(asServer)`), a SyncVar callback with the previous value (use `onChangedWithOld`), and the client list (use `networkManager.players`).
* **`OnDestroy` in networked classes.** Make it `protected override void OnDestroy()` and call `base.OnDestroy()`. It compiles without this, with a warning, but PurrNet's own cleanup is then skipped.
* **The NetworkManager.** Set its Network Rules and Network Prefabs, and the player prefab on the PlayerSpawner. They are not carried over.
* **Objects with only a `NetworkObject`.** It is removed and nothing takes its place: add a `NetworkIdentity` if the object must stay networked.

Then remove the old networking library and its scripting defines (such as `FISHNET`), and check your scenes for missing scripts. If your NetworkManager was an instance of one of the old library's own prefabs, unpack it first.

An AI assistant can do all of this for you, from installing PurrNet to the finished project: see [AI assistants](../../services/ai-assistants.md#move-a-game-to-purrnet).

{% hint style="warning" %}
Make sure your project is backed up prior to beginning any conversion!
{% endhint %}

{% hint style="info" %}
The tool also supports creating custom converters for other networking libraries. See [Creating your own converter](creating-your-own-converter.md) for more details.
{% endhint %}
