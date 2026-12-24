---
description: Make a first Cheetah game - a cube for each player, moved with the keyboard - and play it with a second machine.
---

# Your first game

In this walkthrough you make the smallest game that shows what Cheetah does: a cube for each player, moved with the keyboard, played by two people at once. It takes two scripts and about ten minutes.

By the end you will have written a simulated script, spawned an object for each player who joins, played the match alone, and then joined it from a second window or machine. Each step says what you should see before you go on.

## What you need

{% tabs %}
{% tab title="Unity" %}
Unity 6000.0 or newer, and [git](https://git-scm.com/downloads), which Unity uses to install packages.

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

Follow the installation page for your engine, then come back here.

{% tabs %}
{% tab title="Unity" %}
[Installation for Unity](../unity/installation.md).

Cheetah for Unity works in one of two setups. Where this page differs between them, it shows a tab for each, and the
one you pick is remembered on every page:

* **Standalone**: Cheetah on its own. It connects the players itself, through PurrNet's relay or your own network.
* **With Lion**: you also use [PurrNet Lion](../README.md#cheetah-and-lion), PurrNet's Unity networking library. Its
  `NetworkManager` connects the players, and Cheetah's match runs over that connection.

If you're not sure, start standalone. The scripts are the same, and you can add Lion later.
{% endtab %}
{% tab title="Godot" %}
[Installation for Godot](../godot/installation.md). When you're done, the plugin is enabled and the **Cheetah** panel is at the bottom of the editor.
{% endtab %}
{% tab title="Godot C#" %}
[Installation for Godot C#](../godot-csharp/installation.md), including the line in your `.csproj`. When you're done, the plugin is enabled and the **Cheetah** panel is at the bottom of the editor.
{% endtab %}
{% tab title="Three.js" %}
Make a new project, as in [Installation for Three.js](../three-js/installation.md):

```
npm create purr my-game
cd my-game
npm install
npm run dev
```

That makes a Vite project with Three.js and a small game in it, and plays it. In this walkthrough you write a game of your own in its place, so delete `src/runner.ts` and `src/controls.ts`.

Keep `npm run dev` running. It builds the game each time you save, and shows a mistake over the page, at its line.
{% endtab %}
{% tab title="Unreal" %}
[Installation for Unreal](../unreal/installation.md). Since this game is written in C++, add `PublicDependencyModuleNames.Add("Purr");` inside your game module's `Build.cs` constructor and rebuild.
{% endtab %}
{% endtabs %}

The first build downloads `purr`, the program that builds your game, at the version that fits your install (about 70 MB). You can carry on with the next steps meanwhile.

{% tabs %}
{% tab title="Unity" %}
Play waits until the download is there.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The **Cheetah** panel at the bottom of the editor shows how far it is, and Play waits until it is there.
{% endtab %}
{% tab title="Three.js" %}
The build waits until it is there.
{% endtab %}
{% tab title="Unreal" %}
The first Play downloads it and builds your match.
{% endtab %}
{% endtabs %}

## 2. Write a simulated script

Start with the player: a cube that moves when its player presses the keys.

{% tabs %}
{% tab title="Unity" %}
{% hint style="info" %}
This script reads the keys the classic way, with `Input.GetAxisRaw`. In simulated code that works whichever input
handling your project uses (Project Settings > Player > Active Input Handling), including the new Input System only:
Cheetah reads the keys itself and only takes the "Horizontal" and "Vertical" key bindings from Project Settings >
Input Manager. If you prefer the Input System's names, `Keyboard.current` and `Gamepad.current` work in simulated code
too. See [Input](../world/input/README.md).
{% endhint %}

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

`Mover` derives from `SimulatedIdentity` instead of `MonoBehaviour`. `[Simulate]` makes `Move` run once every tick, on every machine. Inside it, `Input` reads the keys of the player who owns this cube, not the keys of the machine it runs on, so every machine moves it the same way. A cube nobody owns reads the host's keys. `Match.deltaTime` in a simulated method is the length of one tick.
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

`Mover` extends `SimulatedIdentity` instead of `Node3D`. `Simulated.on(tick, _move)` in `_ready` makes `_move` run once every tick, reading the input of the player who owns this node. Its `delta` is the length of one tick.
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

`Mover` derives from `SimulatedIdentity` instead of `Node3D`. `[Simulate]` makes `Move` run once every tick, on every machine. Inside it, `Input` reads the keys of the player who owns this node, so every machine moves it the same way. A node nobody owns reads the host's keys. `Match.DeltaTime` is the length of one tick.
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

`Controls` is what a player presses: each player's machine samples it once a tick and sends it to the match. `Mover` extends `Simulated`, and its `@simulate` method runs once every tick with the controls of the player who owns it. `Match.deltaTime` is the length of one tick.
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
	ARunner* One = Match::Spawn(Runner, GetActorLocation());
	One->GiveOwnership(Player); // Part of the spawn: it needs no null check
}
```
{% endcode %}

`ARunner` derives from `ASimulatedActor`. `SIMULATE(WithOwner)` makes `Move` run once every tick, with the input of the player who owns the runner. `Match::DeltaTime()` is the length of one tick.
{% endtab %}
{% endtabs %}

This class is *simulated*: it is part of the match. The server is in charge of it, your own moves show at once, and every machine ends up with the same result. You didn't write anything to send the cube's position: every machine runs this same code with the same input, so they all arrive at the same place.

{% tabs %}
{% tab title="Godot / Godot C#" %}
{% hint style="info" %}
The match reads the devices bound to each Input Map action. For a scripted key press in GDScript (in a test, for example), send an `InputEventKey` with `physical_keycode` set to the bound key and `pressed = true` through `Input.parse_input_event()`. Send the release after the match has advanced. An `InputEventAction` has no device state for the match to sample.
{% endhint %}
{% endtab %}
{% endtabs %}

### A player for each person who joins

Nothing makes a cube yet. Something has to make one for each person who joins the match, and give it to them.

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
        var body = Instantiate(playerPrefab, new Vector3(joined * 2, 0, 0), Quaternion.identity);
        // Set any initial fields here, before giving ownership.
        body.GiveOwnership(e.player); // Their input steers it
        joined++;
    }
}
```
{% endcode %}

`[On<Events.PlayerJoined>]` runs `Join` when a player joins the match, on every machine. `GiveOwnership` makes that player the cube's owner, so their input moves it.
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
	var body := player_scene.instantiate() as Mover
	body.position = Vector3(joined * 2.0, 0.0, 0.0)
	body.give_ownership(player)   # Their input moves it
	add_sibling(body)
	joined += 1
```
{% endcode %}

`Simulated.on(Simulated.player_joined, _join)` runs `_join` when a player joins the match, on every machine. `give_ownership` makes that player the cube's owner, so their input moves it.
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
        var body = PlayerScene.Instantiate<Mover>();
        body.Position = new Vector3(Joined * 2f, 0f, 0f);
        body.GiveOwnership(e.Player);   // Their input moves it
        AddSibling(body);
        Joined += 1;
    }
}
```
{% endcode %}

`[On<Events.PlayerJoined>]` runs `Join` when a player joins the match, on every machine. `GiveOwnership` makes that player the cube's owner, so their input moves it.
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
        Mover.spawn({ position: new Vec3(Spawner.joined * 2, 0, 0), owner: e.player });   // Their input moves it
        Spawner.joined += 1;
    }
}
```
{% endcode %}

`@on(Events.PlayerJoined)` runs `join` when a player joins the match, on every machine, and `spawn` makes a `Mover` owned by that player, so their input moves it.

A page has no scene to put a spawner in, so the match hears the join in a `static` method: one for the whole match, whatever entities there are. Its `static` field is the match's too.
{% endtab %}
{% tab title="Unreal" %}
That's `AGameStart`, already in `Runner.h` and `Runner.cpp` above. `ON(PlayerJoined)` runs `Join` when a player joins the match, on every machine. It spawns a runner at the `GameStart`'s location, and `GiveOwnership` makes the player its owner, so their input moves it.
{% endtab %}
{% endtabs %}

The spawner's fields (how many have joined) are the match's state, like the cube's position. They are the same on every machine, rolled back with the match and checked every tick.

## 3. Set up the scene

Now put the scripts in your game.

{% tabs %}
{% tab title="Unity" %}
1. Make a cube, add `Mover`, and drag it into the Project window to make a prefab. Delete it from the scene.
2. Make an empty GameObject, add `Spawner`, and set its **Player Prefab** to the cube's prefab.
3. Save the scene.

What runs the match is a `PurrRunner`. A scene without one still plays: Cheetah adds one by itself on Play, which
starts a match with you alone in it.

{% tabs %}
{% tab title="Standalone" %}
Add a runner, so the match is ready for a second player:

4. Choose **GameObject > PurrNet Cheetah > Runner**. It adds a `Purr` object with a `PurrRunner`. Save the scene.

Leave a `NetworkManager` and transport out of the scene. The runner connects players itself, and its **Start Server
Flags** and **Start Client Flags** say where it does so by itself. They are Lion's `NetworkManager` start flags,
with the same defaults: the editor hosts the match when you press Play, and a built player joins it.
[Step 5](#5-play-with-someone) uses that.
{% endtab %}
{% tab title="With Lion" %}
The runner carries the match over your `NetworkManager`, so the scene needs one. If it already has a configured
manager, keep it and go to step 4. For a new project, set up two players on one computer with Lion's UDP transport:

1. Create an empty GameObject. Add **UDP Transport** first, then **Network Manager**.
2. In the Project window, choose **Create > PurrNet > Network Rules**. Drag the new asset into **Network Rules** on the manager to reveal its other settings.
3. Assign the UDP Transport component to the manager's **Transport** field. Keep the address `127.0.0.1` and port `5000` on the transport. Save the scene.

Who hosts and who joins is then up to the manager, as in any Lion game.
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
A web page has no scene editor. Instead, the page draws the match with Three.js: a model for each `Mover`, moved by the match each frame. Replace `src/main.ts` with:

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

// Starts a match on this page, as its host
const sim = await Simulation.load(game, { scene, canvas });

// A model for each Mover, yours in another colour
const box = new THREE.BoxGeometry();
sim.models(Mover, (mover) => new THREE.Mesh(box, new THREE.MeshStandardMaterial({ color: mover.isOwner ? "#f2a33a" : "#6aa7e8" })));

renderer.setAnimationLoop(() => {
    sim.frame();
    renderer.render(scene, camera);
});
```
{% endcode %}

