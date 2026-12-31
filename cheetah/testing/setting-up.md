---
description: Prepare your project so a test can use your game's classes and start the match.
---

# Set up a test project

Do this once, before your first test. Afterwards a test can use your game's classes and start the match.

{% tabs %}
{% tab title="Unity" %}
## 1. Install the Test Framework

A project made from one of Unity's templates already has it. Otherwise, open **Window > Package Manager**, choose **+** > **Install package by name...** and enter `com.unity.test-framework`.

You can also add `"com.unity.test-framework": "1.4.6"` to `Packages/manifest.json`. That is the version Unity 6000.0 offers.

## 2. Give your scripts an assembly

Unity puts scripts in `Assembly-CSharp` by default, and a test can't use classes from there. So make two assemblies: one for the game, and one for the tests that uses it. An assembly is a folder of scripts with an `.asmdef` file in it.

Put the game's scripts in `Assets/Game` and the tests in `Assets/Tests`. Then add one of these pairs of files.

**Standalone** (Cheetah without Lion), and no Unity UI:

`Assets/Game/Game.asmdef`:

```json
{
  "name": "Game",
  "references": ["PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "Unity.Mathematics"]
}
```

`Assets/Tests/Tests.asmdef`:

```json
{
  "name": "Tests",
  "references": ["Game", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "Unity.Mathematics"],
  "optionalUnityReferences": ["TestAssemblies"]
}
```

The [arena](../getting-started/arena-shooter.md)'s HUD uses Unity UI. For a standalone arena, add `"UnityEngine.UI"` to `references` in both files.

**With Lion**, and with Unity UI:

`Assets/Game/Game.asmdef`:

```json
{
  "name": "Game",
  "references": ["PurrNet.Runtime", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "Unity.Mathematics", "UnityEngine.UI"]
}
```

`Assets/Tests/Tests.asmdef`:

```json
{
  "name": "Tests",
  "references": ["Game", "PurrNet.Runtime", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "Unity.Mathematics", "UnityEngine.UI"],
  "optionalUnityReferences": ["TestAssemblies"]
}
```

What each reference is for:

* **`PurrNet.Cheetah.Api`**: what simulated scripts use.
* **`PurrNet.Cheetah.Runtime`**: has `PurrRunner`, which a test starts the match with. Plain scripts use it too, for example `PurrRunner.current.room` for a menu's room code.
* **`Unity.Mathematics`**: has `float2` and `float3`, which `devices.mouse.position` and others are. It is installed with Cheetah.
* **`UnityEngine.UI`**: Unity UI. Leave it out if neither assembly uses it.
* **`PurrNet.Runtime`**: supplies `PlayerID` when you use Lion. Standalone projects get `PlayerID` from `PurrNet.Cheetah.Runtime`, so leave this one out. Scripts that name `PlayerID` still need `using PurrNet;`.

## 3. Add your scenes to the build

Every scene a test loads must be in the scene list of **File > Build Profiles**.

