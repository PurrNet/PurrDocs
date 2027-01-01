---
description: Run your tests with a few commands and no window, on your PC or on a build server after every change.
---

# Run tests from the command line and CI

These commands run your tests with no window. A *CI* job, which runs on a server after every change, uses the same ones.

{% tabs %}
{% tab title="Unity" %}
Build the match first, then run the tests. `Unity` is your editor's program:

```bash
Unity -batchmode -nographics -quit -projectPath . -executeMethod PurrNet.Cheetah.Editor.PurrBuild.Batch
Unity -batchmode -nographics -projectPath . -runTests -testPlatform PlayMode -testResults results.xml
```

* The first command prints the mistakes in your simulated scripts, and exits with 1 if there are any.
* The second exits with 2 if a test fails. `results.xml` says which.

Does a script of yours create scenes or prefabs? Run it before the first command.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Add a build script

Play builds the match for you, but a command line doesn't. This script does it:

{% code title="tests/build_game.gd" %}
```gdscript
extends SceneTree


func _initialize() -> void:
	var build := PurrBuild.new()
	var ok := build.run(true)
	for problem in build.diagnostics:
		printerr(PurrDock.line_of(problem))
	if not ok and build.diagnostics.is_empty():
		printerr("The build failed. " + build.output)
	quit(0 if ok and build.diagnostics.is_empty() else 1)
```
{% endcode %}

It prints the mistakes in your simulated scripts, and exits with 1 if there are any.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Run the commands

In your project's folder. `godot` is your Godot program:

```bash
godot --headless --path . --import
godot --headless --path . --script res://tests/build_game.gd
godot --headless --path . --script res://tests/test_move.gd
```

Stop at the first one that fails.
{% endtab %}
{% tab title="Godot C#" %}
## Run the commands

In your project's folder. `godot` is your Godot program, the .NET edition:

```bash
dotnet build -warnaserror
godot --headless --path . --import
godot --headless --path . --script res://tests/build_game.gd
godot --headless --path . --script res://tests/test_move.gd
```

Keep this order, and stop at the first one that fails.
{% endtab %}
{% tab title="Three.js" %}
A test is a Node script, so running it is one command. A build server also needs the packages and the browser:

```bash
npm ci
npx playwright install --with-deps chromium
node tests/play.mjs
```

The script exits with 1 when it throws an error.

A server often has no graphics card. Let the browser draw without one:

```js
const browser = await chromium.launch({ args: ["--mute-audio", "--enable-unsafe-swiftshader"] });
```

To see what the page shows, save a picture with `await page.screenshot({ path: "page.png" })`.
{% endtab %}
{% tab title="Unreal" %}
Build your C++ first. On Windows, from the engine's `Engine/Build/BatchFiles` folder:

```
Build.bat MyGameEditor Win64 Development -Project=C:\MyGame\MyGame.uproject -WaitMutex
```

Then run every test whose name starts with `MyGame`:

```
UnrealEditor-Cmd C:\MyGame\MyGame.uproject -ExecCmds="Automation RunTests MyGame; Quit" -TestExit="Automation Test Queue Empty" -RenderOffScreen -unattended -nosound -log
```

The log has `Result={Success}` or `Result={Fail}` for each test. Add `-ReportExportPath=<folder>` to get the results as JSON.

A test starts Play, and that builds the match. The first time on a computer, it downloads `purr`, the program that does this.
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **Always build first in CI.** Tests build the match too, but a new simulated class or field works only after Unity starts again.
* **You can check a rule without Unity.** [Run your game without Unity](../unity/run-without-unity.md) takes a second.
* **[When a test run fails](running-tests/details.md)** explains the messages Unity can print.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Build again after you change a script, scene or resource.** If you forget, the test stops and says what changed. A change in the test itself needs no build.
* **Give each command a time limit in CI, and read its output.** Godot can exit with 0 after a script error, so look for `SCRIPT ERROR:` and for your `PASS`.
* **A test with one player can run faster.** Add `--fixed-fps 120` before `--script`, and Godot doesn't wait for the clock. Leave it out for tests with two players.
* **Does Godot crash or hang?** See [When a test run fails](running-tests/details.md).
{% endtab %}
{% tab title="Three.js" %}
* **Let errors in the page fail the test**, as [the first test](README.md#write-a-small-test) does. With [the desync check](desync-check.md) on, that includes code that doesn't give every player the same result.
* **The match needs a browser.** It can't run in Node alone.
{% endtab %}
{% tab title="Unreal" %}
* **In CI, read the log, and not only the exit code.** Let the job fail on any `LogPurr: Error` or `LogPurr: Warning`.
* **To use your own copy of `purr`**, set the `PURR` environment variable, or **Editor Preferences > Plugins > PurrNet Cheetah > Purr Path**.
{% endtab %}
{% endtabs %}

## Next

* [Test with two players](two-machines.md): a host and a guest in one test.
* [Find a desync](desync-check.md): when a character snaps back or a shot vanishes.
