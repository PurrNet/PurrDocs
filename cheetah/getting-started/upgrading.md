---
description: Move a project to a new version of Cheetah, or from PurrNet Simulation, and fix a generated folder that no longer compiles.
---

# Upgrading

Cheetah comes in two parts that go together: the package (or addon, or npm packages) you install in your project, and `purr`, the program that builds your game. Each version of the package fits one version of `purr`. A released package downloads its own `purr` the first time it's needed, and the build waits for it.

Each version of `purr` is kept in its own folder under your local application data (`PurrNet/Cheetah/purr/`). Projects on different versions don't get in each other's way, and a Unity, a Godot and a web project on the same version share one download.

So upgrading is mostly a matter of moving the package to the new version: the right `purr` follows by itself.

## Moving to a new version

{% tabs %}
{% tab title="Unity" %}
Update the package version in the Package Manager (or its tag in `Packages/manifest.json`). The editor fetches the new version's `purr`, builds the game with it, and writes `Packages/dev.purrnet.cheetah.generated` again, as the new package needs it.

If the editor was open while you upgraded, it does the same by itself. Where the generated folder no longer compiles (it names a type the new package doesn't have, for example `CS0234: The type or namespace name 'PurrMeshAttribute' does not exist`), the editor has `purr` write the folder again, Unity compiles it, and your scripts load. You don't need to do anything.

{% hint style="warning" %}
If you set `PURR_COMMAND` or a custom path in **Project Settings > PurrNet Cheetah**, update it to the matching version, or clear it so the package uses its own.
{% endhint %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Close Godot.
2. Delete `addons/purr`.
3. Copy the new version's `addons/purr` in its place.
4. Open the project. The addon fetches the new version's `purr`.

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

The next build fetches the new version's `purr` and writes `src/game` again.

{% hint style="warning" %}
If you set `PURR_COMMAND` or `purr({ purr })`, update it to the matching version, or take it out so the plugin uses its own.
{% endhint %}
{% endtab %}
{% endtabs %}

## From PurrNet Simulation (0.15 and older)

Cheetah used to be called PurrNet Simulation. Coming from it, a few names change once, by hand.

{% tabs %}
{% tab title="Unity" %}
The package was called `dev.purrnet.simulation`, and its C# namespace `PurrNet.Simulation`. Your scenes and prefabs keep working as they are. Close Unity, and in the project's folder:

1. In `Packages/manifest.json`, replace the `dev.purrnet.simulation` line with `"dev.purrnet.cheetah": "https://github.com/PurrNet/Cheetah-Unity.git"`.
2. Delete the folder `Packages/dev.purrnet.simulation.generated`. Left there, it stops the project from compiling (`CS0234: The type or namespace name 'Simulation' does not exist in the namespace 'PurrNet'`).
3. In your scripts, replace `PurrNet.Simulation` with `PurrNet.Cheetah`. An assembly definition that names `PurrNet.Simulation.Runtime`, or another of the package's assemblies, needs the same.
4. Rename `ProjectSettings/PurrSimulationProject.asset` to `PurrCheetahProject.asset`, and `UserSettings/PurrSimulation.asset` to `PurrCheetah.asset`, where they exist. Replace `PurrNet.Simulation` with `PurrNet.Cheetah` inside them too.

Then open the project. The editor fetches the new `purr` and writes the new generated folder.
{% endtab %}
{% tab title="Godot" %}
Upgrade the addon as above, then rename the `[purr]` section of `project.godot` to `[cheetah]`.
{% endtab %}
{% tab title="Godot C#" %}
Upgrade the addon as above, then:

1. Rename the `[purr]` section of `project.godot` to `[cheetah]`.
2. Replace `PurrNet.Simulation` with `PurrNet.Cheetah` in your C# scripts and in the `.csproj`.
{% endtab %}
{% tab title="Three.js" %}
Replace `@purrnet/simulation` with `@purrnet/cheetah` in `package.json` and in your imports, then run `npm install`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## When the generated folder doesn't compile

The editor writes the C# of your game's types into `Packages/dev.purrnet.cheetah.generated` ([What purr writes](../unity/installation.md#what-purr-writes)). After an upgrade, that folder can stop compiling until `purr` writes it again. Usually the editor does that by itself, as described above. This section is for when it can't.

Unity loads none of your project's scripts while one doesn't compile, and that includes the package's own editor code. When the editor can't mend the folder by itself, the Console says why, as an error, once:

| It says | What to do |
|---|---|
| `... doesn't compile with dev.purrnet.cheetah 0.1.0 (...), and purr (<its path>, built by <its version>) wrote it again as it was ... this purr and the package don't fit` | The `purr` the editor uses is not the one built with this package. Name the right one in **Project Settings > PurrNet Cheetah** (or `PURR_COMMAND`): the folder is written again as soon as it is there. |
| `... doesn't compile (...) ... turn on Build while editing ... or run purr unity ...` | Turn on **Build while editing** in **Project Settings > PurrNet Cheetah**, or run the command it gives in your project's folder. |
| `... doesn't compile (...) ... which purr writes again as soon as it is found. The purr command isn't found ...` | Name `purr` as the sentence says. |
| `<a file> doesn't compile, and it is in Packages/dev.purrnet.cheetah.generated ... but purr didn't write it` | A file of yours is in `purr`'s folder: move it into `Assets`, or delete it. |

### Opening a project whose folder doesn't compile

Here nothing of the package can run before Unity has compiled it, so nothing is said in the Console. Unity's own error names a file in the folder, and that file's first lines say what to run. Run it in the project's folder, with the `purr` built from the package's sources:

```
purr unity Assets -o Library/Purr --assets Assets --once --dev
```

Or delete `Packages/dev.purrnet.cheetah.generated`, where none of your own scripts names your game's types: the project then compiles without it, and the editor writes it again.

Unity offers Safe Mode when a project doesn't compile. Safe Mode runs no code of your project or its packages, so it can't write the folder either: leave it, or run the command first.

### On a build server

Where Unity runs in batch mode, add `-ignoreCompilerErrors` to the game's build. Unity then loads the package's editor code, which compiles, the build writes the folder again, and the next launch compiles it.

```
Unity -batchmode -nographics -quit -projectPath <project> -ignoreCompilerErrors -executeMethod PurrNet.Cheetah.Editor.PurrBuild.Batch
```

Without it, Unity stops at the first compile with `Scripts have compiler errors.` and runs nothing of the package.
{% endtab %}
{% endtabs %}

## Read next

{% tabs %}
{% tab title="Unity" %}
[Installation for Unity](../unity/installation.md): pinning a version, using a `purr` of your own, and what `purr` writes.
{% endtab %}
{% tab title="Godot" %}
[Installation for Godot](../godot/installation.md): pinning a version, using a `purr` of your own, and what `purr` writes.
{% endtab %}
{% tab title="Godot C#" %}
[Installation for Godot C#](../godot-csharp/installation.md): pinning a version, using a `purr` of your own, and what `purr` writes.
{% endtab %}
{% tab title="Three.js" %}
[Installation for Three.js](../three-js/installation.md): using a `purr` of your own, and what the build writes.
{% endtab %}
{% endtabs %}
