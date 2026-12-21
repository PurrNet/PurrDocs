---
description: Prepare a Cheetah project so automated tests can reach your game's code and start its match.
---

# Setting up a project for tests

Before a test can play your match, the project needs a little preparation: the test has to be able to see your game's
classes, and the match has to be able to start without you pressing anything. What that means depends on your
engine.

{% tabs %}
{% tab title="Unity" %}
## The Test Framework

Tests run on the Unity Test Framework. A project made from one of Unity's templates already has it. A minimal project
adds it: open **Window > Package Manager**, choose **+** > **Install package by name...** and enter
`com.unity.test-framework`. You can also add `"com.unity.test-framework": "1.4.6"` to `Packages/manifest.json`; that's
the version Unity 6000.0 offers.

## The assemblies

A test assembly can't name the classes in `Assembly-CSharp`, which is where Unity puts scripts by default. So the
game's scripts go into an assembly of their own: a folder with the scripts and an `.asmdef` file. The tests get a
second assembly that references the first.

`Assets/Game/Game.asmdef`:

```json
{
  "name": "Game",
  "references": ["PurrNet.Runtime", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "UnityEngine.UI"]
}
```

`Assets/Tests/Tests.asmdef`:

```json
{
  "name": "Tests",
  "references": ["Game", "PurrNet.Runtime", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "UnityEngine.UI"],
  "optionalUnityReferences": ["TestAssemblies"]
}
```

Here is what each reference is for:

- **`PurrNet.Cheetah.Api`** is what simulated scripts use.
- **`PurrNet.Cheetah.Runtime`** has the `PurrRunner`, which a test starts the match with. Plain scripts of the game
  read it too, for example `PurrRunner.current.room` for a menu's room code.
- **`PurrNet.Runtime`** supplies `PlayerID` when you use Cheetah with PurrNet Lion, whose assembly it is.
- **`UnityEngine.UI`** is there because the arena's HUD uses Unity UI. Leave it out if neither assembly uses it.

For a standalone project (Cheetah on its own, without Lion) and without Unity UI, the two files can be
smaller. Save the first under `Assets/Game` and the second under `Assets/Tests`, alongside the scripts they compile.

```json
{
  "name": "Game",
  "references": ["PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime"]
}
```

```json
{
  "name": "Tests",
  "references": ["Game", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime"],
  "optionalUnityReferences": ["TestAssemblies"]
}
```

Standalone projects get `PlayerID` from `PurrNet.Cheetah.Runtime`. You can leave `PurrNet.Runtime` out of both lists,
but scripts that name `PlayerID` still need `using PurrNet;`. Include `PurrNet.Runtime` when Lion supplies
`PlayerID`.

## The language version

Cheetah's `[On<T>]` attribute needs the C# preview language version. Normally Cheetah adds that option during
compilation, unless you've chosen a language version yourself.

If you create the project and its scripts together for a batch run, you can avoid first-compile errors for `[On<T>]`
by setting it up front. Before launching Unity, put `-langversion:preview` on its own line in `Assets/csc.rsp`, and in
a `csc.rsp` beside each game or test `.asmdef` (`Assets/Game/csc.rsp` and `Assets/Tests/csc.rsp` here). Keep any other
compiler options in those files. If a file already sets `-langversion:`, review that setting before changing it.

Unity can print the same CS8652 errors several times before it recompiles successfully in the same run. Check the
final result before treating an early `Tundra build failed` as a failed test run.

## The scene list

The scenes a test loads must be in the build's scene list (**File > Build Profiles**).

If ticks advance but every scene object keeps a default entity, check **File > Build Profiles > Scene List**. If you
deleted and recreated the scene, its path can still look right while the list holds its old GUID. When
`PurrBuild.Batch` reports a stale GUID, remove the entry, add the scene again at the same position and rebuild.

Unity 6000.3 can keep the old GUID if a setup script replaces the list in one assignment. If you set the list from an
editor script:

1. Prepare the complete replacement list first, preserving the order and the enabled flags.
2. For the recreated scene, use `new EditorBuildSettingsScene(new GUID(AssetDatabase.AssetPathToGUID(path)), enabled)`.
3. Set `EditorBuildSettings.scenes = System.Array.Empty<EditorBuildSettingsScene>();`, then assign the prepared list.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Set up the project without the editor

Turning the Cheetah plugin on in the editor writes two things into `project.godot`. On a machine that never opens the
editor (a CI runner, a fresh checkout), write them yourself:

```
[autoload]

Purr="*res://addons/purr/runtime/purr_runner.gd"

[editor_plugins]

enabled=PackedStringArray("res://addons/purr/plugin.cfg")
```

