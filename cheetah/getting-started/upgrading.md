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

You can do this with the editor open. You may see an error in the generated folder for a moment, when it names a type the new package doesn't have. An example is `CS0234: The type or namespace name 'PurrMeshAttribute' does not exist`. The editor writes the folder again and Unity compiles it. You don't need to do anything.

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

A match no longer starts by itself as a level loads. It starts when [something starts it](../multiplayer/where-a-match-is-played.md#what-starts-a-match): your code, or a setting that does it for you while you test. Without either, pressing Play starts no match and spawns no player.

{% tabs %}
{% tab title="Unity" %}
* **A scene with no runner** used to play alone. Add **GameObject > PurrNet Cheetah > Runner**, which starts a match when you press Play. Or call `Session.Start()`.
* **A runner with both start flags on None** used to play alone too. It now waits for your code: `Session.Start()`, `Session.Open()` or a join. `Session.Open()` starts a match if there is none, so a menu needs no `Session.Start()` before it.
* **A menu's Play button** that only loads a level now calls `Session.Start()` first: [Open the game in a menu](../world/scenes.md#open-the-game-in-a-menu).
* **Tests** that make a `PurrRunner` call `Session.Start()` after it.
* **[Hosting Mode](../multiplayer/README.md#hosting-mode)** has two more choices, **Dedicated Server** and **Single Player**. A game that calls `Session.Connect` to reach your server works as before.
* **With Lion's `NetworkManager`,** its own start flags decide, as before. `StartServer()` now runs the match with no player on that machine. For a host who plays, call `StartHost()`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **The main scene** used to play alone. The start flags in **Project Settings > Cheetah > Testing** now start a match, and they are on by default. A game you run from the editor meets the others on this computer in a test room.
* **If your menu decides,** untick the flags and call `Session.start()`, `Session.open()` or `Session.join(code)` (in C#, `Start`, `Open` and `Join`). `Session.open()` starts a match if there is none.
* **Leaving a match** used to start one of this machine's own. It now leaves you in none. If the game should go on alone, call `Session.start()` after it.
* **A test you run with `--script`** calls `Session.start()` itself.
* **[Hosting Mode](../multiplayer/README.md#hosting-mode)** has two more choices, **Dedicated Server** and **Single Player**.
{% endtab %}
{% tab title="Three.js" %}
* **`Simulation.load`** used to start a match of the page's own. To keep that, add `start: true` to its options. Or let your menu call `Session.start()`, `Session.open()` or `Session.join(code)`. `Session.open()` starts a match if there is none.
* **[`hosting`](../multiplayer/README.md#hosting-mode)** has two more choices, `"dedicated-server"` and `"single-player"`.
{% endtab %}
{% tab title="Unreal" %}
* **A level** used to play alone. The start flags in **Project Settings > Plugins > PurrNet Cheetah**, under **Testing**, now start a match, and they are on by default. Play and a Standalone Game meet in a test room of this computer.
* **If your menu decides,** clear the flags and call `Start`, `Open` or `Join` on `UPurrMatch` (in a Blueprint, **Start** of **Purr Match**, **Open Match** or **Join Match**). `Open` starts a match if there is none.
* **A menu's Play button** that only opens a level now starts a match first: [Open a level from a menu](../world/scenes.md#open-a-level-from-a-menu).
* **[Hosting Mode](../multiplayer/README.md#hosting-mode)** has two more choices, **Dedicated Server** and **Single Player**.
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
3. Delete the folder `Packages/dev.purrnet.simulation.generated`. If you leave it, the project doesn't compile (`CS0234: The type or namespace name 'Simulation' does not exist in the namespace 'PurrNet'`).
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
## When the generated folder doesn't compile

The editor writes C# for your game's types into `Packages/dev.purrnet.cheetah.generated` ([What purr writes](../unity/installation.md#what-purr-writes)). After an upgrade, that folder can stop compiling until `purr` writes it again. The editor usually fixes this for you. Use this section when it doesn't.

### The Console says why

While one script doesn't compile, Unity loads none of your project's scripts. When the editor can't fix the folder, the Console shows one error that says why:

| It says | What to do |
|---|---|
| `... doesn't compile with dev.purrnet.cheetah 0.1.0 (...), and purr (<its path>, built by <its version>) wrote it again as it was ... this purr and the package don't fit` | The editor uses a `purr` that doesn't match this package. Give the path of the right one in **Project Settings > PurrNet Cheetah** (or `PURR_COMMAND`). The folder is written again as soon as it is there. |
| `... doesn't compile (...) ... turn on Build while editing ... or run purr unity ...` | Turn on **Build while editing** in **Project Settings > PurrNet Cheetah**, or run the command it gives in your project's folder. |
| `... doesn't compile (...) ... which purr writes again as soon as it is found. The purr command isn't found ...` | Give the path of `purr`, as the message says. |
| `<a file> doesn't compile, and it is in Packages/dev.purrnet.cheetah.generated ... but purr didn't write it` | One of your files is in the generated folder. Move it into `Assets`, or delete it. |

### You opened a project that doesn't compile

Cheetah's editor code can't run before Unity has compiled it, so you only see Unity's own error, which names a file in the generated folder. Fix it in one of two ways:

* **Write the folder again.** Run this in the project's folder, with the `purr` built from the package's sources:

```
purr unity Assets -o Library/Purr --assets Assets --dev
```

* **Delete `Packages/dev.purrnet.cheetah.generated`.** This works if none of your own scripts names your game's types. The project then compiles without the folder, and the editor writes it again.

The first lines of the file Unity names say the same.

If Unity offers Safe Mode, leave it, or run the command first. Safe Mode runs no code of your project or its packages, so it can't write the folder.

### On a build server

In batch mode, add `-ignoreCompilerErrors` to the game's build:

```
Unity -batchmode -nographics -quit -projectPath <project> -ignoreCompilerErrors -executeMethod PurrNet.Cheetah.Editor.PurrBuild.Batch
```

Unity then loads Cheetah's editor code, and the build writes the folder again. The next launch compiles it. Without the option, Unity stops at the first compile with `Scripts have compiler errors.` and runs nothing of the package.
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
