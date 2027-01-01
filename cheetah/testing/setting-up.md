---
description: Prepare your project once, so a test can use your game's classes and start a match.
---

# Set up a test project

Do this once, before your first test. After that, a test can use your game's classes and start a match.

{% tabs %}
{% tab title="Unity" %}
## 1. Install the Test Framework

A project made from one of Unity's templates has it. Otherwise, open **Window > Package Manager**, choose **+ > Install package by name...** and enter `com.unity.test-framework`.

## 2. Give your scripts an assembly

A test can't use classes from Unity's default assembly. Make one assembly for your game, and one for the tests.

Put your game's scripts in `Assets/Game`, with this file:

{% code title="Assets/Game/Game.asmdef" %}
```json
{
  "name": "Game",
  "references": ["PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "Unity.Mathematics"]
}
```
{% endcode %}

Put your tests in `Assets/Tests`, with this file:

{% code title="Assets/Tests/Tests.asmdef" %}
```json
{
  "name": "Tests",
  "references": ["Game", "PurrNet.Cheetah.Api", "PurrNet.Cheetah.Runtime", "Unity.Mathematics"],
  "optionalUnityReferences": ["TestAssemblies"]
}
```
{% endcode %}

`Unity.Mathematics` is installed with Cheetah. It has `float2` and `float3`, which `devices.mouse.position` and others are.

Add more to `references` in both files if your scripts need it:

| Your game uses | Add |
|---|---|
| Unity UI | `"UnityEngine.UI"` |
| The Input System | `"Unity.InputSystem"` |
| PurrNet Lion | `"PurrNet.Runtime"` |

## 3. Add your scenes to the build

Every scene a test loads must be in **File > Build Profiles > Scene List**.

Now [write your first test](README.md#write-a-small-test).

## If something doesn't work

* **The scene's objects aren't in the match.** This happens when you delete a scene and make it again: the scene list still has the old one. Remove the entry, add the scene again and rebuild.
* **A script sets the scene list, and the old scene stays.** Unity 6000.3 can keep it. Assign an empty array to `EditorBuildSettings.scenes` first, and then the new list.

## The language version

You need this only when a script creates the project and its first compile gives an error for `[On<T>]`.

`[On<T>]` needs a newer C# than Unity uses by default. Cheetah turns it on, but only once it has compiled. To have it from the first compile, put one line in `Assets/csc.rsp`, and in a `csc.rsp` beside each `.asmdef`:

| Unity | The line |
|---|---|
| 6000.5 and newer | `-langversion:11` |
| 6000.4 and older | `-langversion:preview` |
{% endtab %}
{% tab title="Godot / Godot C#" %}
If you turned the Cheetah plugin on in the editor, your project is ready. [Write your first test](README.md#write-a-small-test).

## On a computer that never opens the editor

The editor writes two things into `project.godot` when you turn the plugin on. Commit that file, and a build server has them too. If a script makes your project, write them yourself:

```ini
[autoload]

Purr="*res://addons/purr/runtime/purr_runner.gd"

[editor_plugins]

enabled=PackedStringArray("res://addons/purr/plugin.cfg")
```

## Avoid a crash on the first import

Godot 4.7.2 can crash when it finds the extension during its first import. A build server that starts without a `.godot` folder can run into this.

To avoid it, make the file `.godot/extension_list.cfg` before the import, with this line:

```
res://addons/purr/purr.gdextension
```
{% endtab %}
{% tab title="Three.js" %}
## 1. Let the test read the match

Add this at the end of `src/main.ts`:

{% code title="src/main.ts" %}
```ts
Object.assign(window, {
    sim,
    check: () => sim.entities(Mover).map((m) => ({ mine: m.isOwner, x: m.position.x })),
});
```
{% endcode %}

* `window.check()` gives a test plain values. Add the fields your tests need.
* `window.sim` lets a test wait for a room, pause the match or look at a past tick. Leave it out of the page you publish.

## 2. Install Playwright

Playwright opens your page in a browser and presses the keys.

```bash
npm install -D playwright
npx playwright install chromium
```

Now [write your first test](README.md#write-a-small-test).
{% endtab %}
{% tab title="Unreal" %}
A test starts Play in the editor, so your game's module needs the editor's in an editor build. Add this line to the constructor in `Source/MyGame/MyGame.Build.cs`:

```csharp
if (Target.bBuildEditor) PrivateDependencyModuleNames.Add("UnrealEd");
```

Then put your tests beside your game's code, between these lines, so your packaged game leaves them out:

```cpp
#if WITH_EDITOR && WITH_DEV_AUTOMATION_TESTS
// ...
#endif
```

Your level needs nothing. A test opens it and presses Play, which builds the match as usual.

Now [write your first test](README.md#write-a-small-test).
{% endtab %}
{% endtabs %}

## Next

* [Press keys and read the match](pressing-keys.md): how a test plays the game and checks the result.
* [Run tests from the command line and CI](running-tests.md): on every change, with no window.
