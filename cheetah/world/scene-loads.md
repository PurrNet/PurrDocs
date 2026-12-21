---
description: Restart the level, load the next one or load a scene beside the others from simulated code, on every machine at the same tick.
---

# Restarting, the next level, and scenes side by side

Simulated code changes the match's scenes with the engine's own scene calls: the same level again, the next level, or
a scene loaded beside the others and unloaded later. A load belongs to the match. It happens on every machine at the
same tick, at the end of the tick that asked for it, so every player always sees the same scenes. Like anything else
simulated code does, it is rolled back and replayed with the match.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
Not available in Three.js. A Three.js game has no scenes made in an editor: it spawns its entities in code (see
[Spawning, owners and finding objects](../simulated-code/spawning.md)), so there is no engine scene for the match to
load.
{% endhint %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
{% hint style="info" %}
Partly available in Godot. You can restart the current scene, replace it with another, and keep nodes across the
change. Godot has only one current scene, though, so loading a second scene beside it isn't possible. To bring another
part of a level in alongside the current scene, instantiate a `PackedScene` and free it when you are done (see
[Scenes side by side](#scenes-side-by-side)).
{% endhint %}
{% endtab %}
{% endtabs %}

Here an arena can restart itself or move everyone to the next level. Both are
[commands](../simulated-code/commands.md), so a button on a player's machine can ask for them:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;
using PurrNet.Cheetah;
using UnityEngine.SceneManagement;

public class Arena : SimulatedIdentity
{
    // The level again: everything in it is where the scene has it, and each player gets a body again
    [Command]
    public void Restart([Sender] PlayerID sender = default) => SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);

    // The next level in the build's list
    [Command]
    public void Next([Sender] PlayerID sender = default) => SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
class_name Arena
extends SimulatedIdentity


func _ready() -> void:
	Simulated.command(restart).with_sender()
	Simulated.command(next).with_sender()


# The level again: everything in it is where the scene has it, and each player gets a body again
func restart(_sender: int) -> void:
	get_tree().reload_current_scene()


# The next level, by its scene's path
func next(_sender: int) -> void:
	get_tree().change_scene_to_file("res://level_2.tscn")
```
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Arena.cs" %}
```csharp
public partial class Arena : SimulatedIdentity
{
    // The level again: everything in it is where the scene has it, and each player gets a body again
    [Command]
    public void Restart([Sender] PlayerID sender = default) => GetTree().ReloadCurrentScene();

    // The next level, by its scene's path
    [Command]
    public void Next([Sender] PlayerID sender = default) => GetTree().ChangeSceneToFile("res://level_2.tscn");
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## A scene loaded alone

Loading a scene on its own unloads every scene the match had loaded and loads a fresh copy of that one, even when it is
the scene that was already loaded. Here is what happens:

- **Its objects are created again**, as the scene file has them, and hear `EarlySpawned` and `Spawned` as they did at
  the start.
- **Everything the old scene had goes with it**, including the objects spawned in it, such as the players' bodies.
  Their `Destroyed` handlers run.
- **Every player joins again.** The new scene's objects hear `PlayerJoined` once for each player in the match, in
  player order, at the start of the next tick. So the spawner that gave each player a body when they joined gives them
  one in the new scene too, and you don't write anything else. An object that isn't in the new scene, such as one kept
  across loads, isn't told again.
- **The match goes on.** Its players, their connections, its time, its random numbers and the statics of your classes
  stay as they were. A static that should start over has to be set back by the code that starts the level.
- **The old scene's waits end.** A coroutine or an awaited function that its objects started ends with them, as when
  the engine frees an object.

## Keeping an object across loads

A score, a match timer or a spawner can outlive the level it started in.

{% tabs %}
{% tab title="Unity" %}
`DontDestroyOnLoad` keeps an object of a scene when another scene is loaded alone, as it does in Unity. Its entity
leaves its scene, and its GameObject moves to Unity's DontDestroyOnLoad. The copy the new scene brings along destroys
itself:

```csharp
using PurrNet.Cheetah;

public class Score : SimulatedIdentity
{
    public int points;
    public bool kept;

    [On<Events.EarlySpawned>]
    void Setup(Events.EarlySpawned e)
    {
        foreach (var other in FindAll<Score>())
        {
            if (other != this && other.kept)
            {
                Destroy(gameObject); // The new scene's copy: the kept one is there
                return;
            }
        }
        kept = true;
        DontDestroyOnLoad(gameObject);
    }
}
```

Put `Score` on a root GameObject. You can call `DontDestroyOnLoad(gameObject)` in either `EarlySpawned` or `Spawned`.
The root and its children stay together.

`DontDestroyOnLoad` on an object that sits under another stops the build, naming the object and the root it is under:
call it on that root, or move the object to the top of its scene. Where the build can't know (an object created under
another while the game runs), the Console shows the same message as an error, and the object stays in its scene.

### How the kept object behaves

The kept object's `[Simulate]` method carries on across loads. If it calls `LoadScene` on tick 100,
`SceneManager.GetActiveScene()` still names the old scene for the rest of that tick. On tick 101 the same object runs
in the new scene, with its fields intact.

That timing is the simulated scene's. Unity can finish showing the new scene later. On a guest, the old and new
cameras can briefly exist side by side, even after the new player appears. For a reload test, save the old camera
reference, wait with a timeout until it compares equal to `null` and the new `Camera.main` is active, then aim. This
check assumes the camera belongs to the scene and is destroyed on reload.

When another simulated object needs the score, loop over `FindAll<Score>()` and use the one with `kept` set. Guard the
score's own tick with `if (!kept) return;`, so a new copy waiting to be destroyed can't score too.

Keep a persistent menu or test driver on a separate plain root GameObject. If plain Unity code calls
`DontDestroyOnLoad(gameObject)` on a root with a `SimulatedIdentity`, joining can leave the old solo copy beside the
joined one, and a search of the scene can then return the old score even while the match plays on.

### Test a late join after a level change

Give the host a point in the lobby, switch to the race, then connect a built player. Check the score on the guest
before letting it change the match. Run this once with the guest connecting from `Start`, and once after its solo lobby
has shown a frame. Wait with a deadline for the race and one live score.

An object found by name can still hold its Inspector values while Unity loads the level. In plain Unity code, check
`score.TryGetComponent<PurrNet.Cheetah.Unity.PurrEntity>(out var view) && view.showing` before reading the score.
Then have the guest earn a second point, and check for two on both machines.

If players can join without ever loading the scene a persistent object came from, make that object a prefab the match
instantiates. The guest can then create the prefab without opening the original level or running its startup scripts.
{% endtab %}
{% tab title="Godot" %}
`reparent(get_tree().root)` keeps a node of a scene when the scene changes, just as moving it out of the scene does in
Godot. Its entity leaves its scene, and the node moves under the tree's root when the change frees its scene. The copy
the next scene brings along frees itself:

```gdscript
class_name Score
extends SimulatedIdentity

var points := 0


func _ready() -> void:
	Simulated.on(early_spawned, _setup)


func _setup() -> void:
	# This node starts in the opening scene and lives for the whole match.
	if Match.tick > 0:
		queue_free()   # A later scene brought another copy
		return
	reparent(get_tree().root)
```
{% endtab %}
{% tab title="Godot C#" %}
`Reparent(GetTree().Root)` keeps a node of a scene when the scene changes, just as moving it out of the scene does in
Godot. Its entity leaves its scene, and the node moves under the tree's root when the change frees its scene. The copy
the next scene brings along frees itself:

{% code title="Score.cs" %}
```csharp
public partial class Score : SimulatedIdentity
{
    public int Points;
    public bool Kept;

    [On<Events.EarlySpawned>]
    void Setup(Events.EarlySpawned e)
    {
        foreach (var other in FindAll<Score>())
        {
            if (other != this && other.Kept)
            {
                QueueFree(); // The next scene's copy: the kept one is there
                return;
            }
        }
        Kept = true;
        Reparent(GetTree().Root);
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
Only a node at the top of its scene can be kept, and whatever is under it is kept with it. Keeping a node that sits
under another, or keeping the scene's root (which goes with its scene), stops the build. The error names the node, the
top node it is under and the line: keep that top node instead, or make the node a child of the scene's root. Where the
build can't know (a node created under another while the game runs), the Output shows the same message as an error,
and the node stays in its scene.

Moving a node under any other node means what it always did.
{% endtab %}
{% endtabs %}

## Scenes side by side

{% tabs %}
{% tab title="Unity" %}
`LoadSceneMode.Additive` loads a scene beside the ones already loaded, and `SceneManager.UnloadSceneAsync` unloads it.
Nobody joins again for these. A shop floor that opens and closes looks like this:

```csharp
using PurrNet;
using PurrNet.Cheetah;
using UnityEngine.SceneManagement;

public class Shop : SimulatedIdentity
{
    [Command]
    public void Open([Sender] PlayerID sender = default) => SceneManager.LoadScene("ShopFloor", LoadSceneMode.Additive);

    [Command]
    public void Close([Sender] PlayerID sender = default) => SceneManager.UnloadSceneAsync("ShopFloor");
}
```
{% endtab %}
{% tab title="Godot / Godot C#" %}
Godot's scene tree has one current scene, so a change always replaces it. A part of a level that comes and goes is a
scene you instantiate and free, as [Spawning, owners and finding objects](../simulated-code/spawning.md) shows.
{% endtab %}
{% endtabs %}

## Waiting for a load

{% tabs %}
{% tab title="Unity" %}
`LoadSceneAsync` loads just as `LoadScene` does, and `yield return` waits for it. The match has the whole scene at the
end of the tick that asked for it, so the coroutine carries on in the next tick:

```csharp
using System.Collections;
using PurrNet;
using PurrNet.Cheetah;
using UnityEngine.SceneManagement;

public class Door : SimulatedIdentity
{
    [Command]
    public void Enter([Sender] PlayerID sender = default) => StartCoroutine(Travel());

    IEnumerator Travel()
    {
        var load = SceneManager.LoadSceneAsync("Cellar", LoadSceneMode.Additive);
        yield return load;
        // Cellar's objects are there from here
    }
}
```

Coroutines in the match are covered in [Waiting in the match's time](../simulated-code/waiting-and-timers.md).
{% endtab %}
{% tab title="Godot / Godot C#" %}
The change happens at the end of the tick that asks for it, the way Godot's own change waits for the end of the frame.
Whatever follows the call in the same function still runs, in the old scene. The new scene's nodes hear `spawned` as
they arrive, and hear each player joining at the start of the next tick.
{% endtab %}
{% endtabs %}

## Naming a scene

{% tabs %}
{% tab title="Unity" %}
Name a scene by its name, its path, or its index in the build's list (**File > Build Profiles**), as Unity does. A name
or an index written in the code that isn't in the list stops the build, and the error lists the scenes the list has. A
name worked out while the game runs that matches no scene logs an error and loads nothing.
{% endtab %}
{% tab title="Godot" %}
Name a scene by its path (`"res://level_2.tscn"`) or give it as a `PackedScene` (an `@export var` set in the Inspector,
or `preload("res://level_2.tscn")`). A path written in the code that isn't a scene of the project stops the build.

A path worked out while the game runs must be one of the project's scenes with a simulated node in it (not a scene
whose root is a simulated node: that is a scene code instantiates). A path that names no such scene prints an error and
changes nothing.

`reload_current_scene()` loads the scene the match last changed to, which at first is the main scene.
{% endtab %}
{% tab title="Godot C#" %}
Name a scene by its path (`"res://level_2.tscn"`) or give it as a `PackedScene` (an `[Export]` field set in the
Inspector, or `GD.Load<PackedScene>("res://level_2.tscn")`). A path written in the code that isn't a scene of the
project stops the build.

A path worked out while the game runs must be one of the project's scenes with a simulated node in it (not a scene
whose root is a simulated node: that is a scene code instantiates). A path that names no such scene prints an error and
changes nothing.

`ReloadCurrentScene()` loads the scene the match last changed to, which at first is the main scene.
{% endtab %}
{% endtabs %}

## Reading which scenes are loaded

{% tabs %}
{% tab title="Unity" %}
Read `SceneManager` and `Scene` as in Unity. They describe the match's scenes, which are the same on every machine and
go back with a rollback.

`SceneManager.GetActiveScene()` is the scene the match last loaded alone (at first, the build's first scene).
`Match.timeSinceLevelLoad` is the match's time since then, just as `Match.time` stands in for Unity's `Time.time`.

```csharp
using PurrNet;
using PurrNet.Cheetah;
using UnityEngine.SceneManagement;

public class Waves : SimulatedIdentity
{
    public int wave;
    public string lastLoaded;

    [Simulate]
    void Spawning()
    {
        if (SceneManager.GetActiveScene().name != "Arena") return;      // or .buildIndex, .path, == another Scene
        if (SceneManager.GetSceneByName("Shop").isLoaded) return;       // the shop is open beside the arena
        wave = 1 + (int)(Match.timeSinceLevelLoad / 30);                // a wave each 30 seconds of this level
        lastLoaded = SceneManager.GetSceneAt(SceneManager.sceneCount - 1).name; // in the order the match loaded them
    }
}
```

A `Scene` has its `name`, `path`, `buildIndex`, `isLoaded` and `IsValid()`, and can be kept in a field, compared, and
given to `LoadScene` or `UnloadSceneAsync`. `GetSceneByBuildIndex`, `GetSceneByPath`, `loadedSceneCount` and
`sceneCountInBuildSettings` work too. Find what a scene holds with `FindAll<T>()`.
{% endtab %}
{% tab title="Godot" %}
Read `get_tree().current_scene.scene_file_path` and `.name` as in Godot. They describe the match's scene, which is the
same on every machine and goes back with a rollback: the scene the match last changed to (at first, the main scene),
and the name of its root node. You can keep them in a field, compare them, and pass them to `change_scene_to_file`.

`Match.time_since_level_load` is the match's time since that change (at first, since the match began), just as
`Match.time` is the match's time.

```gdscript
class_name Waves
extends SimulatedIdentity

var wave := 0
var level := ""


func _ready() -> void:
	Simulated.on(tick, _spawning)


func _spawning(_delta: float) -> void:
	if get_tree().current_scene.scene_file_path != "res://arena.tscn":   # or .name
		return
	level = get_tree().current_scene.name
	wave = 1 + int(Match.time_since_level_load / 30.0)   # a wave each 30 seconds of this level
```

The scene's nodes as this machine holds them (`current_scene` itself, its children and its other members) are an error
in simulated code, and the error says what to write. Find a scene's nodes with `Simulated.find_all(Type)`.
{% endtab %}
{% tab title="Godot C#" %}
Read `GetTree().CurrentScene.SceneFilePath` and `.Name` as in Godot. They describe the match's scene, which is the same
on every machine and goes back with a rollback: the scene the match last changed to (at first, the main scene), and the
name of its root node. You can keep them in a field, compare them, and pass them to `ChangeSceneToFile`.

`Match.TimeSinceLevelLoad` is the match's time since that change (at first, since the match began), just as
`Match.Time` is the match's time.

{% code title="Waves.cs" %}
```csharp
public partial class Waves : SimulatedIdentity
{
    public int Wave;
    public string Level = "";

    [Simulate]
    void Spawning()
    {
        if (GetTree().CurrentScene.SceneFilePath != "res://arena.tscn") return; // or .Name
        Level = GetTree().CurrentScene.Name;
        Wave = 1 + (int)(Match.TimeSinceLevelLoad / 30);            // a wave each 30 seconds of this level
    }
}
```
{% endcode %}

The scene's nodes as this machine holds them (`CurrentScene` itself, its children and its other members) are an error in
simulated code, and the error says what to write. Find a scene's nodes with `FindAll<T>()`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
### Checking a reload in a view or a test

During a reload, Godot can give the new root a generated name such as `@Node2D@2`. To check a reload of the same file,
save the old root's instance ID first. Then wait, with a timeout, for a non-null current scene with the expected file
path and a different instance ID. In GDScript use `scene_file_path` and `get_instance_id()`; in C# use `SceneFilePath`
and `GetInstanceId()`. Instance IDs belong to one running process, so only compare them on the same machine.
{% endtab %}
{% endtabs %}

## What you can't write in simulated code

{% tabs %}
{% tab title="Unity" %}
Each of these is an error that tells you what to write instead:

- **A load from a view** (`[View]`, `View(() => ...)`, a local handler). It would change the scenes on one machine
  only. Load in simulated code, or call a `[Command]` that does.
- **`SceneManager.sceneLoaded`, `sceneUnloaded` and `activeSceneChanged`.** A scene's objects hear
  `[On<Events.Spawned>]` as the match loads it, and `[On<Events.Destroyed>]` as it unloads it.
- **`allowSceneActivation`, `completed`, `isDone` and `progress`.** The match has the whole scene at the end of the tick
  that loads it. Write what follows after `yield return load;`.
- **`SetActiveScene`, `MoveGameObjectToScene`, `CreateScene` and `MergeScenes`**, and a scene's `GetRootGameObjects()`
  and `rootCount`. These are Unity's scenes as this machine holds them. Find a scene's objects with `FindAll<T>()`.
- **`Time.timeSinceLevelLoad`.** Write `Match.timeSinceLevelLoad`, as for the rest of `Time`.

### Scenes this machine loads itself

A menu with no simulated objects that plain C# loads additively stays open when the match changes levels. That works
whether you load it before or after the runner starts, and even if the menu is in the build's list. If simulated code
loads that same scene, the match has its own copy.

A scene with simulated objects that is open when the editor starts the runner joins the match. While this machine is in
no match, loading such a scene by hand starts a match with it (see
[A menu before the match](scenes.md#a-menu-before-the-match)). During a match, loading it by hand gives this machine a
separate copy and a warning.

### Who owns what a lobby spawns

A lobby that calls `Instantiate` in `PlayerJoined` owns the cars it creates, even if the handler only reads the lobby's
fields. Loading the race alone then destroys those cars. Let the race's own `PlayerJoined` create the new cars. A
spawner kept across loads belongs to no scene, so its cars stay until they are destroyed.
{% endtab %}
{% tab title="Godot" %}
A scene change in a view (`Simulated.view(...)`), in `_process` or in another function of this machine's (a
`Simulated.local` handler, or `_ready` past its bindings) is an error, because it would change the scene on one machine
only. Change it in a function `Simulated.on` runs, or send a command whose function changes it.

A change in plain GDScript (a menu) is this machine's alone, as before. If it is one of the match's scenes, the Output
says once that the copy is this machine's and shows nothing of the match.
{% endtab %}
{% tab title="Godot C#" %}
A scene change in a view (`[View]`, `View(() => ...)`) or a local handler (`[On<T>, Local]`) is an error, because it
would change the scene on one machine only. Change it in simulated code, or call a `[Command]` that does.

A change in plain C# (a menu) is this machine's alone, as before. If it is one of the match's scenes, the Output says
once that the copy is this machine's and shows nothing of the match.
{% endtab %}
{% endtabs %}

## Next

- [Which scenes a match plays](scenes.md): the scenes a match starts with, and menus.
- [Endless worlds](endless-worlds.md#rooms-areas-and-levels): when a level, a room or a chunk is the right tool.
