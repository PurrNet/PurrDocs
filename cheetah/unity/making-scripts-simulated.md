---
description: Turn existing MonoBehaviours into simulated classes with Make Simulated or purr port, and see what it changes and what it leaves for you.
---

# Making your scripts simulated

A script becomes part of the match when its class derives from `SimulatedIdentity` instead of `MonoBehaviour`. Changing that one word by hand is enough to start. What the simulation then asks of the script is mostly mechanical: a mark on each of Unity's messages, `partial` on a class with lines that only show things, a button's method made into a command.

**Make Simulated** does those changes for you. It shows you every change before it writes anything, and lists what it left for you, in the same words the simulation's errors use. Use it when you have a game, or part of one, written as ordinary Unity scripts and want it in the match.

## Making scripts simulated in the editor

Choose the scripts, then ask for it in either of two places:

* **Project window**: select scripts or folders, then right-click > **PurrNet Cheetah > Make Simulated...**. The same item is in the **Assets** menu.
* **Inspector**: a component's ⋮ menu > **Make Simulated...**, for that component's script.

A window opens with what would change. **Nothing is written until you press Apply.** Then the scripts are written, Unity compiles them as after any edit, and the Console says what was written.

If you change a script while the window is open, that script is not written, and the window says so. Press **Port Again** to see it as it is now.

## From a terminal

`purr port` does the same at the project's folder. The project must have been opened in Unity at least once, because the porter compiles your scripts the way Unity's last compile did, with its references and defines.

```
purr port Assets/Scripts/Player.cs        # shows the changes, writes nothing
purr port Assets/Scripts                  # every script in the folder and under it
purr port --write Assets/Scripts          # writes them
```

`--json` gives the same output as data. `purr port` ends with:

| Exit code | Meaning |
|---|---|
| 0 | There was nothing to do |
| 3 | It ported everything, with nothing left for you |
| 4 | Something is left for you |
| 1 | It failed, or a file changed on disk wasn't written |
| 2 | A mistake in the command |

## What it does

The porter runs these steps in order.

### 1. Which classes

It takes each `MonoBehaviour` of the scripts you chose, together with the classes it derives from and the ones in your project that derive from it, because a line of classes is simulated as a whole. `MonoBehaviour` becomes `SimulatedIdentity`, and `using PurrNet.Cheetah;` is added. A script brought in because of the line is listed with the reason.

### 2. Marks and names

Each of Unity's six lifecycle messages gets the simulation's mark and a new name, so that Unity doesn't call it on its own:

| Unity's message | Becomes |
|---|---|
| `Update` | `[Simulate] void OnTick()` |
| `Awake` | `[On<Events.EarlySpawned>] void OnEarlySpawned()` |
| `OnEnable` | `[On<Events.Enabled>] void OnEnabled()` |
| `Start` | `[On<Events.Spawned>] void OnSpawned()` |
| `OnDisable` | `[On<Events.Disabled>] void OnDisabled()` |
| `OnDestroy` | `[On<Events.Destroyed>] void OnDestroyed()` |

`FixedUpdate`, `LateUpdate` and the collision and trigger messages keep Unity's names and are marked (`[Simulate] void LateUpdate()`). So does an `Update` in a class that has either of the first two, or in a game with a `LateUpdate`; the window says why for that line.

One `Update` is left as plain C#: the `Update` of a class there is one of for the whole match (it keeps `Instance = this;`), where all it does to the match is call the class's own methods when a key or a mouse button goes down, such as `if (Input.GetMouseButtonDown(0)) TryBuildAt(hit.point);`.

Here is why. Marked, that `Update` would read the devices of the player who owns the object, and no player owns an object that belongs to the whole match, so every machine would follow the host's clicks. Left plain, each player's machine reads its own devices, and the methods it calls become commands in step 4, handed what the click gave.

{% hint style="warning" %}
**This changes who runs the code.** It is listed in the window under "Check who runs these now". Where one of those commands can't be made, `Update` is marked like any other, and the window says why.
{% endhint %}

### 3. `partial`

A class with a View (step 7) or a raise of an event gets `partial`. Each of those runs as plain C# in a part of the class made for you, which needs the class to be `partial`.