`Purr` is the autoload node that runs the match on this machine.

If you write Input Map actions into `project.godot` by hand, write them as `move_left={...}`, with no quotes around the
name. Godot ignores a quoted one.

## Before the first import on Godot 4.7.2

Create the project's `.godot` directory if needed, and put `res://addons/purr/purr.gdextension` on its own line in
`.godot/extension_list.cfg` if it's missing. Keep any other extensions listed there. This lets Godot load the
extension at startup, and avoids a crash when Godot discovers the extension during import. Repeat this setup if CI
starts with an empty cache.

## Next

Tests run against a built simulation, and Godot needs a few commands to import, build and test in order.
[Running tests from the command line and CI](running-tests.md) has the build script and the full command chain.
{% endtab %}
{% tab title="Three.js" %}
## 1. Let the test read the match

A test reads the match from the page, so add a few lines to the page itself. The URL says what this page should do
(check for desyncs, host a room, join one), and `window.check()` gives the test plain values to read.

{% code title="main.ts" %}
```ts
import * as THREE from "three";
import { Session } from "@purrnet/cheetah";
import { Simulation } from "@purrnet/three";
import { game } from "./game/game.js";
import { Runner } from "./runner.js";

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 100);
const renderer = new THREE.WebGLRenderer();
renderer.setSize(innerWidth, innerHeight);
document.body.append(renderer.domElement);

// Test hooks: ?desync checks every tick, ?host opens a room, ?join=CODE joins one, ?relay=ws://... meets on that relay
const params = new URLSearchParams(location.search);
const relay = params.get("relay");
export const sim = await Simulation.load(game, {
    scene,
    canvas: renderer.domElement,
    desyncCheck: params.has("desync"),
    timeTravel: { keepSeconds: 10 },   // the last ten seconds kept for time travel, from the first tick
    ...(relay ? { relay } : {}),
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

- `sim.entities(Runner)` gives each runner's fields, `position`, `owner` and `isOwner`, as of the last frame.
- A class's `static` fields are read through the class: `Runner.joined`.
- `sim.status` says whether this machine is in a match (`state`), which player it is (`player`, from 1), whether it
  is the host (`server`) and the room's code (`room`). Check `state` first. A connected player can have
  `reason === "left"`. Use `Session.onDisconnected` to catch a departure or a refused open, which can leave the host
  playing solo.
- `desyncCheck: true` turns on [the desync check](desync-check.md): every tick runs twice, and a field that comes out
  differently is reported as an error in the console. A test that fails on console errors, as the
  [smallest test](README.md#the-smallest-test) does, then fails on code that isn't the same on every machine.
- `window.sim` is exposed for tests that inspect an agreed past tick while frames keep running. Expose it in a test
  build only.

## 2. Build and serve it

```bash
npm install -D playwright
npx playwright install chromium
npm run build
```

The test serves `dist/` with Vite's own preview server, to which `@purrnet/vite` adds the headers the game's
WebAssembly needs. `npm run dev` works as well, and rebuilds as you save.

{% hint style="warning" %}
If a test calls an `@dev` command, use a debug simulation on every peer. `vite build --mode test` sets Vite's
environment, but Cheetah still defaults to a distribution build, so the call can pass TypeScript's checks and then
fail with "is not a function" in the browser. In the test configuration, set `mode: "debug"` in the existing
`purr({ ... })` options, and keep the normal build separate. See
[Cheats and developer tools](../simulated-code/developer-tools.md#which-builds-have-the-console).
{% endhint %}
{% endtab %}
{% tab title="Unreal" %}
## A module for the tests

Unreal's Automation tests live in a C++ module. Give them an editor module of their own, beside the game's, so that
the shipped game doesn't carry them. It needs your game's module (to name its classes, such as `AHero`), `Purr`, and
`UnrealEd` for starting Play in the editor. For the Arena sample:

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

List the module in the `.uproject`'s `Modules`, as an editor module:

```json
{ "Name": "PurrArenaCheck", "Type": "Editor", "LoadingPhase": "Default" }
```

The game's module must make the classes a test reads visible to it. The sample's classes are declared with
`PURRARENA_API` for that.

## The match starts on Play

There's nothing to add to a level for the match: starting Play in the editor builds the match from the level that's
open and its simulated Actors, as pressing **Play** does. A test opens the level first.
{% endtab %}
{% endtabs %}

## Next

With the project set up, [Pressing keys and reading the match](pressing-keys.md) explains how a test drives the match
and checks what happened.
