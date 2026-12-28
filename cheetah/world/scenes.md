---
description: Which scenes a match starts with, how to restart a round, change an object's parent, and add a menu.
---

# Scenes in a match

A scene with simulated objects in it is part of the match. *Simulated* means the same on every machine. Every machine loads the same match scenes, with the objects where you placed them and the values you gave them in the Inspector.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
This page is for the other engines. Three.js has no scene editor, and scenes aren't planned for it. A Three.js game spawns its entities in code (see [Spawning objects](../simulated-code/spawning.md)). It reads glTF files only for the meshes the simulation needs.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Choose the scene the match starts in

* **In a built player**, the match starts in the first enabled scene of **File > Build Profiles**.
* **In the editor**, press Play in any scene with simulated objects. The match plays the scenes you have open.

Add every scene the match loads to the build's list, or a player can't load it.

If the first scene is a menu with no simulated objects, the match starts with the level the menu loads. See [Open the game in a menu](#open-the-game-in-a-menu).
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Choose the scene the match starts in

The match plays the project's main scene. To set it, right-click a scene in the FileSystem dock > **Set as Main Scene**.

These nodes of the scene are part of the match:

* its simulated nodes, physics bodies and joints,
* its plain `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes. Walls and floors need no script.

If you play another scene, the game tells you to run the main scene, or to make that scene the main scene.

If your game opens in a menu, see [Show a menu over the level](#show-a-menu-over-the-level).
{% endtab %}
{% endtabs %}

## Restart the level

{% tabs %}
{% tab title="Unity" %}
Call `SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex)` in a `[Command]` or any simulated method.

Every object of the scene is created again where the scene puts it. What was spawned in it goes. Each player joins the new scene, and its spawner gives them a body.

An object kept with `DontDestroyOnLoad` stays.
{% endtab %}
{% tab title="Godot" %}
Call `get_tree().reload_current_scene()` in a command's function, or in any function `Simulated.on` runs.

Every node of the scene is created again where the scene puts it. What was spawned in it goes. Each player joins the new scene, and its spawner gives them a body.
{% endtab %}
{% tab title="Godot C#" %}
Call `GetTree().ReloadCurrentScene()` in a `[Command]` or any simulated method.

Every node of the scene is created again where the scene puts it. What was spawned in it goes. Each player joins the new scene, and its spawner gives them a body.
{% endtab %}
{% tab title="Unreal" %}
Open the level again in a [command](../simulated-code/commands.md) or any simulated method:

```cpp
UGameplayStatics::OpenLevel(this, FName(*UGameplayStatics::GetCurrentLevelName(this)));
```

Every Actor of the level is made again where the level has it, and each player joins again. An Actor kept with `Match::Keep` stays.
{% endtab %}
{% endtabs %}

[Load, restart and change levels](scene-loads.md) has the full example, and shows how to go to the next level.

## Put some objects back without a reload

Send an event that each of those objects hears, and let each one put itself back:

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
{% tab title="Unreal" %}
```cpp
USTRUCT()
struct FRestarted : public FMatchEvent
{
	GENERATED_BODY()
};

UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FVector Home = FVector::ZeroVector;

	ON(EarlySpawned) void Setup() { Home = GetActorLocation(); }

	ON(Restarted) void Again()
	{
		TeleportTo(Home, GetActorRotation());   // shown there at once
	}
};
```
{% endtab %}
{% endtabs %}

The code that ends the round sends the event to each one:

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
{% tab title="Unreal" %}
```cpp
for (ACrate* Crate : Match::FindAll<ACrate>()) Crate->Send(FRestarted{});
```
{% endtab %}
{% endtabs %}

The snap shows the object at its new place at once. Without it, the object glides there. In Unreal, `TeleportTo` does this. See [Events](../simulated-code/events.md).

{% tabs %}
{% tab title="Unity" %}
If the object has a dynamic `PurrRigidbody`, clear its velocities and move `rb.position` before you snap:

```csharp
[On<Restarted>] void Respawn()
{
    rb.linearVelocity = Vector3.zero;
    rb.angularVelocity = Vector3.zero;
    rb.position = home;
    entity.Snap(); // shown there in the next frame, never at the old place first
}
```
{% endtab %}
{% tab title="Unreal" %}
If the Actor has a **Purr Body** that simulates, stop it too:

* `Body->SetPhysicsLinearVelocity(FVector::ZeroVector)`
* `Body->SetPhysicsAngularVelocityInDegrees(FVector::ZeroVector)`
{% endtab %}
{% endtabs %}

## Put an object under another

Change an object's parent in simulated code as you do in your engine. It works for an object of the scene, a part of one, or one the match spawned.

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

* **`SetParent(parent)`** keeps the object's position in the world. `transform.parent = parent` does the same.
* **`SetParent(parent, false)`** keeps its local position. Use it when you set a local position too, as `Take` does.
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

* **`reparent(parent)`** keeps the node's position in the world.
* **`reparent(parent, false)`** keeps its local position. Use it when you set a local position too, as `take` does.
* **`get_parent()`**, **`get_child_count()`** and **`get_child(i)`** read the hierarchy.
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

* **`Reparent(parent)`** keeps the node's position in the world.
* **`Reparent(parent, false)`** keeps its local position. Use it when you set a local position too, as `Take` does.
* **`parent.AddChild(node)`** moves a node under `parent`. **`GetParent()`** reads where it is.
{% endtab %}
{% tab title="Unreal" %}
```cpp
UCLASS()
class AHand : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TObjectPtr<ACrate> Held;

	COMMAND(WithOwnership) void Take(ACrate* Crate)
	{
		if (!Crate || Held) return;
		Held = Crate;
		Crate->AttachToActor(this, FAttachmentTransformRules::SnapToTargetNotIncludingScale);   // on the hand...
		Crate->SetActorRelativeLocation(FVector(100, 0, 100));                                  // ...here
	}

	COMMAND(WithOwnership) void Drop()
	{
		if (!Held) return;
		Held->DetachFromActor(FDetachmentTransformRules::KeepWorldTransform);   // stays where it is in the level
		Held = nullptr;
	}
};
```
{% endtab %}
{% endtabs %}

The object sits under its new parent on every machine. It moves with the parent, and is turned off while the parent is off.

{% tabs %}
{% tab title="Unity" %}
Destroying a parent destroys what is under it. Call `SetParent(null)` first on anything that should stay.
{% endtab %}
{% tab title="Godot / Godot C#" %}
A physics body can't be put under another node.
{% endtab %}
{% tab title="Unreal" %}
The rule you pass decides where the Actor goes:

| Rule | What it does |
|---|---|
| `KeepWorldTransform` | Keeps its place in the level |
| `KeepRelativeTransform` | Uses its place as one on the parent |
| The two `SnapToTarget` rules | Put it at the parent's own place |

`GetAttachParentActor()`, `GetAttachedActors(Found)` and `IsAttachedTo(Other)` read who is attached to whom.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Open the game in a menu

A menu is a scene with no simulated objects. To play alone, start a match and load a level as in any Unity game: the match starts with that level. To play with others, name the level as you open or join a match:

```csharp
using UnityEngine.SceneManagement;

public class TitleMenu : MonoBehaviour
{
    public UnityEngine.UI.Text line;

    public void Play() // a match of this machine's own
    {
        Session.Start();
        SceneManager.LoadScene("Race");
    }

    public async void Host()
    {
        var result = await Session.OpenAsync(scene: "Race"); // others can join
        if (!result.ok) line.text = result.message;
    }