You can now write the [smallest test](README.md#the-smallest-test).

## The language version

You need this only if you create the project and its scripts together for a batch run, and the first compile gives errors for `[On<T>]`.

`[On<T>]` needs C#'s preview language version. Cheetah normally adds that option during compilation, unless you've chosen a language version yourself. To set it before the first launch, put `-langversion:preview` on its own line in these files:

* `Assets/csc.rsp`
* a `csc.rsp` beside each `.asmdef`, here `Assets/Game/csc.rsp` and `Assets/Tests/csc.rsp`

Keep any other compiler options in those files. If a file already sets `-langversion:`, review that setting before you change it.

Unity can print the same CS8652 errors several times, or an early `Tundra build failed`, and then recompile successfully in the same run. Check the final result first.

## If a scene's objects aren't in the match

The sign: ticks advance, but every scene object keeps a default entity. Check **File > Build Profiles > Scene List**.

If you deleted a scene and made it again, its path can look right while the list still has the old GUID. `PurrBuild.Batch` reports this as a stale GUID. Remove the entry, add the scene again at the same position and rebuild.

Unity 6000.3 can keep the old GUID when a setup script replaces the list in one assignment. If an editor script sets the list:

1. Prepare the complete new list first. Keep the order and the enabled flags.
2. For the recreated scene, use `new EditorBuildSettingsScene(new GUID(AssetDatabase.AssetPathToGUID(path)), enabled)`.
3. Set `EditorBuildSettings.scenes = System.Array.Empty<EditorBuildSettingsScene>();`, then assign the new list.
{% endtab %}
{% tab title="Godot / Godot C#" %}
If you turned the Cheetah plugin on in the editor, your project is ready. Go on to [Run tests from the command line and CI](running-tests.md), which builds the game and runs the test.

## On a machine that never opens the editor

Turning the plugin on in the editor writes two things into `project.godot`. For a CI runner or a fresh checkout without them, write them yourself:

```
[autoload]

Purr="*res://addons/purr/runtime/purr_runner.gd"

[editor_plugins]

enabled=PackedStringArray("res://addons/purr/plugin.cfg")
```

`Purr` is the autoload node that runs the match on this machine.

If you also write Input Map actions by hand, write them as `move_left={...}`, with no quotes around the name. Godot ignores a quoted one.

## Avoid a crash on the first import

Godot 4.7.2 can crash when it discovers the extension during import. To avoid it, let Godot load the extension at startup:

1. Create the project's `.godot` directory if it isn't there.
2. Put `res://addons/purr/purr.gdextension` on its own line in `.godot/extension_list.cfg`, if it's missing. Keep any other extensions listed there.

Do this again whenever CI starts with an empty cache.
{% endtab %}
{% tab title="Three.js" %}
## 1. Let the test read the match

Add a few lines to the page. The URL then says what the page should do: check for desyncs, host a room or join one. `window.check()` gives the test plain values to read.

{% code title="main.ts" %}
```ts
import * as THREE from "three";
import { Session } from "@purrnet/cheetah";
import { Simulation } from "@purrnet/three";
import { game } from "./game/game.js";
import { Runner } from "./runner.js";

const canvas = document.querySelector<HTMLCanvasElement>("#game")!;
const renderer = new THREE.WebGLRenderer({ canvas });
renderer.setSize(canvas.clientWidth, canvas.clientHeight, false);
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(50, canvas.clientWidth / canvas.clientHeight, 0.1, 100);

// Test hooks: ?desync checks every tick, ?host opens a room, ?join=CODE joins one, ?relay=ws://... meets on that relay
const params = new URLSearchParams(location.search);
const relay = params.get("relay");
export const sim = await Simulation.load(game, {
    scene,
    canvas,
    start: true,                       // a match of this page's own, unless ?join joins one
    desyncCheck: params.has("desync"),
    timeTravel: { keepSeconds: 10 },   // the last ten seconds kept for time travel, from the first tick
    ...(relay ? { relay, hosting: "player-hosted" } : {}),
});
// Simulation.load handles ?host and ?join=CODE. Only a custom invite needs a manual join.
const invite = params.get("invite");
if (invite && !params.has("join") && !params.has("host")) Session.join(invite);

// What a test reads: plain values, as of the last frame
let frames = 0;
Object.assign(window, {
    // Test build only. A test can inspect an agreed past tick while frames keep running.
    sim,
    check: () => ({
        frames,
        status: sim.status,
        runners: sim.entities(Runner).map((r) => ({ x: r.position.x, z: r.position.z, mine: r.isOwner })),
        joined: Runner.joined,
    }),
});

renderer.setAnimationLoop(() => {
    sim.frame();
    frames++;
    renderer.render(scene, camera);
});
```
{% endcode %}

What the test can read:

* `sim.entities(Runner)` gives each runner's fields, `position`, `owner` and `isOwner`, as of the last frame.
* `Runner.joined` reads a `static` field, through the class.
* `sim.status` describes this machine: `state` (whether it is in a match), `player` (its number, from 1), `server` (whether it is the host) and `room` (the room's code).

`desyncCheck: true` turns on [the desync check](desync-check.md). It runs every tick twice, and reports a field that came out differently as an error in the console.

## 2. Install Playwright

```bash
npm install -D playwright
npx playwright install chromium
```

The test starts Vite's development server itself, the one `npm run dev` runs. It builds the game, and a new project's rooms open on its pages with nothing to set up.

To test a built page instead (`npm run build`, then `npx vite preview`), its rooms need a [linked project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release) or [a relay of your own](two-machines.md).

You can now write the [smallest test](README.md#the-smallest-test).

## Details

* Check `sim.status.state` first. A connected player can have `reason === "left"`.
* Use `Session.onDisconnected` to catch a player who left or a refused open. After a refused open, the host can still be playing a match of its own.
* `window.sim` lets a test inspect an agreed past tick while frames keep running. Expose it in a test build only.

{% hint style="warning" %}
If a test calls an `@dev` command, every machine needs a debug simulation. `vite build --mode test` sets only Vite's environment, and Cheetah still makes a distribution build. The call then passes TypeScript's checks, but fails in the browser with "is not a function".

In the test configuration, set `mode: "debug"` in the existing `purr({ ... })` options. Keep the normal build separate. See [Cheats and developer tools](../simulated-code/developer-tools.md#which-builds-have-the-console).
{% endhint %}
{% endtab %}
{% tab title="Unreal" %}
## 1. Make a module for the tests

Unreal's Automation tests live in a C++ module. Give them an editor module of their own, beside the game's, so the shipped game doesn't contain them. For the Arena sample:

{% code title="Source/PurrArenaCheck/PurrArenaCheck.Build.cs" %}
```csharp
using UnrealBuildTool;

public class PurrArenaCheck : ModuleRules
{
	public PurrArenaCheck(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
		PrivateDependencyModuleNames.AddRange(new[] { "Core", "CoreUObject", "Engine", "ImageCore", "InputCore", "Purr", "PurrArena", "Slate", "SlateCore", "UnrealEd" });
	}
}
```
{% endcode %}

It needs three modules in particular:

* your game's module, to use its classes, such as `AHero`
* `Purr`
* `UnrealEd`, to start Play in the editor

## 2. List it in the project

Add it to `Modules` in the `.uproject`, as an editor module:

```json
{ "Name": "PurrArenaCheck", "Type": "Editor", "LoadingPhase": "Default" }
```

## 3. Let the test see your classes

The game's module must export the classes a test reads. The sample declares its classes with `PURRARENA_API` for that.

You don't add anything to a level. A test opens the level and starts Play in the editor. That builds the match from the level and its simulated Actors, as pressing **Play** does.

You can now write the [smallest test](README.md#the-smallest-test).
{% endtab %}
{% endtabs %}

## Next

* [Press keys and read the match](pressing-keys.md): how a test plays the game and checks the result.
* [Run tests from the command line and CI](running-tests.md)