### 4. Commands

A method that changes the match's state, and that nothing in the match calls (a button's handler, a UnityEvent's, or the plain `Update` from step 2), becomes a `[Command]`: sent to the server and run there for the player who pressed it.

{% hint style="warning" %}
**This changes who runs the code**, so the window lists each command separately, under "Check who runs these now", with who calls it.
{% endhint %}

A command returns nothing, because the server runs it later. A value the method returned that no script reads is dropped. Where a script does read it, the method is not made a command, and the window names the script.

### 5. Commands for the scripts it leaves alone

A script the porter leaves alone (a camera's, a HUD's) may call a method of the match's that the match calls too, such as `unit.SetSelected(true)`. Then a `[Command] RequestSetSelected` that calls it is put beside the method, and the script calls that instead. The script's file is changed by that one call, and listed under "Check who runs these now".

### 6. Fixes that keep what the script means

The porter makes the small fixes that keep the script doing what it did. For example, it makes a data struct's field public, or works out on the line before a value that a line which only shows things reads.

### 7. Views

The lines of a simulated method that only show things (they reach Unity's objects: an animator, a sound, a UI panel, particles) are wrapped where they stand in `View(() => ...)`. Neighbouring lines go in one block in one View, and the window names each ([What only this machine shows](../simulated-code/views.md)).

Where those lines set what the class's fields decide, or run every tick, the window suggests a `[View]` method instead: it shows that every frame, and is right on a machine that joins later too. A raise of an event is left as you wrote it.

### 8. Again, until nothing changes

Steps 2 to 7 run again, until nothing more changes.

### What stays as it was

A script keeps its file, its `.meta`, its comments, blank lines, line endings and encoding. Each change is the line the window shows, and nothing else in the file moves.

## What it leaves alone

* **A `ScriptableObject`, a plain class, and a script in an `Editor` folder**: they aren't part of a scene.
* **A script that shows things on your machine, when it was found in a folder** rather than chosen by name: one that draws with `OnGUI`; holds a camera, a canvas, a `RectTransform` or a type of Unity's UI, UI Toolkit, EventSystems or TextMesh Pro; or is a camera's follow (it runs in `LateUpdate`, with `Start` or `Awake` at most besides, and changes nothing but its own fields and where a Transform is). It stays a `MonoBehaviour` and reads the match. Choose it by name to port it anyway.

  Two exceptions are ported all the same, and the window says why: one that the match's scripts read (`GameManager.Instance.IsGameOver`) or keep in a field, since the match can read only what it simulates; and one whose own code changes the match (`Money -= cost;`, of a static the match keeps), since only the match's code can.
* **A script Unity hasn't compiled yet** (added since its last compile): let Unity compile, then ask again.
* **A script that is simulated already**: there's nothing to change.

## What it leaves for you, and why

The window lists each of these with its line and the simulation's own words:

* **What the simulation still refuses.** Each says what to write instead. The porter never guesses: a rewrite it isn't sure keeps what the script does is left for you.
* **Fixes offered, not applied.** Your IDE offers the same quick fixes. Each of these may change what the script does, which is why it's yours to choose: `localPosition` for `position`, a field marked `[Local]` (kept on this machine, out of the match), a value's last tick read with `.Previous()`, and so on.
* **C#'s own errors**, when the scripts don't compile as they are. The simulation's checks need code that compiles.

## Prefabs, scenes and the Inspector

Each component keeps its script, because prefabs and scenes name a script by its `.meta`, which the porter never touches.

The values the Inspector gave each component, on a prefab and as a scene's override, are the match's when it starts: the porter changes no field's name or type. A field the simulation refuses (one whose type the match can't hold) is listed in the window with what to write instead. Until you change it, its value stays in the prefab and the scene as Unity saved it.

Nothing is sent anywhere: the porter runs on your machine, on your project's files.

## Read next

* [Simulated scripts](../simulated-code/simulated-scripts.md): what a simulated class may hold and do.
* [Commands and ownership](../simulated-code/commands.md): who may send a command, and how to check the sender.
* [The simulation in the editor](simulation-in-the-editor.md): see which components the match takes.