The page reads the match and changes nothing of it. It isn't simulated code, so it runs on this machine alone.
{% endtab %}
{% tab title="Unreal" %}
1. Build, and open the editor.
2. Make a Blueprint of `Runner` and give it a mesh, so you can see it.
3. Put a `GameStart` in the level and pick that Blueprint as its **Runner**.
{% endtab %}
{% endtabs %}

## 4. Press Play

Time to play the match, alone for now.

{% tabs %}
{% tab title="Unity" %}
Press **Play**.

{% tabs %}
{% tab title="Standalone" %}
The editor hosts the match at once, with you as its first player. Nobody else is in it yet.
{% endtab %}
{% tab title="With Lion" %}
The match waits for the manager to connect. The standard editor start flags start a host automatically. If your lobby controls startup, use its **Host** button, or call `networkManager.StartHost()` for a player-hosted match.
{% endtab %}
{% endtabs %}

Once you join, your cube appears in the middle. Move it with the arrow keys.

The editor builds the game each time you save a script, a prefab or a scene. A build error shows in the Console, at the line that caused it. Until a prefab has a simulated script on it, a field that names one (`playerPrefab`) is an error that says so: make the prefab, and the next build has it.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Press **F5**. Your cube is in the middle and the arrow keys move it. You are playing a match alone, as its host.