    public async void Join(string code)
    {
        var result = await Session.JoinAsync(code, scene: "Race"); // the host's match
        if (!result.ok) line.text = result.message;
    }
}
```

1. Put the menu first in **File > Build Profiles > Scene List**, and every level after it.
2. To go back to the menu, leave the match, then load the menu: `Session.Leave(); SceneManager.LoadScene("Menu");`. The menu starts the next match as it did the first. If you forget the `Leave`, the match goes on and loads its level again.

* **Loading a level starts no match by itself**, unless a runner in it has [start flags](../multiplayer/where-a-match-is-played.md#start-flags-for-testing) for this machine.
* **The menu stays until this machine is in the match.** Then the level loads and takes its place. If it fails, the player is still in the menu, and `result.message` says why.
* **Players who join get the level the room was opened with,** whichever one their menu named.

[Host, join and leave](../multiplayer/where-a-match-is-played.md) explains `Session`.

## Show a menu over the match

Here the game starts in the match's scene, and only this machine sees the menu over it:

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

1. Put the match's scene (`Race`) first in **File > Build Profiles > Scene List**. Set the [start flags](../multiplayer/where-a-match-is-played.md#start-flags-for-testing) of its runner to **None**, so there is no match under the menu until it hosts or joins.
2. Make the menu (`Lobby`) a scene with no simulated objects, and put it after the match's scene in the list.
3. Load the menu from a plain script with `LoadSceneMode.Additive`. Unload it when this machine hosts or joins.

The waiting room is then in the match: players who joined wait on the grid. Start the round by loading the race's scene from a `[Command]`, or with an event that every object hears.

To move everyone from one level to the next, use a load in simulated code instead. See [Load, restart and change levels](scene-loads.md).
{% endtab %}

{% tab title="Godot / Godot C#" %}
## Show a menu over the level

The match plays the main scene. So don't make a plain menu the main scene and change to the level from its button: the level then opens on this machine alone, nobody gets a player and nothing moves. The Output warns that the match doesn't have that scene.

Put the menu in the level instead:

1. Make the level the main scene.
2. Add a `CanvasLayer` to it for the menu, with the plain script below. For several menu pages, show and hide panels in it.
3. In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**. No match then runs under the menu until the menu starts one.
{% endtab %}

{% tab title="Unreal" %}
## Open a level from a menu

A menu is a level with no simulated Actor. To play alone, start a match and open a level as in any Unreal game: the match starts with that level. To play with others, name the level as you open or join a match:

{% code title="TitleWidget.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "Kismet/GameplayStatics.h"
#include "PurrMatch.h"
#include "TitleWidget.generated.h"

UCLASS()
class UTitleWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	UPurrMatch* Match() const { return GetGameInstance()->GetSubsystem<UPurrMatch>(); }

	FPurrSessionDone Say()
	{
		return FPurrSessionDone::CreateWeakLambda(this, [this](const FPurrSessionResult& Result)
		{
			if (!Result.bOk) Line->SetText(FText::FromString(Result.Message));
		});
	}

public:
	UFUNCTION(BlueprintCallable) void Play()                                                            // a match of this machine's own
	{
		Match()->Start();
		UGameplayStatics::OpenLevel(this, TEXT("Race"));
	}
	UFUNCTION(BlueprintCallable) void Host() { Match()->Open(TEXT("Race"), Say()); }                    // others can join
	UFUNCTION(BlueprintCallable) void Join(const FString& Code) { Match()->Join(Code, TEXT("Race"), Say()); }    // the host's match
};
```
{% endcode %}

In a Blueprint, set the **Level** pin of **Join Match**, **Open Match** or **Connect To Match**.

* **Opening a level starts no match by itself**, unless the start flags in **Project Settings > Plugins > PurrNet Cheetah > Testing** name this game.
* **The menu stays until this machine is in the match.** Then the level opens. If it fails, the player is still in the menu, and `Message` says why.
* **To go back to the menu**, leave the match, then open the menu's level: `Match()->Leave()`, then `OpenLevel`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% code title="title_menu.gd" %}
```gdscript
extends CanvasLayer


func _ready() -> void:
	Session.disconnected.connect(_on_disconnected)


func play() -> void:
	if Session.start():          # a match of this machine's own
		hide()


func host() -> void:
	if Session.open():           # others can join with Session.room's code
		hide()


func join(code: String) -> void:
	if Session.join(code):       # the host's match
		hide()


func _on_disconnected(_reason: Session.Reason, _message: String) -> void:
	show()                       # left, kicked or not let in: this machine is in no match now
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="TitleMenu.cs" %}
```csharp
public partial class TitleMenu : CanvasLayer
{
    public override void _EnterTree() => Session.Disconnected += Gone;
    public override void _ExitTree() => Session.Disconnected -= Gone;

