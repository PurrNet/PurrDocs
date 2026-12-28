---
description: Move a project to a new version of Cheetah, or from PurrNet Simulation to Cheetah.
---

# Upgrade Cheetah

To upgrade, you move the package (or addon) in your project to the new version. The matching `purr`, the program that builds your game, is then downloaded for you.

## Move to a new version

{% tabs %}
{% tab title="Unity" %}
1. Update the package's version in the Package Manager, or its tag in `Packages/manifest.json`.
2. Wait while the editor downloads the new `purr`, builds the game, and writes `Packages/dev.purrnet.cheetah.generated` again.

You can do this with the editor open. If you see an error in the generated folder for a moment, wait: the editor writes the folder again.

{% hint style="warning" %}
If you set `PURR_COMMAND` or a custom path in **Project Settings > PurrNet Cheetah**, update it to the matching version, or clear it so the package uses its own.
{% endhint %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Close Godot.
2. Delete `addons/purr` and `addons/purrnet`.
3. Copy the new version's `addons/purr` and `addons/purrnet` in their place.
4. Open the project. The addon downloads the new `purr`.

Don't copy the new addon over the old one. Files the new version no longer has would stay behind, and a C# project then doesn't compile.

{% hint style="warning" %}
If you set **Purr Path** or `PURR`, update it to the matching version, or clear it so the addon uses its own.
{% endhint %}
{% endtab %}
{% tab title="Three.js" %}
Move the three packages to the new version together:

```
npm install @purrnet/cheetah@latest @purrnet/three@latest
npm install -D @purrnet/vite@latest
```

The next build downloads the new `purr` and writes `src/game` again.

{% hint style="warning" %}
If you set `PURR_COMMAND` or `purr({ purr })`, update it to the matching version, or take it out so the plugin uses its own.
{% endhint %}
{% endtab %}
{% tab title="Unreal" %}
1. Close the editor.
2. Delete `Plugins/Purr`.
3. Extract [the new version's ZIP](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-plugin.zip) into `Plugins`, in its place.
4. Open the project and let Unreal rebuild the modules. The editor downloads the new `purr`.

Don't extract the new plugin over the old one. Files the new version no longer has would stay behind, and Unreal compiles them too.

If you installed the plugin from **Tools > PurrNet > PurrNet Packages**, press **Update** there instead. Restart Unreal when it asks.

{% hint style="warning" %}
If you set **Purr Path** or `PURR_COMMAND`, update it to the matching version, or clear it so the plugin uses its own.
{% endhint %}
{% endtab %}
{% endtabs %}

## Move from 0.55 and older

A level no longer starts a match by itself: [something has to start it](../multiplayer/where-a-match-is-played.md#what-starts-a-match).

{% tabs %}
{% tab title="Unity" %}
Add a runner to your scene with **GameObject > PurrNet Cheetah > Runner**, or call `Session.Start()` from your menu.
{% endtab %}
{% tab title="Godot / Godot C# / Unreal" %}
While you test, pressing Play does it for you. If your game has a menu, turn that off.
{% endtab %}
{% tab title="Three.js" %}
Add `start: true` to the options of `Simulation.load`, or call `Session.start()` from your menu.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Move from PurrNet Simulation (0.15 and older)

Cheetah used to be called PurrNet Simulation. If your project still uses that name, you change a few names by hand, once.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Your scenes and prefabs keep working as they are. The package `dev.purrnet.simulation` is now `dev.purrnet.cheetah`, and the C# namespace `PurrNet.Simulation` is now `PurrNet.Cheetah`.

1. Close Unity, and open the project's folder.
2. In `Packages/manifest.json`, replace the `dev.purrnet.simulation` line with `"dev.purrnet.cheetah": "https://github.com/PurrNet/Cheetah-Unity.git"`.
3. Delete the folder `Packages/dev.purrnet.simulation.generated`.
4. In your scripts, replace `PurrNet.Simulation` with `PurrNet.Cheetah`.
5. Do the same in assembly definitions that name `PurrNet.Simulation.Runtime` or another of the package's assemblies.
6. Rename these files, if they exist, and replace `PurrNet.Simulation` with `PurrNet.Cheetah` inside them:
   * `ProjectSettings/PurrSimulationProject.asset` to `PurrCheetahProject.asset`
   * `UserSettings/PurrSimulation.asset` to `PurrCheetah.asset`
7. Open the project. The editor downloads the new `purr` and writes the new generated folder.
{% endtab %}
{% tab title="Godot" %}
1. Upgrade the addon as shown above.
2. In `project.godot`, rename the `[purr]` section to `[cheetah]`.
{% endtab %}
{% tab title="Godot C#" %}
1. Upgrade the addon as shown above.
2. In `project.godot`, rename the `[purr]` section to `[cheetah]`.
3. In your C# scripts and in the `.csproj`, replace `PurrNet.Simulation` with `PurrNet.Cheetah`.
{% endtab %}
{% tab title="Three.js" %}
1. In `package.json` and in your imports, replace `@purrnet/simulation` with `@purrnet/cheetah`.
2. Run `npm install`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Upgrade on a build server

In batch mode, add `-ignoreCompilerErrors` to the game's build, so that it can write the generated folder again:

```
Unity -batchmode -nographics -quit -projectPath <project> -ignoreCompilerErrors -executeMethod PurrNet.Cheetah.Editor.PurrBuild.Batch
```
{% endtab %}
{% endtabs %}

## How versions fit together

Each version of the package, addon or npm packages has one matching `purr`. A released package downloads it the first time it's needed, and the build waits for it.

Each version of `purr` is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`). Projects on different versions don't get in each other's way. A Unity, a Godot and a web project on the same version share one download.

## Next

{% tabs %}
{% tab title="Unity" %}
* [Stay on one version](../unity/installation.md#stay-on-one-version)
* [Use a purr of your own](../unity/installation.md#use-a-purr-of-your-own)
{% endtab %}
{% tab title="Godot" %}
* [Stay on one version](../godot/installation.md#stay-on-one-version)
* [Use a purr of your own](../godot/installation.md#use-a-purr-of-your-own)
{% endtab %}
{% tab title="Godot C#" %}
* [Stay on one version](../godot-csharp/installation.md#stay-on-one-version)
* [Use a purr of your own](../godot-csharp/installation.md#use-a-purr-of-your-own)
{% endtab %}
{% tab title="Three.js" %}
* [Use a purr of your own](../three-js/installation.md#use-a-purr-of-your-own)
* [What the build writes](../three-js/installation.md#what-the-build-writes)
{% endtab %}
{% tab title="Unreal" %}
* [Install the plugin](../unreal/installation.md)
* [Use your own purr](../unreal/installation.md#use-your-own-purr)
{% endtab %}
{% endtabs %}