If `purr` is still downloading, Play waits and starts by itself. If a script has a mistake, the game doesn't start: the Cheetah panel lists it, and a double-click opens the line.
{% endtab %}
{% tab title="Three.js" %}
Open the address `npm run dev` printed (`http://localhost:5173`). Your cube is in the middle and the arrow keys move it. You are playing a match alone, as its host.
{% endtab %}
{% tab title="Unreal" %}
Press **Play**. A runner is spawned for you at the `GameStart`, and WASD moves it.

What's wrong in your simulated code is in the Output Log, at the line of your C++.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
The first time, build the C# project (`dotnet build`, or Godot's own build) so the simulation's types are there. Play builds the game, and so do **Project > Tools > Cheetah: Build** and `PurrBuild.new().run(true)` from a script ([Testing your game](../testing/README.md)).

Your simulated C# is read by `purr-cs`, which comes with `purr`: the addon fetches both, and runs `purr-cs.dll` with your .NET SDK's `dotnet`. Only to use another one, set **Editor Settings > Cheetah > Purr CS Path** (or the `PURR_CS` environment variable outside the editor) to its `purr-cs.dll`.
{% endtab %}
{% endtabs %}

## 5. Play with someone

Now a second player joins. You need two copies of the game running, and a way for the second to find the first.

