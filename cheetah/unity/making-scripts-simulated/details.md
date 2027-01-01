---
description: Every change that Make Simulated makes, the scripts it leaves alone, and how to run it from a terminal.
---

# More about Make Simulated

Start with [Convert scripts you already have](../making-scripts-simulated.md). This page is for looking things up.

## What it changes

| Before | After |
|---|---|
| `MonoBehaviour` | `SimulatedIdentity` |
| `Update` | `[Simulate] void OnTick()` |
| `FixedUpdate`, `LateUpdate` | The same name, with `[Simulate]` |
| `Awake` | `[On<Events.EarlySpawned>] void OnEarlySpawned()` |
| `Start` | `[On<Events.Spawned>] void OnSpawned()` |
| `OnEnable` | `[On<Events.Enabled>] void OnEnabled()` |
| `OnDisable` | `[On<Events.Disabled>] void OnDisabled()` |
| `OnDestroy` | `[On<Events.Destroyed>] void OnDestroyed()` |
| `OnTriggerEnter` and the other touches | The same name, with a mark such as `[On<Events.Touched>]` |
| `Time.deltaTime` | `Match.deltaTime` |
| A line for the screen, such as an animation, a sound or a UI text | The same line, inside `View(() => ...)` |
| A method that a button calls | A `[Command]`, if it changes the match |

If the class has a `FixedUpdate`, or your game has a `LateUpdate`, then `Update` keeps its name too.

Comments, blank lines and everything else in the file stay as they were.

## What runs somewhere else now

The window lists these under **Check who runs these now**:

* **A button's method becomes a command.** It can't return a value any more, because it runs a moment later. If one of your scripts uses the returned value, the method isn't changed, and the window names that script.
* **Your HUD sends a request.** If your HUD calls `unit.SetSelected(true)`, and the match calls that method too, you get a new command, `RequestSetSelected`. Your HUD calls that one instead.
* **A manager's clicks stay on each player's machine.** This is for a class with `Instance = this;`, whose `Update` calls a method when a key or mouse button is pressed. Nobody owns such an object, so in the match it would only read the host's mouse. Its `Update` stays an ordinary one, and the methods it calls become commands.

## What it leaves for you

* **For you to fix:** code that can't run in the match. Each item says what to write instead.
* **Suggestions, not applied:** changes that could make your script behave differently, so you decide. For example, `localPosition` instead of `position`, or `[Local]` for a field that only matters on this machine. Your IDE offers the same fixes.
* **Fields the match can't hold.** Until you change such a field, its value stays in your prefabs and scenes.

If your scripts have compile errors, fix those first.

## Scripts it leaves alone

* `ScriptableObject`s, plain classes and scripts in an `Editor` folder.
* Scripts that are simulated already.
* In a folder, scripts that only show things: those with a camera, a canvas or UI in their fields, those that use `OnGUI`, and camera scripts that follow something in `LateUpdate`. To convert one anyway, select the script itself.

It does convert a script like that if other simulated scripts read it, or if it changes the match itself. The window says why.

A class is always converted together with the classes it extends, and those that extend it.

## If something goes wrong

* **You changed a script while the window was open.** That script isn't written. Press **Port Again**.
* **A new script isn't found.** Let Unity compile it first.

## Convert from a terminal

Open the project in Unity once. Then run this in the project's folder:

```
purr port Assets/Scripts/Player.cs        # shows the changes
purr port Assets/Scripts                  # a whole folder
purr port --write Assets/Scripts          # writes the changes
```

Add `--json` to read the output from a program. The exit code says how it went:

| Exit code | Meaning |
|---|---|
| 0 | There was nothing to change |
| 1 | It failed, or a file wasn't written because it had changed |
| 2 | The command has a mistake |
| 3 | Everything is converted |
| 4 | Something is left for you to fix |