    public void Play()
    {
        if (Session.Start()) Hide();     // a match of this machine's own
    }

    public void Host()
    {
        if (Session.Open()) Hide();      // others can join with Session.Room's code
    }

    public void Join(string code)
    {
        if (Session.Join(code)) Hide();  // the host's match
    }

    void Gone(DisconnectReason reason, string message) => Show();   // left, kicked or not let in: in no match now
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
A join can still fail after the call, and leaves this machine in no match. That is why the menu shows again when it is disconnected. To say what went wrong, see [Show the message to players](../multiplayer/refused-joins.md#show-the-message-to-players).

## Move everyone from a lobby to the level

Make the lobby the main scene. Give it a simulated node with a [command](../simulated-code/commands.md) that changes to the level. The level then opens for every player at the same tick, and its spawner gives each of them a body:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
class_name Lobby
extends SimulatedIdentity


func _ready() -> void:
	Simulated.command(play).with_sender()


func play(_sender: int) -> void:
	get_tree().change_scene_to_file("res://arena.tscn")
```
{% endcode %}

A plain button in the lobby sends it: `Simulated.send_command(lobby.play, [])`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Lobby.cs" %}
```csharp
public partial class Lobby : SimulatedIdentity
{
    [Command]
    public void Play([Sender] PlayerID sender = default) => GetTree().ChangeSceneToFile("res://arena.tscn");
}
```
{% endcode %}

A plain button in the lobby calls it: `lobby.Play()`.
{% endtab %}
{% endtabs %}

## Details

{% tabs %}
{% tab title="Unity" %}
### Who loads a scene

* **Simulated code** (`SceneManager.LoadScene`, `LoadSceneAsync`, `UnloadSceneAsync`): the scene is part of the match. It loads on every machine at the same tick, a fixed step of the match's time.
* **Plain C# during a match**, such as a menu's scene: the scene is only on this machine. If it is one of the match's scenes, the Console says once that this copy is local and shows nothing of the match.

### Players and scenes

* **When someone joins**, the objects in the match hear `Events.PlayerJoined`.
* **When simulated code loads a scene on its own**, that scene hears it again for every player already in the match. So its spawner gives each of them a body ([What a load does](scene-loads.md#what-a-load-does)).
* **When a scene is loaded beside the others**, it doesn't hear it. Its objects find the players with `FindAll<Player>()`.

### When a machine joins

The scene of its own match goes, and the host's scenes are loaded. All objects of the old scene are destroyed, plain scripts included. A menu script in the new scene starts again, and reads the command line (or a field) again.

### When a machine starts a new match

This happens after `Session.Leave(); Session.Start();`, or when this machine starts a match after it left or was kicked. If the new match has a scene the last one had, that Unity scene stays loaded:

* **Plain objects stay as they were**, with their fields. A camera, a HUD or a menu script doesn't run `Awake` or `Start` again.
* **Simulated objects are the same GameObjects**, now in the new match. They are hidden as the old match ends, and shown again with the new match's values.
* **What the old match spawned is gone.**

To start a plain script over with each match, use a local handler of `Events.Connected`. It runs once this machine is in a match.

### Play in the editor

* The match starts with your open scenes from its first tick, as a player build does with its first scene.
* The build's first scene isn't loaded, unless it is one of the open ones.
* A match started again while you play starts with the open scenes too. That includes a code change the running match can't take.
* If the build starts in a menu and you play a level from the editor, the level's own spawner hears `Events.PlayerJoined` for the host.

### Lion and dedicated servers

* **With Lion's `NetworkManager`**, the match starts when the manager does. Load the level on the server with `networkManager.sceneModule`.
* **A dedicated server opens no menu.** It starts in the list's first scene, so its build needs a level there.

### Snapping

* Call `entity.Snap()` in the `[Simulate]`, `[On<T>]` or `[Command]` method itself. In a helper it gives an error (PCS0579). If a helper chooses the checkpoint, return the position from it and snap in the caller.
* In a method that calls `entity.Snap()`, what you write to `rb.position` or `rb.rotation` also sets the object's `transform`, at that line. You don't need `transform.position = home;` beside it.
* In other methods, the `transform` follows the body when the physics next steps. An object moved without a `Snap` glides there.

### Parents

* The parent changes as the tick ends. Code later in the same tick still finds the object under its old parent.
* Writing `localPosition` or `localRotation` after `SetParent(parent)` gives an error (PCS0589) at the `SetParent`. The local position is worked out from the world position as the tick ends, which would undo what you wrote. Use `SetParent(parent, false)`.
* If you put an object back under the parent it had in the scene or the prefab, it returns to where it was in Unity's hierarchy: under the same plain GameObjects, among the same siblings. So does an object the match lets go of.
{% endtab %}
{% tab title="Godot" %}
### Other scenes

* **A scene that simulated code changes to** (`change_scene_to_file`, `change_scene_to_packed`, `reload_current_scene`) is part of the match. It changes on every machine at the same tick, a fixed step of the match's time.
* **A scene your simulated code instantiates** (a `PackedScene` set in the Inspector, or preloaded) is read too. Its root has the scene's values, and its nodes come with it when it spawns. See [Spawning objects](../simulated-code/spawning.md).
* **A `SimulatedComponent` child** of a simulated node adds its fields to that node's entity. That works in the main scene and in a scene that code instantiates.

### Parents

* The parent changes as the tick ends. Code later in the same tick still finds the node under its old parent.
* If you set a local position too, use `reparent(parent, false)`. With `reparent(parent)`, the local position is worked out from the world position as the tick ends, which would undo a position or rotation you wrote.
{% endtab %}
{% tab title="Godot C#" %}
### Other scenes

* **A scene that simulated code changes to** (`ChangeSceneToFile`, `ChangeSceneToPacked`, `ReloadCurrentScene`) is part of the match. It changes on every machine at the same tick, a fixed step of the match's time.
* **A scene your simulated code instantiates** (a `PackedScene` set in the Inspector, or preloaded) is read too. Its root has the scene's values, and its nodes come with it when it spawns. See [Spawning objects](../simulated-code/spawning.md).
* **A `SimulatedComponent` child** of a simulated node adds its fields to that node's entity. That works in the main scene and in a scene that code instantiates.

### Parents

* The parent changes as the tick ends. Code later in the same tick still finds the node under its old parent.
* Writing `Position` or `Quaternion` after `Reparent(parent)` gives an error (PCS0589) at the `Reparent`. The local position is worked out from the world position as the tick ends, which would undo what you wrote. Use `Reparent(parent, false)`.
{% endtab %}
{% tab title="Unreal" %}
* **The parent changes as the tick ends.** Code later in the same tick still finds the Actor under its old parent.
* **Set the place that fits the rule.** `SetActorRelativeLocation` after an attach with `KeepWorldTransform`, or `SetActorLocation` after one of the others, gives an error (PUE0010).
* **Sockets and bones.** The match has no sockets, so a socket's or bone's name gives an error. Set the place with `SetActorRelativeLocation`, or attach only the mesh, in `Tick`.
* **Destroying a parent** leaves what is on it where it is, as in Unreal. Destroy those Actors too if they should go with it.
* **An Actor attached in the level's Outliner** starts the match attached.
* **World Partition.** The whole level is in the match, whatever Unreal has streamed in. Its simulated Actors are always loaded.
* **A menu level** with no simulated Actor starts no match. Call `Open()` or `Join(Code)` of `UPurrMatch` there, then open the game's level. The match starts in that room.
{% endtab %}
{% endtabs %}

## Next

* [Load, restart and change levels](scene-loads.md): load another scene from simulated code.
* [Spawning objects](../simulated-code/spawning.md): objects created while the match runs.