{% tabs %}
{% tab title="Unity" %}
Both copies run on your computer: the editor, and a build of the game.

{% tabs %}
{% tab title="Standalone" %}
The runner you added in step 3 does the connecting:

1. In **File > Build Profiles**, add your scene to the scene list and make a **Development Build**.
2. Press Play in the editor. It hosts the match.
3. Start the built player on the same computer. It joins the editor's match by itself.

A second cube appears. Each player controls their own cube.

That's the runner's start flags at work: **Start Server Flags** has **Editor**, so the editor hosts, and **Start
Client Flags** has **Client Build**, so a built player joins it. The two connect straight to each other on this
computer, with no relay and no room code. They are there to make testing quick. To test with someone on another
computer, give them the build: it finds your match over the internet, by the runner's **Room Name**.

For someone on another computer, your game opens the match itself: `Session.Open()` gives a room code on PurrNet's
relay, and `Session.Join(code)` joins it. The package's **Host and Join** sample is a ready-made menu of those calls.
[Where a match is played](../multiplayer/where-a-match-is-played.md) shows it, with your own network and dedicated
servers.
{% endtab %}
{% tab title="With Lion" %}
1. In **File > Build Profiles**, add the scene to the scene list and make a **Development Build**.
2. Start the host in the editor as in step 4, then launch the built player on the same computer.
3. With the UDP setup above and the standard start flags, the player connects automatically. If your game controls startup, join from your lobby or call `networkManager.StartClient()` in the built player.

A second cube appears. Each player controls their own cube.

