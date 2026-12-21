---
description: Which scenes a match starts with, menus before and over the match, starting a round over, and changing an object's parent.
---

# Which scenes a match plays

A scene with simulated objects in it is one of the match's scenes. Every machine has the same match scenes loaded, and
their simulated objects belong to the match: placed where the scene places them, with the values you gave them in the
Inspector.

This page explains which scenes those are when the game starts, how a menu fits in before or over the match, how to
start a round over, and how to move an object under another. Loading a different level while the match runs has a
page of its own: [Restarting, the next level, and scenes side by side](scene-loads.md).

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
Not available in Three.js, and not planned. There is no scene editor for the web: a Three.js game spawns its entities
in code (see [Spawning, owners and finding objects](../simulated-code/spawning.md)), and reads glTF files only for the
meshes the simulation needs.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## The scenes a match starts with

- **A built player** starts the match in the first enabled scene of the build's list (**File > Build Profiles**). If
  that scene has no simulated objects (a menu, say), there is no match until the menu loads a level: see
  [A menu before the match](#a-menu-before-the-match).
- **Play in the editor** plays the scenes you have open that hold simulated objects, so you can press Play in any of
  them. The match starts with them from its first tick, just as a player build starts with its first scene. The
  build's first scene isn't loaded unless it is one of them. A match started again while you play
  (`Session.Leave(); Session.Start();`, or a code change the running match can't take) starts with them too. A level
  played from the editor while the build starts in a menu hears `Events.PlayerJoined` for the host in its own spawner.
- **A match started again keeps its scenes.** When this machine starts a new match (`Session.Leave();
  Session.Start();`, or a start after it left or was kicked) and the new match has a scene the last one had, that Unity
  scene stays loaded. Its plain objects stay as they were, with their fields and whatever your C# did to them: a
  camera, a HUD or a menu script doesn't run `Awake` or `Start` again. Its simulated objects are the same GameObjects,
  now the new match's: hidden as the old match ends, and shown again with the new match's values. What the old match
  spawned is gone. A plain script that should start over with each match does that itself, in a local handler of
  `Events.Connected`, which runs once this machine is in a match.
- **A machine that joins** gets the match's scenes: the scene its own match had goes, and the host's are loaded. The
  objects of the scene that goes are destroyed and those of the new one are created, plain scripts included. A menu
  script there starts again, and reads whatever it read from the command line (or a field) again.
- **A scene that simulated code loads** (`SceneManager.LoadScene`, `LoadSceneAsync`, `UnloadSceneAsync`) belongs to the
  match: it is loaded on every machine at the same tick. See
  [Restarting, the next level, and scenes side by side](scene-loads.md).
- **A scene you load yourself during a match** (`SceneManager.LoadScene` from plain C#, a menu's scene) belongs to this
  machine alone. The match doesn't have it and doesn't load it on other machines. If it is one of the match's scenes,
  the Console says once that this copy is this machine's and shows nothing of the match.
- **Every scene the match loads must be in the build's list**, or a player can't load it.

## A menu before the match

A game can open in a menu, a scene with no simulated objects. Load a level from it as in any Unity game, and the match
starts with that level by itself:

```csharp
using System.Collections;
using UnityEngine.SceneManagement;

public class TitleMenu : MonoBehaviour
{
    void Awake() => DontDestroyOnLoad(gameObject); // the coroutines go on once the menu's scene is gone

    public void Play() => SceneManager.LoadScene("Race"); // a match of this machine's own

    public void Host() => StartCoroutine(Load(null));
    public void Join(string code) => StartCoroutine(Load(code));

    IEnumerator Load(string code)
    {
        yield return SceneManager.LoadSceneAsync("Race");
        if (code == null) Session.Open(); // others can join
        else Session.Join(code);          // the host's match, in place of this machine's own
        Destroy(gameObject);
    }
}
```

- **Put the menu first** in **File > Build Profiles > Scene List**, and every level after it.
- **Call `Session` once the level has loaded.** Before the first level there is no game to host or to join with.
- **To go back to the menu**, leave the match, then load the menu: `Session.Leave(); SceneManager.LoadScene("Menu");`.
  The next level it loads starts the next match. Without the `Leave`, the match goes on and loads its level again.
- **With PurrNet's `NetworkManager`**, the match starts when the manager does. Load the level on the server with
  `networkManager.sceneModule`.
- **A dedicated server opens no menu.** It starts in the list's first scene, so its build needs a level there.

Hosting and joining are covered in [Where a match is played](../multiplayer/where-a-match-is-played.md).

## A menu over the match

The other way round: the game starts in the match's scene, and a menu that only this machine sees is loaded over it as
a scene of its own. (Moving everyone from one level to the next is different: that is a load in simulated code, see
[scene-loads.md](scene-loads.md).)

- **The match's scene comes first** in **File > Build Profiles > Scene List** (`Race`), so a player build starts its
  match there. It is a match of this machine's own until it hosts or joins.
- **The menu is a scene with no simulated objects** (`Lobby`, with a password, Host, a code and Join), after it in the
  list. A plain script loads it over the match's scene with `LoadSceneMode.Additive`, and unloads it when this machine
  hosts or joins. It is this machine's alone, and the match's scene stays underneath.
- **A machine that joins gets the host's match scene**, as described above.
- **The waiting room is in the match.** Players who joined wait on the grid, and a round starts with a load of the
  race's scene from a `[Command]`, or in place with an event every object hears (see [Starting over](#starting-over)).

```csharp
using UnityEngine.SceneManagement;

public class Lobby : MonoBehaviour
{
    const string Menu = "Lobby";

    // After the match's scene has loaded, on every start of the game
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    static void Show()
    {
        if (!SceneManager.GetSceneByName(Menu).isLoaded) SceneManager.LoadScene(Menu, LoadSceneMode.Additive);
    }

    public void Host()
    {
        Session.Open();
        Hide();
    }

    public void Join(string code)
    {
        Session.Join(code);
        Hide();
    }

    static void Hide() => SceneManager.UnloadSceneAsync(Menu);
}
```

## A player's setup and the scene it is in

The objects in the match hear `Events.PlayerJoined` as someone joins. A scene that simulated code loads on its own
hears it again for every player already in the match, so its spawner gives each of them a body (see
[A scene loaded alone](scene-loads.md#a-scene-loaded-alone)). A scene loaded beside the others doesn't: its objects find
the players already there with `FindAll<Player>()`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## The scenes a match starts with

- **The match plays the project's main scene** (right-click a scene in the FileSystem dock > **Set as Main Scene**).
  Its simulated nodes, physics bodies and joints belong to the match, and so do its plain `StaticBody3D`,
  `StaticBody2D` and `TileMapLayer` nodes: walls and floors need no script.
- **If you play another scene**, the game tells you to run the main scene, or to make that scene the main scene.
- **A scene that simulated code changes to** (`change_scene_to_file`, `change_scene_to_packed`,
  `reload_current_scene`; in C# `ChangeSceneToFile`, `ChangeSceneToPacked`, `ReloadCurrentScene`) belongs to the
  match: it changes on every machine at the same tick. See
  [Restarting, the next level, and scenes side by side](scene-loads.md).
- **A scene your simulated code instantiates** (a `PackedScene` set in the Inspector, or preloaded) is read too: its
  root's values are the scene's, and its nodes come with it when it spawns (see
  [Spawning, owners and finding objects](../simulated-code/spawning.md)).
- **A `SimulatedComponent` child** of a simulated node adds its fields to that node's entity, both in the main scene
  and in a scene that code instantiates.
{% endtab %}
{% endtabs %}

## Starting over

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
A restart loads the level again, just as the engine does. Every object of the scene is created again where the scene
puts it, whatever was spawned in it goes, and each player joins the new scene, whose spawner gives them a body. The
full story, including the next level, is in
[Restarting, the next level, and scenes side by side](scene-loads.md).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Call `SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex)` in a `[Command]` or any simulated method. An
object kept with `DontDestroyOnLoad` stays.
{% endtab %}
{% tab title="Godot" %}
Call `get_tree().reload_current_scene()` in a command's function or in any function `Simulated.on` runs.
{% endtab %}
{% tab title="Godot C#" %}
Call `GetTree().ReloadCurrentScene()` in a `[Command]` or any simulated method.
{% endtab %}
{% endtabs %}

### Resetting in place

A round that only puts some objects back can do it in place instead: send an event every one of those objects hears,
and let each one put itself back.

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Restarted : IEvent { }

public class Crate : SimulatedIdentity
{
    public Vector3 home;

    [On<Events.EarlySpawned>] void Setup() => home = transform.position;

    [On<Restarted>] void Again()
    {
        transform.position = home;
        entity.Snap(); // shown there at once
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedIdentity

@warning_ignore("unused_signal")
signal restarted

var home := Vector3.ZERO


func _ready() -> void:
	Simulated.on(early_spawned, _setup)
	Simulated.on(restarted, _again)


func _setup() -> void:
	home = position


func _again() -> void:
	position = home
	Simulated.snap(self)   # shown there at once
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Crate.cs" %}
```csharp
public struct Restarted : IEvent { }

public partial class Crate : SimulatedIdentity
{
    public Vector3 Home;

    [On<Events.EarlySpawned>] void Setup() => Home = Position;

    [On<Restarted>] void Again()
    {
        Position = Home;
        Entity.Snap(); // shown there at once
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

Whoever ends the round sends the event to each one:

{% tabs %}
{% tab title="Unity" %}
```csharp
foreach (var crate in FindAll<Crate>()) crate.entity.Send(new Restarted());
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
for crate in Simulated.find_all(Crate):
	crate.restarted.emit()
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
foreach (var crate in FindAll<Crate>()) crate.Send(new Restarted());
```
{% endtab %}
{% endtabs %}

The snap makes the object appear at its new place at once, instead of gliding there. Events are covered in
[Events](../simulated-code/events.md).

{% tabs %}
{% tab title="Unity" %}
For an object with a dynamic `PurrRigidbody`, clear its velocities and move `rb.position` before calling
`entity.Snap()`:

```csharp
[On<Restarted>] void Respawn()
{
    rb.linearVelocity = Vector3.zero;
    rb.angularVelocity = Vector3.zero;
    rb.position = home;
    entity.Snap(); // shown there in the next frame, never at the old place first
}
```

Call `entity.Snap()` directly in the simulated `[Simulate]`, `[On<T>]` or `[Command]` method. If a helper chooses the
checkpoint, return the position from it and snap in the caller (PCS0579).

In a method that calls `entity.Snap()`, what you write to `rb.position` or `rb.rotation` becomes the object's
`transform` too, at that line, so you don't need `transform.position = home;` beside it. Elsewhere the `transform`
follows the body when the physics next steps, so an object moved without a `Snap` glides there.
{% endtab %}
{% endtabs %}

## Putting an object under another

Changing an object's parent works in simulated code as it does in the engine, for an object of the scene, a part of
one, or one the match spawned. The engine's hierarchy follows on every machine: the object sits under its new parent,
moves with it, and is turned off while the parent is off.

Here a hand picks up a crate and drops it again:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Hand : SimulatedIdentity
{
    public Crate held;

    [Command, WithOwnership]
    public void Take(Crate crate)
    {
        if (crate == null || held != null) return;
        held = crate;
        crate.transform.SetParent(transform, false);          // under the hand...
        crate.transform.localPosition = new Vector3(0, 1, 1); // ...here
    }

    [Command, WithOwnership]
    public void Drop()
    {
        if (held == null) return;
        held.transform.SetParent(null); // stays where it is in the world
        held = null;
    }
}
```

- **`SetParent(parent)` keeps the object's position in the world**, and **`SetParent(parent, false)` keeps its local
  position**, as in Unity. `transform.parent = parent` is the same as the first.
{% endtab %}
{% tab title="Godot" %}
{% code title="hand.gd" %}
```gdscript
class_name Hand
extends SimulatedIdentity

var held: Crate


func _ready() -> void:
	Simulated.command(take).with_ownership()
	Simulated.command(drop).with_ownership()


func take(crate: Crate) -> void:
	if crate == null or held != null:
		return
	held = crate
	crate.reparent(self, false)             # under the hand...
	crate.position = Vector3(0.0, 1.0, 1.0)   # ...here


func drop() -> void:
	if held == null:
		return
	held.reparent(null)   # stays where it is in the world
	held = null
```
{% endcode %}

- **`reparent(parent)` keeps the node's position in the world**, and **`reparent(parent, false)` keeps its local
  position**, as in Godot. `get_parent()`, `get_child_count()` and `get_child(i)` read the hierarchy.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Hand.cs" %}
```csharp
public partial class Hand : SimulatedIdentity
{
    public Crate Held;

    [Command, WithOwnership]
    public void Take(Crate crate)
    {
        if (crate == null || Held != null) return;
        Held = crate;
        crate.Reparent(this, false);              // under the hand...
        crate.Position = new Vector3(0, 1, 1);    // ...here
    }

    [Command, WithOwnership]
    public void Drop()
    {
        if (Held == null) return;
        Held.Reparent(null); // stays where it is in the world
        Held = null;
    }
}
```
{% endcode %}

- **`Reparent(parent)` keeps the node's position in the world**, and **`Reparent(parent, false)` keeps its local
  position**, as in Godot. `parent.AddChild(node)` moves a node under `parent`, and `GetParent()` reads where it is.
{% endtab %}
{% endtabs %}

### Good to know

- **The parent changes as the tick ends.** Code later in the same tick still finds the object under its old parent.
- **To set a local position along with the parent, change the parent keeping the local position.** Otherwise the local
  position is worked out from the world position as the tick ends, which would undo a local position or rotation you
  wrote after the parent change.

{% tabs %}
{% tab title="Unity" %}
- Writing `localPosition` or `localRotation` after `SetParent(parent)` is an error (PCS0589) at the `SetParent`.
- **Put back under the parent it had in the scene or the prefab**, the object returns to where it was in Unity's
  hierarchy, under the same plain GameObjects and among the same siblings. So does an object the match lets go of.
- **Destroying a parent destroys what is under it.** Call `SetParent(null)` first on anything that should stay.
{% endtab %}
{% tab title="Godot" %}
- A physics body can't be put under another node.
{% endtab %}
{% tab title="Godot C#" %}
- Writing `Position` or `Quaternion` after `Reparent(parent)` is an error (PCS0589) at the `Reparent`.
- A physics body can't be put under another node.
{% endtab %}
{% endtabs %}

## Next

- [Restarting, the next level, and scenes side by side](scene-loads.md): load another scene from simulated code.
- [Spawning, owners and finding objects](../simulated-code/spawning.md): objects created while the match runs.
