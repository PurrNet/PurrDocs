---
description: Turn the MonoBehaviour scripts you already have into simulated classes with Make Simulated.
---

# Convert scripts you already have

**Make Simulated** puts your existing Unity scripts in the match. It changes `MonoBehaviour` classes into *simulated* ones, which run the same on every machine. You see every change before anything is written.

## Convert your scripts

1. In the Project window, select the scripts or folders you want in the match.
2. Right-click and choose **PurrNet Cheetah > Make Simulated...**. The **Assets** menu has the same item.
3. A window shows every change. Read the list **Check who runs these now** first ([why](#check-who-runs-your-code)).
4. Press **Apply**. The scripts are written, Unity compiles them, and the Console says what was written.
5. Fix what the window [left for you](#fix-what-is-left). Each item has its line and what to write instead.

**Nothing is written until you press Apply.** The tool runs on your machine, on your project's files, and sends nothing anywhere.

To convert one component's script, you can also use the component's ⋮ menu in the Inspector: **Make Simulated...**.

If you change a script while the window is open, that script isn't written, and the window tells you. Press **Port Again** to see it as it is now.

You can also convert a script by hand. Changing `MonoBehaviour` to `SimulatedIdentity` is enough to start.

## What changes in a script

`MonoBehaviour` becomes `SimulatedIdentity`, and `using PurrNet.Cheetah;` is added. Unity's messages get a mark and a new name, so that Cheetah calls them instead of Unity:

| Unity's message | Becomes |
|---|---|
| `Update` | `[Simulate] void OnTick()` |
| `Awake` | `[On<Events.EarlySpawned>] void OnEarlySpawned()` |
| `OnEnable` | `[On<Events.Enabled>] void OnEnabled()` |
| `Start` | `[On<Events.Spawned>] void OnSpawned()` |
| `OnDisable` | `[On<Events.Disabled>] void OnDisabled()` |
| `OnDestroy` | `[On<Events.Destroyed>] void OnDestroyed()` |

`FixedUpdate`, `LateUpdate` and the collision and trigger messages keep their names and get a mark, such as `[Simulate] void LateUpdate()`.

The tool also changes these:

* **Lines that only show things** go inside `View(() => ...)`, so they run only on this machine. Examples are lines that reach an animator, a sound, a UI panel or particles ([Showing the match on screen](../simulated-code/views.md)).
* **Methods your UI calls** become commands, if they change the match. See the next section.
* **Small fixes** keep the script doing what it did. For example, a data struct's field is made public.

Comments, blank lines, line endings and encoding stay as they were. Only the lines the window shows change.

## Check who runs your code

Some changes move code to another machine. The window lists each one under **Check who runs these now**, so read that list before you apply.

**A method becomes a `[Command]`** when it changes the match and nothing in the match calls it, such as a button's handler or a UnityEvent's. A command is sent to the server, which runs it for the player who pressed the button. The window shows who calls each one.

**A plain script calls a request instead.** Say your HUD calls `unit.SetSelected(true)`, and the match calls that method too. The tool adds a `[Command] RequestSetSelected` beside the method, and the HUD calls that. Only that call changes in the HUD's file.

**One kind of `Update` stays plain C#.** This is the `Update` of a class with one instance for the whole match, one that keeps `Instance = this;`. It stays plain if it changes the match only by calling the class's own methods when a key or mouse button goes down. An example is `if (Input.GetMouseButtonDown(0)) TryBuildAt(hit.point);`.

* Each player's machine then reads its own mouse and keys. The methods it calls become commands, with the values the click gave.
* If it were simulated, every machine would follow the host's clicks, because no player owns that object.
* If one of those commands can't be made, `Update` is marked like any other. The window says why.

## Fix what is left

The window lists what the tool didn't change, each with its line:

* **Code the match can't run.** The message says what to write instead. The tool never guesses: if it isn't sure a change keeps what the script does, it leaves the line for you.
* **Fixes it offers but doesn't apply.** Each may change what the script does, so you choose. Your IDE offers the same quick fixes. Some examples:
  * `localPosition` instead of `position`;
  * `[Local]` on a field, which keeps it only on this machine;
  * `.Previous()`, to read a value from the last tick (a *tick* is a fixed step of the match's time).
* **C#'s own errors**, if the scripts didn't compile before. Cheetah's checks need code that compiles.

## Your prefabs and scenes

Your prefabs and scenes keep working. Each component keeps its script, because Unity finds a script by its `.meta` file and the tool never touches that.

The values you set in the Inspector are kept too, on prefabs and as overrides in scenes. The match starts with them. The tool never changes a field's name or type.

If the match can't hold a field's type, the window lists the field and what to write instead. Until you change it, its value stays in the prefab and the scene as Unity saved it.

## Scripts it leaves alone

* **`ScriptableObject`s, plain classes and scripts in an `Editor` folder.** They aren't part of a scene.
* **Scripts that are already simulated.**
* **Scripts Unity hasn't compiled yet.** Let Unity compile, then ask again.
* **Scripts that only show things, when you chose their folder.** They stay `MonoBehaviour`s and read the match. To convert one anyway, select the script itself.

A script counts as one that only shows things if it does any of these:

* it draws with `OnGUI`;
* it holds a camera, a canvas, a `RectTransform`, or a type of Unity's UI, UI Toolkit, EventSystems or TextMesh Pro;
* it is a camera's follow script. That means it runs in `LateUpdate`, with at most `Start` or `Awake` besides, and changes only its own fields and where a Transform is.

Two kinds of these are converted all the same, and the window says why:

* one that the match's scripts read (`GameManager.Instance.IsGameOver`) or keep in a field, because the match can only read what is simulated;
* one whose own code changes the match (`Money -= cost;`, on a static field of the match), because only simulated code can.

## Convert from a terminal

`purr port` does the same from the project's folder. Open the project in Unity at least once first. The tool compiles your scripts as Unity's last compile did, with the same references and defines.

```
purr port Assets/Scripts/Player.cs        # shows the changes, writes nothing
purr port Assets/Scripts                  # every script in the folder and under it
purr port --write Assets/Scripts          # writes them
```

Add `--json` to get the same output as data. The exit code says how it went:

| Exit code | Meaning |
|---|---|
| 0 | There was nothing to do |
| 3 | It converted everything, with nothing left for you |
| 4 | Something is left for you |
| 1 | It failed, or a file changed on disk wasn't written |
| 2 | A mistake in the command |

## Details

* **Related classes are converted together.** A class brings the classes it derives from, and the ones in your project that derive from it. The window lists each script it added, with the reason.
* **`Update` sometimes keeps its name.** It does in a class with a `FixedUpdate` or `LateUpdate`, and in a game with a `LateUpdate`. It still gets its mark, and the window says why.
* **Some classes become `partial`.** A class that has a `View` or raises an event needs it, because part of the class is generated for you.
* **Neighbouring lines that show things share one `View`.** The window names each. It suggests a `[View]` method instead for lines that run every tick, or that show something the class's fields decide. A `[View]` method runs every frame, and is also right on a machine that joins later.
* **Lines that raise an event** stay as you wrote them.
* **Values for a `View`** may be worked out on the line before it.
* **A command returns nothing**, because the server runs it later. If no script reads what the method returned, the value is dropped. If a script reads it, the method isn't made a command, and the window names the script.
* **The steps repeat** until nothing more changes.

## Next

* [Simulated scripts](../simulated-code/simulated-scripts.md): what a simulated class can hold and do.
* [Commands](../simulated-code/commands.md): who can send a command, and how to check the sender.
* [Inspect the match in the editor](simulation-in-the-editor.md): see which components are part of the match.
