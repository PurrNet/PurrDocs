---
description: Make a small multiplayer game in about ten minutes - each player gets a cube and moves it with the keyboard.
---

# Your first game

You will make a small multiplayer game: each player gets a cube and moves it with the keyboard. It takes two scripts and about ten minutes.

## What you need

{% tabs %}
{% tab title="Unity" %}
Unity 2022.3 or newer, and [git](https://git-scm.com/downloads), which Unity uses to install packages.

{% embed url="https://youtu.be/omXKnPN6Cb8" when="available" %}
{% endtab %}
{% tab title="Godot" %}
Godot 4.4 or newer. This walkthrough uses GDScript. To write the game in C#, pick **Godot C#** in the engine picker at the top of the page.
{% endtab %}
{% tab title="Godot C#" %}
Godot's .NET build and the .NET SDK 8.0.400 or newer. This walkthrough uses C#. To write the game in GDScript, pick **Godot** in the engine picker at the top of the page.
{% endtab %}
{% tab title="Three.js" %}
[Node.js](https://nodejs.org) 24.
{% endtab %}
{% tab title="Unreal" %}
Unreal Engine 5.8 and its C++ build tools. On Windows, install **Game development with C++** in Visual Studio.
{% endtab %}
{% endtabs %}

## 1. Install Cheetah

{% tabs %}
{% tab title="Unity" %}
Follow [Installation](../unity/installation.md), then come back here.

You can use Cheetah **standalone** or **with Lion**, PurrNet's other Unity library. If you're not sure, choose standalone: the scripts are the same, and you can add Lion later. Where a step differs, this page has a tab for each.
{% endtab %}
{% tab title="Godot" %}
Follow [Installation](../godot/installation.md), then come back here. The plugin should be enabled, with a **Cheetah** panel at the bottom of the editor.
{% endtab %}
{% tab title="Godot C#" %}
Follow [Installation](../godot-csharp/installation.md), including the line in your `.csproj`, then come back here. The plugin should be enabled, with a **Cheetah** panel at the bottom of the editor.
{% endtab %}
{% tab title="Three.js" %}
Make a new project ([Installation](../three-js/installation.md) explains the options):

```
npm create purr my-game
cd my-game
npm install
npm run dev
```

This makes a project with a small example game and starts it. You'll write your own game instead, so delete `src/runner.ts` and `src/controls.ts`.

Keep `npm run dev` running. It rebuilds the game each time you save, and shows mistakes on the page.
{% endtab %}
{% tab title="Unreal" %}
Follow [Installation](../unreal/installation.md), then come back here. This game is written in C++, so add `PublicDependencyModuleNames.Add("Purr");` inside your game module's `Build.cs` constructor and rebuild.
{% endtab %}
{% endtabs %}

The first build downloads `purr`, the program that builds your match (about 70 MB). Carry on with the next steps meanwhile. If you press Play too early, it waits for the download.

## 2. Write the player script

This script moves a cube when its player presses the keys.

{% tabs %}
{% tab title="Unity" %}
Save this as `Mover.cs`:

{% code title="Mover.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class Mover : SimulatedIdentity
{
    public float speed = 5;

    // Once a tick, on every machine, with the input of the player who owns this object
    [Simulate]
    void Move()
    {
        var input = new Vector3(Input.GetAxisRaw("Horizontal"), 0, Input.GetAxisRaw("Vertical"));
        transform.localPosition += input.normalized * speed * Match.deltaTime;
    }
}
```
{% endcode %}

What's new here:

* `SimulatedIdentity` replaces `MonoBehaviour`. It makes the script part of the match.
* `[Simulate]` makes `Move` run once every *tick*, a fixed step of the match's time.
* `Input` reads the keys of **the player who owns this cube**, on every machine.
* `Match.deltaTime` is the length of one tick.

This works with Unity's old and new input settings. [Player input](../world/input/README.md) shows other ways to read input.
{% endtab %}
{% tab title="Godot" %}
Save this as `mover.gd`:

{% code title="mover.gd" %}
```gdscript
class_name Mover
extends SimulatedIdentity

@export var speed := 5.0


func _ready() -> void:
	Simulated.on(tick, _move)


# Once a tick, on every machine, with the input of the player who owns this node
func _move(delta: float) -> void:
	var input := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	advance(input, delta)


# _move is registered above. An ordinary simulated helper needs a name without a leading underscore.
func advance(direction: Vector2, delta: float) -> void:
	position += Vector3(direction.x, 0.0, direction.y) * speed * delta
```
{% endcode %}

What's new here:

* `SimulatedIdentity` replaces `Node3D`. It makes the script part of the match.
* `Simulated.on(tick, _move)` makes `_move` run once every *tick*, a fixed step of the match's time.
* Input is read from **the player who owns this node**, on every machine.
* `delta` is the length of one tick.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Mover.cs`:

{% code title="Mover.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Mover : SimulatedIdentity
{
    [Export] public float Speed = 5f;

    // Once a tick, on every machine, with the input of the player who owns this node
    [Simulate]
    void Move()
    {
        var input = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
        Position += new Vector3(input.X, 0f, input.Y) * Speed * Match.DeltaTime;
    }
}
```
{% endcode %}

What's new here:

* `SimulatedIdentity` replaces `Node3D`. It makes the script part of the match.
* `[Simulate]` makes `Move` run once every *tick*, a fixed step of the match's time.
* `Input` reads the keys of **the player who owns this node**, on every machine.
* `Match.DeltaTime` is the length of one tick.
{% endtab %}
{% tab title="Three.js" %}
Save this as `src/mover.ts`:

{% code title="src/mover.ts" %}
```ts
import { Input, Match, simulate, Simulated, Vec2, Vec3, type Devices } from "@purrnet/cheetah";

// What a player presses, read on their machine each tick and sent to the match
export class Controls extends Input {
    move = Vec2.zero;

    sample(devices: Devices) {
        const k = devices.keyboard;
        this.move = new Vec2((k.rightArrow.pressed ? 1 : 0) - (k.leftArrow.pressed ? 1 : 0),
            (k.upArrow.pressed ? 1 : 0) - (k.downArrow.pressed ? 1 : 0));
    }
}

export class Mover extends Simulated {
    speed = 5;

    // Once a tick, on every machine, with the input of the player who owns this object
    @simulate move(controls: Controls) {
        const input = new Vec3(controls.move.x, 0, -controls.move.y);
        if (input.lengthSq() > 0) this.position = this.position.add(input.normalized().scale(this.speed * Match.deltaTime));
    }
}
```
{% endcode %}

What's new here:

* `Controls` is what a player presses. It is read once a *tick*, a fixed step of the match's time, and sent to the match.
* `Mover` extends `Simulated`, which makes it part of the match.
* The `@simulate` method runs once every tick, with the controls of **the player who owns this cube**.
* `Match.deltaTime` is the length of one tick.
{% endtab %}
{% tab title="Unreal" %}
Save this as `Runner.h`. It declares two classes: `ARunner`, a player who moves with WASD, and `AGameStart`, which spawns one for each player who joins (more on that below).

{% code title="Runner.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Runner.generated.h"

UCLASS()
class ARunner : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 600;

	SIMULATE(WithOwner) void Move();
};

UCLASS()
class AGameStart : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TSubclassOf<ARunner> Runner;

	ON(PlayerJoined) void Join(FPlayerID Player);
};
```
{% endcode %}

And this as `Runner.cpp`:

{% code title="Runner.cpp" %}
```cpp
#include "Runner.h"

void ARunner::Move()
{
	FVector Way = FVector(0, 0, 0);
	if (Input::IsKeyDown(EKeys::W)) Way.X += 1;
	if (Input::IsKeyDown(EKeys::S)) Way.X -= 1;
	if (Input::IsKeyDown(EKeys::D)) Way.Y += 1;
	if (Input::IsKeyDown(EKeys::A)) Way.Y -= 1;
	AddActorWorldOffset(Way.GetSafeNormal() * Speed * Match::DeltaTime());
}

void AGameStart::Join(FPlayerID Player)
{
	for (ARunner* Theirs : Match::FindAll<ARunner>())
	{
		if (Theirs->OwnerId == Player) return; // They came back, and still have it
	}

	ARunner* One = Match::Spawn(Runner, GetActorLocation());
	One->GiveOwnership(Player); // Part of the spawn: it needs no null check
}
```
{% endcode %}

What's new here:

* `ASimulatedActor` replaces `AActor`. It makes the class part of the match.
* `SIMULATE(WithOwner)` makes `Move` run once every *tick*, a fixed step of the match's time, with the input of **the player who owns the runner**.
* `Match::DeltaTime()` is the length of one tick.
{% endtab %}
{% endtabs %}

A class like this is called *simulated*. Every machine runs it with the same input, so the cube ends up in the same place everywhere. That's why nothing here sends its position.

## 3. Give each player a cube

This script makes a cube for each player who joins, and gives it to them.

{% tabs %}
{% tab title="Unity" %}
Save this as `Spawner.cs`:

{% code title="Spawner.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class Spawner : SimulatedIdentity
{
    public Mover playerPrefab;
    public int joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        foreach (var mover in FindAll<Mover>())
            if (mover.owner == e.player) return; // They came back, and still have theirs

        var body = Instantiate(playerPrefab, new Vector3(joined * 2, 0, 0), Quaternion.identity);
        // Set any initial fields here, before giving ownership.
        body.GiveOwnership(e.player); // Their input steers it
        joined++;
    }
}
```
{% endcode %}

`[On<Events.PlayerJoined>]` runs `Join` each time a player joins. `GiveOwnership` makes that player the cube's owner, so their keys move it.
{% endtab %}
{% tab title="Godot" %}
Save this as `spawner.gd`:

{% code title="spawner.gd" %}
```gdscript
class_name Spawner
extends SimulatedIdentity

@export var player_scene: PackedScene
var joined := 0


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _join)


func _join(player: int) -> void:
	for mover: Mover in Simulated.find_all(Mover):
		if mover.owner_id == player:
			return   # They came back, and still have theirs

	var body := player_scene.instantiate() as Mover
	body.position = Vector3(joined * 2.0, 0.0, 0.0)
	body.give_ownership(player)   # Their input moves it
	add_sibling(body)
	joined += 1
```
{% endcode %}

`Simulated.on(Simulated.player_joined, _join)` runs `_join` each time a player joins. `give_ownership` makes that player the cube's owner, so their keys move it.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Spawner.cs`:

{% code title="Spawner.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Spawner : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;
    public int Joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        foreach (var mover in FindAll<Mover>())
            if (mover.OwnerId == e.Player) return;   // They came back, and still have theirs

        var body = PlayerScene.Instantiate<Mover>();
        body.Position = new Vector3(Joined * 2f, 0f, 0f);
        body.GiveOwnership(e.Player);   // Their input moves it
        AddSibling(body);
        Joined += 1;
    }
}
```
{% endcode %}

`[On<Events.PlayerJoined>]` runs `Join` each time a player joins. `GiveOwnership` makes that player the cube's owner, so their keys move it.
{% endtab %}
{% tab title="Three.js" %}
Save this as `src/spawner.ts`:

{% code title="src/spawner.ts" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Mover } from "./mover.js";

export class Spawner extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        for (const mover of Mover.findAll())
            if (mover.owner === e.player) return;   // They came back, and still have theirs

        Mover.spawn({ position: new Vec3(Spawner.joined * 2, 0, 0), owner: e.player });   // Their input moves it
        Spawner.joined += 1;
    }
}
```
{% endcode %}

`@on(Events.PlayerJoined)` runs `join` each time a player joins. `spawn` makes a `Mover` that player owns, so their keys move it.

The method is `static` because a web page has no scene to put a spawner object in. A `static` method runs once for the whole match.
{% endtab %}
{% tab title="Unreal" %}
You already have it: it's `AGameStart` in the two files above. `ON(PlayerJoined)` runs `Join` each time a player joins. It spawns a runner at the `GameStart`'s location, and `GiveOwnership` makes the player its owner, so their keys move it.
{% endtab %}
{% endtabs %}

## 4. Set up the scene

{% tabs %}
{% tab title="Unity" %}
1. Make a cube, add `Mover`, and drag it into the Project window to make a prefab. Delete it from the scene.
2. Make an empty GameObject, add `Spawner`, and set its **Player Prefab** to the cube's prefab.
3. Save the scene.

Now add a **runner**, the component that runs the match:

{% tabs %}
{% tab title="Standalone" %}
4. Choose **GameObject > PurrNet Cheetah > Runner**, then save the scene. The runner starts a match when you press Play.

Don't put a `NetworkManager` in the scene. The runner connects the players itself.
{% endtab %}
{% tab title="With Lion" %}
The match uses your `NetworkManager`'s connection. If your scene already has a working one, keep it and go to step 5. Otherwise, make one that connects two players on this computer:

1. Create an empty GameObject. Add **UDP Transport** first, then **Network Manager**.
2. In the Project window, choose **Create > PurrNet > Network Rules**. Drag the new asset into **Network Rules** on the manager to reveal its other settings.
3. Assign the UDP Transport component to the manager's **Transport** field. Keep the address `127.0.0.1` and port `5000` on the transport. Save the scene.
{% endtab %}
{% endtabs %}
{% endtab %}
{% tab title="Godot / Godot C#" %}
You need two scenes: the player, and the level that spawns it.

1. **The player**: make a new scene with a `Node3D` root named `Player`. Add a `MeshInstance3D` child and give it a **New BoxMesh**. Attach the mover script to the root. Save it as `player.tscn`.
2. **The level**: make a new scene with a `Node3D` root named `Main`. Add a `Camera3D` at (0, 8, 8), turned -45 degrees around X, and a `DirectionalLight3D`.
3. Add a `Node3D` child named `Spawner` and attach the spawner script. Drag `player.tscn` onto its **Player Scene**.
4. Save it as `main.tscn` and make it the main scene: right-click it in the FileSystem dock > **Set as Main Scene**.
{% endtab %}
{% tab title="Three.js" %}
A web page has no scene editor, so your code draws the match: one Three.js model for each `Mover`. Replace `src/main.ts` with:

{% code title="src/main.ts" %}
```ts
import * as THREE from "three";
import { Simulation } from "@purrnet/three";
import { game } from "./game/game.js";   // written by the build
import { Mover } from "./mover.js";

const canvas = document.querySelector<HTMLCanvasElement>("#game")!;
const renderer = new THREE.WebGLRenderer({ canvas });
renderer.setSize(canvas.clientWidth, canvas.clientHeight, false);
const scene = new THREE.Scene();
scene.add(new THREE.HemisphereLight("#ffffff", "#334455", 3));
const camera = new THREE.PerspectiveCamera(50, canvas.clientWidth / canvas.clientHeight, 0.1, 100);
camera.position.set(0, 8, 8);
camera.lookAt(0, 0, 0);

// Starts a match on this page, as its host. Without `start`, the page is in no match until it calls Session
const sim = await Simulation.load(game, { scene, canvas, start: true });

// A model for each Mover, yours in another colour
const box = new THREE.BoxGeometry();
sim.models(Mover, (mover) => new THREE.Mesh(box, new THREE.MeshStandardMaterial({ color: mover.isOwner ? "#f2a33a" : "#6aa7e8" })));

renderer.setAnimationLoop(() => {
    sim.frame();
    renderer.render(scene, camera);
});
```
{% endcode %}

This is ordinary code. It only shows the match, on this player's machine.
{% endtab %}
{% tab title="Unreal" %}
1. Build, and open the editor.
2. Make a Blueprint of `Runner` and give it a mesh, so you can see it.
3. Put a `GameStart` in the level and pick that Blueprint as its **Runner**.
{% endtab %}
{% endtabs %}

## 5. Press Play

{% tabs %}
{% tab title="Godot C#" %}
The first time, build the C# project with Godot's own build or `dotnet build`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
Press **Play**.

{% tabs %}
{% tab title="Standalone" %}
The runner starts a match, which takes about a second. You are alone in it for the moment.
{% endtab %}
{% tab title="With Lion" %}
The match starts when your `NetworkManager` does. With its standard settings, that's at once. If your game has its own **Host** button, press that.
{% endtab %}
{% endtabs %}

Your cube appears in the middle. Move it with the arrow keys.

If it doesn't, look in the Console: a mistake in a simulated script shows there, at its line. If there is none, nothing started a match. Check that the scene has the runner (or, with Lion, the `NetworkManager`) from step 4, and that its [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) are on.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Press **F5**. After about a second, your cube appears in the middle. Move it with the arrow keys. You are now playing a match, alone for the moment.

The project's [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) started that match, so you can test without a menu. A game that has its own menu turns them off.

If the game doesn't start, look in the **Cheetah** panel. It lists mistakes in your scripts. Double-click one to open its line.
{% endtab %}
{% tab title="Three.js" %}
Open the address `npm run dev` printed (`http://localhost:5173`). Your cube appears in the middle. Move it with the arrow keys. You are now playing a match, alone for the moment.
{% endtab %}
{% tab title="Unreal" %}
Press **Play**. After about a second, a runner is spawned for you at the `GameStart`, and WASD moves it.

The project's [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) started that match, so you can test without a menu. A game that has its own menu turns them off.

If it doesn't start, look in the Output Log: a mistake in your simulated code shows there, at its line.
{% endtab %}
{% endtabs %}

## 6. Add a second player

Now run two copies of the game and put them in the same match.

{% tabs %}
{% tab title="Unity" %}
{% tabs %}
{% tab title="Standalone" %}
1. In **Project Settings > PurrNet Cheetah**, press **Sign In & Link Free Project**. The editor needs no project, but a build can't join a room without one. To skip this for now, set **Hosting Mode** to **Player Hosted** there.
2. In **File > Build Profiles**, add your scene to the scene list and make a **Development Build**.
3. Press **Play** in the editor.
4. Start the build on the same computer. It joins by itself.

A second cube appears, and each copy moves its own.

Joining by itself is a shortcut for testing. In a real game, one player calls `Session.Open()` to get a room code, and the others call `Session.Join(code)`. [Host, join and leave](../multiplayer/where-a-match-is-played.md) shows how. The package's **Host and Join** sample has a ready-made menu for it.
{% endtab %}
{% tab title="With Lion" %}
1. In **File > Build Profiles**, add the scene to the scene list and make a **Development Build**.
2. Press **Play** in the editor, which hosts the match.
3. Start the build on the same computer. It joins by itself. If your game has its own **Join** button, press that.

A second cube appears, and each copy moves its own.

[With Lion's NetworkManager](../multiplayer/where-a-match-is-played/with-networkmanager.md#a-player-hosted-game) has the details.
{% endtab %}
{% endtabs %}

Rebuild the player whenever you change a script or scene. Both copies must be the same game.
{% endtab %}
{% tab title="Godot" %}
First, make a small menu to host or join. Add a `CanvasLayer` named `Menu` to `main.tscn`, and attach this script, saved as `menu.gd`.

{% code title="menu.gd" %}
```gdscript
extends CanvasLayer

var _line: Label
var _code: LineEdit


func _ready() -> void:
	_line = Label.new()
	_code = LineEdit.new()
	var box := VBoxContainer.new()
	add_child(box)
	box.add_child(_line)
	_code.placeholder_text = "Room code"
	box.add_child(_code)
	_button(box, "Host", func() -> void: Session.open())
	_button(box, "Join", func() -> void: Session.join(_code.text.strip_edges()))
	Session.room_changed.connect(func(room: String) -> void:
		if room != "":
			_line.text = "Room: " + room)
	Session.disconnected.connect(func(_reason: Session.Reason, message: String) -> void: _line.text = message)


func _button(box: Control, text: String, pressed: Callable) -> void:
	var button := Button.new()
	button.text = text
	button.focus_mode = Control.FOCUS_NONE   # The arrow keys stay the cube's
	button.pressed.connect(pressed)
	box.add_child(button)
```
{% endcode %}

The menu is ordinary code: it runs only on this player's machine.
{% endtab %}
{% tab title="Godot C#" %}
First, make a small menu to host or join. Add a `CanvasLayer` named `Menu` to `main.tscn`, and attach this script, saved as `Menu.cs`.

{% code title="Menu.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Menu : CanvasLayer
{
    Label line = null!;
    LineEdit code = null!;

    public override void _Ready()
    {
        line = new Label();
        code = new LineEdit { PlaceholderText = "Room code" };
        var box = new VBoxContainer();
        AddChild(box);
        box.AddChild(line);
        box.AddChild(code);
        AddButton(box, "Host", () => Session.Open());
        AddButton(box, "Join", () => Session.Join(code.Text.StripEdges()));
        Session.RoomChanged += Opened;
        Session.Disconnected += Gone;
    }

    public override void _ExitTree()
    {
        Session.RoomChanged -= Opened;
        Session.Disconnected -= Gone;
    }

    void Opened(string room)
    {
        if (room != "") line.Text = "Room: " + room;
    }

    void Gone(DisconnectReason reason, string message) => line.Text = message;

    static void AddButton(Control box, string text, System.Action pressed)
    {
        var button = new Button { Text = text, FocusMode = Control.FocusModeEnum.None };   // The arrow keys stay the cube's
        button.Pressed += pressed;
        box.AddChild(button);
    }
}
```
{% endcode %}

The menu is ordinary code: it runs only on this player's machine.
{% endtab %}
{% tab title="Three.js" %}
First, make a small menu to host or join. Save this as `src/menu.ts`, and add `import "./menu.js";` at the top of `src/main.ts`:

{% code title="src/menu.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const menu = document.createElement("div");
menu.style.cssText = "position: fixed; top: 12px; left: 12px";
const line = document.createElement("div");
const code = document.createElement("input");
code.placeholder = "Room code";
menu.append(line, code, button("Host", () => Session.open()), button("Join", () => Session.join(code.value.trim())));
document.body.append(menu);
Session.onDisconnected(({ reason, message }) => {
    line.textContent = message || (reason === "server-left" ? "The host left." : "Disconnected: " + reason);
});
Session.onRoomChanged(room => { if (room !== "") line.textContent = "Room: " + room; });

function button(text: string, pressed: () => void): HTMLButtonElement {
    const b = document.createElement("button");
    b.textContent = text;
    b.addEventListener("click", () => { pressed(); b.blur(); });   // The arrow keys stay the cube's
    return b;
}
```
{% endcode %}

The menu is ordinary code: it runs only on this player's machine.
{% endtab %}
{% tab title="Unreal" %}
To try it now, on this computer:

1. Press **Play** once, so the match of this level is built. Stop.
2. Open the menu beside **Play** and pick **Standalone Game**, twice. Two windows open, and both show two runners. The [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) put them in one match.

In a real game, one player opens the match, and the others join it by its room code. Call these from a button, in C++ or Blueprint:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Open();               // lets others in: show them Match->GetRoom()
Match->Join(TEXT("CODE"));   // on a friend's machine
```

[Host and join in Unreal](../unreal/playing-together.md) shows it in full. Before you package the game, clear the start flags and set your project's key, both in **Project Settings > Plugins > PurrNet Cheetah**. A packaged game can't open or join rooms without a key.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
Now run two copies of the game:

1. Open **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2.
2. Press Play. Two windows open, and both show two cubes. The [start flags](../multiplayer/where-a-match-is-played.md#what-starts-a-match) put them in one match, with no code. Each window moves its own cube.

To try the menu as your players will use it, turn the start flags off:

1. In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**.
2. Press Play again. Neither window is in a match, so there are no cubes.
3. In one, press **Host**. After a moment it shows a room code, and its cube.
4. In the other, type the code and press **Join**. Both windows show two cubes.
{% endtab %}
{% tab title="Three.js" %}
Now run two copies of the game:

1. Open the page in a second browser window. Each plays its own match.
2. In one, press **Host**. After a moment it shows a room code.
3. In the other, type the code and press **Join**.

Both windows show two cubes, and each moves its own.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C# / Three.js" %}
This also works between two computers anywhere in the world. Both need the same build of the game.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
Before you export the game, leave the start flags off, so that the menu decides. Also [link a free PurrNet project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release) at the top of the **Cheetah** panel, at the bottom of the editor. Without one, rooms work only while you play from the editor.
{% endtab %}
{% tab title="Three.js" %}
Before you release the page, [link a free PurrNet project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release): give `Simulation.load` its key (`projectKey`). Without one, rooms work only on the pages of `npm run dev` and in a [temporary link](../multiplayer/where-a-match-is-played/relay-rooms.md).
{% endtab %}
{% endtabs %}

That's a multiplayer game, and you wrote no networking code.

## Four things to remember

{% tabs %}
{% tab title="Unity" %}
1. **Simulated code changes the match.** `[Simulate]` methods, events and commands.
2. **Ordinary code only shows it.** Sounds, particles, UI and cameras go in `[View]` methods or plain scripts.
3. **To change the match from UI, send a `[Command]`.** A plain script can read the match, but not write to it.
4. **If you write something the match can't run, you get an error** at that line, with what to write instead.
{% endtab %}
{% tab title="Godot" %}
1. **Simulated code changes the match.** Functions connected with `Simulated.on` or `Simulated.command`.
2. **Ordinary code only shows it.** Sounds, particles, UI and cameras go in `_process` or plain scripts.
3. **To change the match from UI, send a command.** A plain script can read the match, but not write to it.
4. **If you write something the match can't run, you get an error** at that line, with what to write instead.
{% endtab %}
{% tab title="Godot C#" %}
1. **Simulated code changes the match.** `[Simulate]` methods, events and commands.
2. **Ordinary code only shows it.** Sounds, particles, UI and cameras go in `[View]` methods, `_Process` or plain scripts.
3. **To change the match from UI, send a `[Command]`.** A plain script can read the match, but not write to it.
4. **If you write something the match can't run, you get an error** at that line, with what to write instead.
{% endtab %}
{% tab title="Three.js" %}
1. **Simulated code changes the match.** `@simulate`, `@on` and `@command` methods.
2. **Ordinary code only shows it.** Sounds, particles, UI and cameras go in `@view` methods or the page's own code.
3. **To change the match from UI, send a `@command`.** The page can read the match, but not write to it.
4. **If you write something the match can't run, you get an error** at that line, with what to write instead.
{% endtab %}
{% tab title="Unreal" %}
1. **`SIMULATE`, `ON` and `COMMAND` methods change the match.**
2. **`Tick` and `BeginPlay` only show it.** Sounds, particles, UI and cameras go there.
3. **To change the match from UI, send a command**: `Runner->SendCommand<&ARunner::Jump>();`.
4. **A field with `UPROPERTY` is shared by everyone.** One without is only on this machine.
{% endtab %}
{% endtabs %}

## Next

* [How Cheetah works](../how-it-works.md): the few ideas behind it, in plain words.
* [Simulated scripts](../simulated-code/simulated-scripts.md): what you can write in one.
* [Make a small arena shooter](arena-shooter.md): shots, hits, a score, a HUD and effects.
* [Send friends a link](../multiplayer/where-a-match-is-played/relay-rooms.md#send-friends-a-link): put a web build online with one command.