[Where a match is played](../multiplayer/where-a-match-is-played/with-networkmanager.md#a-player-hosted-game) covers connections and player IDs with a `NetworkManager`. If your PurrTransport uses **Consensus**, follow the [Consensus room setup](../multiplayer/consensus.md).
{% endtab %}
{% endtabs %}

In both setups, rebuild the player after changing a script or scene, so the editor and the player run the same game. You can also [build a native dedicated server](../multiplayer/where-a-match-is-played/dedicated-servers.md) and connect to it directly.
{% endtab %}
{% tab title="Godot" %}
First, a menu with a **Host** button, a **Join** button and a box for the room code. Add a `CanvasLayer` named `Menu` to `main.tscn`, and attach this script, saved as `menu.gd`.

The script creates its controls when the menu enters the tree, in `_ready`. The build instantiates the scene to read it without running the ready callback, so controls created in field initializers can be left without a parent.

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
	Session.disconnected.connect(func(_reason: Session.Reason, message: String) -> void: _line.text = message)


func _button(box: Control, text: String, pressed: Callable) -> void:
	var button := Button.new()
	button.text = text
	button.focus_mode = Control.FOCUS_NONE   # The arrow keys stay the cube's
	button.pressed.connect(pressed)
	box.add_child(button)


func _process(_delta: float) -> void:
	if Session.room != "":
		_line.text = "Room: " + Session.room
```
{% endcode %}

It isn't simulated code, so it isn't part of the match: it runs on this machine alone.
{% endtab %}
{% tab title="Godot C#" %}
First, a menu with a **Host** button, a **Join** button and a box for the room code. Add a `CanvasLayer` named `Menu` to `main.tscn`, and attach this script, saved as `Menu.cs`.

The script creates its controls when the menu enters the tree, in `_Ready`. The build instantiates the scene to read it without running the ready callback, so controls created in field initializers can be left without a parent.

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
        Session.Disconnected += Gone;
    }

    public override void _ExitTree() => Session.Disconnected -= Gone;

    void Gone(DisconnectReason reason, string message) => line.Text = message;

    static void AddButton(Control box, string text, System.Action pressed)
    {
        var button = new Button { Text = text, FocusMode = Control.FocusModeEnum.None };   // The arrow keys stay the cube's
        button.Pressed += pressed;
        box.AddChild(button);
    }

    public override void _Process(double delta)
    {
        if (Session.Room != "") line.Text = "Room: " + Session.Room;
    }
}
```
{% endcode %}

It isn't simulated code, so it isn't part of the match: it runs on this machine alone.
{% endtab %}
{% tab title="Three.js" %}
First, a menu with a **Host** button, a **Join** button and a box for the room code. Save this as `src/menu.ts`, and add `import "./menu.js";` at the top of `src/main.ts`:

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
setInterval(() => { if (Session.room !== "") line.textContent = "Room: " + Session.room; }, 250);

function button(text: string, pressed: () => void): HTMLButtonElement {
    const b = document.createElement("button");
    b.textContent = text;
    b.addEventListener("click", () => { pressed(); b.blur(); });   // The arrow keys stay the cube's
    return b;
}
```
{% endcode %}

It isn't simulated code, so it isn't part of the match: it runs on this machine alone.
{% endtab %}
{% tab title="Unreal" %}
From a button, in C++ or Blueprint, get the game instance's `PurrMatch` subsystem. `Open` lets others in, and `Join` joins a room by its code:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Open();               // lets others in: show them Match->GetRoom()
Match->Join(TEXT("CODE"));   // on a friend's machine
```

Before you release, set your project's key in **Project Settings > Plugins > PurrNet Cheetah**. Without one, matches go through a shared test relay.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
Now run two copies of the game:

1. Open **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2.
2. Press Play. Two windows open, each playing its own match.
3. In one, press **Host**. After a moment it shows a room code.
4. In the other, type the code and press **Join**.

Both windows now show two cubes, and each moves its own.
{% endtab %}
{% tab title="Three.js" %}
Now run two copies of the game:

1. Open the page in a second browser window. Each plays its own match.
2. In one, press **Host**. After a moment it shows a room code.
3. In the other, type the code and press **Join**.

Both windows now show two cubes, and each moves its own.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C# / Three.js" %}
The same works between two computers anywhere: the room is on PurrNet's relay, so nobody opens a port. Both machines need the same build of the game. A join from a different build is refused, with a sentence that says so.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
Until you link a PurrNet project (at the top of the Cheetah panel), rooms are on a shared test relay, which isn't for a released game. [Where a match is played](../multiplayer/where-a-match-is-played.md) has the local network, dedicated servers and what happens when the host leaves.
{% endtab %}
{% tab title="Three.js" %}
Until you give `Simulation.load` your PurrNet project's key (`projectKey`), rooms are on a shared test relay, which isn't for a released game. [Where a match is played](../multiplayer/where-a-match-is-played.md) has the rest.
{% endtab %}
{% endtabs %}

That's a multiplayer game. You wrote no networking code: the cubes' positions agree on both machines because both run the same match with the same input.

## Before you write more

A few things are worth knowing before your game grows:

* **Simulated code changes only the match.** What only this machine shows (an animation, a sound, particles, UI) goes in a view method, which runs every frame, or in a view call made once from inside a simulated method ([What only this machine shows](../simulated-code/views.md)).
* **A local field is this machine's own.** It isn't sent, rolled back or checked. Every other field of a simulated class is the match's ([Simulated scripts](../simulated-code/simulated-scripts.md)).
* **Plain scripts read the match and change nothing of it.** A HUD reads a simulated object's public fields as this frame shows them. To change something, it sends a command ([Commands and ownership](../simulated-code/commands.md)).
* **Errors say what to write.** A line simulated code can't run is refused with the fix, at its line.

{% tabs %}
{% tab title="Unity" %}
* **The spellings**: a view method is a `[View]` method, and a local field is a `[Local]` field.
* **A class with a `View(...)` is `partial`.**
* **A `float` a plain script reads is blended** between the last tick and this one, the same way a transform is shown gliding. A timer that goes from 0.1 back to 60 reads values in between for a frame. What a HUD must show exactly goes in an `int` (seconds left), which isn't blended.
* **A new object's values go on the lines right after `Instantiate`.** `var shot = Instantiate(prefab, ...); shot.direction = facing;` sets them as it is made. A line of something else between them is an error that says so.
* **Built-in events are in `Events`**: `[On<Events.PlayerJoined>]`, `Events.PlayerLeft`, `Events.Spawned`, `Events.Touched` (a collision or a trigger). Your own are structs that implement `IEvent`, sent with `entity.Send(new Hit { damage = 1 })` or `Match.Send(...)` and heard with `[On<Hit>]` at the end of the tick they were sent in ([Events](../simulated-code/events.md)).
* **Which scenes the match plays**: in a player, the build's first; in the editor, the ones you have open. Read [Which scenes a match plays](../world/scenes.md) before you make a game with a menu scene or several levels.
* **Ambiguous names (CS0104).** `PurrNet.Cheetah` shares `Math` with `System`, `Path`, `File` and `Directory` with `System.IO`, and `Button` and `Scene` with Unity. In a plain script, write the full name, such as `System.Math.Abs(x)`, or add an alias such as `using Path = System.IO.Path;` or `using Scene = UnityEngine.SceneManagement.Scene;`.
{% endtab %}
{% tab title="Godot" %}
* **The spellings**: a view method is `_process`, and a local field is a field whose name starts with `_`.
* **Set everything on a new node before `add_child`**: its position, its fields and its owner ([Spawning, owners and finding objects](../simulated-code/spawning.md)).
{% endtab %}
{% tab title="Godot C#" %}
* **The spellings**: a view method is a `[View]` method (or an unmarked `_Process`), and a local field is a `[Local]` field.
* **A class with a `View(...)` is `partial`.**
* **Set everything on a new node before `AddChild`**: its position, its fields and its owner ([Spawning, owners and finding objects](../simulated-code/spawning.md)).
* **A `[Command]` that plain code calls is `public` or `internal`**, and so is its class. Otherwise the build fails with `PGC0008`.
{% endtab %}
{% tab title="Three.js" %}
* **The spellings**: a view method is a `@view` method, and a local field is a `@local` field.
* **A new entity's values go in `spawn`.** `Mover.spawn({ position, owner })` sets them as it is made ([Spawning, owners and finding objects](../simulated-code/spawning.md)).
{% endtab %}
{% tab title="Unreal" %}
* **A field with `UPROPERTY` is the match's**, the same for everyone. One without is only this machine's.
* **Change the match in `SIMULATE`, `ON` and `COMMAND` methods.** `Tick` and `BeginPlay` only show it.
* **A button changes the match with a command**: `COMMAND(WithOwnership) void Jump();`, sent by `Runner->SendCommand<&ARunner::Jump>();`.
* **For physics, add a Purr Body component** instead of Simulate Physics.
{% endtab %}
{% endtabs %}

## Next steps

{% tabs %}
{% tab title="Unity" %}
* **Existing scripts**: select them in the Project window, then right-click > **PurrNet Cheetah > Make Simulated...**. It shows every change before it writes anything, and lists what it left for you ([Making your scripts simulated](../unity/making-scripts-simulated.md)).
* **The Inspector**: look for an **S** on [component headers](../unity/simulation-in-the-editor.md). In Play, a simulated script's fields show the match's values: change one there and the match goes on with it.
* **Physics**: your colliders are the match's as you made them. A body the match moves is a `PurrRigidbody` (**Add Component > PurrNet Cheetah > Purr Rigidbody**; in 2D, `PurrRigidbody2D`), with the fields and members of Unity's `Rigidbody`. An object with Unity's own `Rigidbody` stays Unity's, outside the match. Right-click a `Rigidbody` to make it the match's ([Physics](../world/physics/README.md), [2D physics](../world/physics-2d/README.md)).
{% endtab %}
{% tab title="Godot / Godot C# / Three.js" %}
* [Simulated scripts](../simulated-code/simulated-scripts.md): what a simulated script may hold and do.
* [Physics](../world/physics/README.md) and [2D physics](../world/physics-2d/README.md): bodies that fall and collide.
{% endtab %}
{% tab title="Unreal" %}
* [Cheetah for Unreal](../unreal/README.md): what's built for Unreal so far.
{% endtab %}
{% endtabs %}

* [A whole small game: an arena shooter](arena-shooter.md): players, shots, hits, a score, a HUD and effects.
* [How Cheetah works](../how-it-works.md): ticks, prediction and rollback, and why simulated code has rules.
* [Send friends a link](../multiplayer/where-a-match-is-played/relay-rooms.md#send-friends-a-link): publish a web build with one command and play it together.
