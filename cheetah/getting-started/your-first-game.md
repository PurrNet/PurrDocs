---
description: Make a small multiplayer game in about ten minutes - each player gets a character and moves it with the keyboard.
---

# Your first game

Make a small multiplayer game in about ten minutes. Each player gets a character and moves it with the keyboard.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/omXKnPN6Cb8" when="available" %}
{% endtab %}
{% endtabs %}

## 1. Install Cheetah

{% tabs %}
{% tab title="Unity" %}
Follow [Installation](../unity/installation.md). It takes two steps.

Does your project use PurrNet Lion? Then follow [With Lion's NetworkManager](../unity/with-networkmanager.md#set-up-a-new-project) from step 3 on.
{% endtab %}
{% tab title="Godot" %}
Follow [Installation](../godot/installation.md). It takes two steps.
{% endtab %}
{% tab title="Godot C#" %}
Follow [Installation](../godot-csharp/installation.md). It takes four steps.
{% endtab %}
{% tab title="Three.js" %}
Follow [Installation](../three-js/installation.md). It takes three steps, and gives you a project with an example game.

You'll write your own game in it, so delete `src/runner.ts` and `src/controls.ts`. Keep `npm run dev` running.
{% endtab %}
{% tab title="Unreal" %}
Follow [Installation](../unreal/installation.md), with its step for C++.
{% endtab %}
{% endtabs %}

## 2. Write the player

This script lets a player move their character.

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

    // Once a tick, with its owner's keys
    [Simulate]
    void Move()
    {
        var input = new Vector3(Input.GetAxisRaw("Horizontal"), 0, Input.GetAxisRaw("Vertical"));
        transform.localPosition += input.normalized * speed * Match.deltaTime;
    }
}
```
{% endcode %}

* `SimulatedIdentity` replaces `MonoBehaviour`. It makes the script part of the match.
* `[Simulate]` runs `Move` once every *tick*, a fixed step of the match's time.
* `Input` reads the keys of **the player who owns this character**, on every machine.
{% endtab %}
{% tab title="Godot" %}
Save this as `mover.gd`:

{% code title="mover.gd" %}
```gdscript
class_name Mover
extends SimulatedIdentity

@export var speed := 5.0


# Once a tick, with its owner's keys
#@simulate
func _move(delta: float) -> void:
	var input := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	advance(input, delta)


# A helper that simulated code calls. Its name has no `_` in front
func advance(direction: Vector2, delta: float) -> void:
	position += Vector3(direction.x, 0.0, direction.y) * speed * delta
```
{% endcode %}

* `SimulatedIdentity` replaces `Node3D`. It makes the script part of the match.
* `#@simulate` runs `_move` once every *tick*, a fixed step of the match's time.
* `Input` reads the keys of **the player who owns this character**, on every machine.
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

    // Once a tick, with its owner's keys
    [Simulate]
    void Move()
    {
        var input = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
        Position += new Vector3(input.X, 0f, input.Y) * Speed * Match.DeltaTime;
    }
}
```
{% endcode %}

* `SimulatedIdentity` replaces `Node3D`. It makes the script part of the match.
* `[Simulate]` runs `Move` once every *tick*, a fixed step of the match's time.
* `Input` reads the keys of **the player who owns this character**, on every machine.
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

    // Once a tick, with its owner's keys
    @simulate move(controls: Controls) {
        const input = new Vec3(controls.move.x, 0, -controls.move.y);
        if (input.lengthSq() > 0) this.position = this.position.add(input.normalized().scale(this.speed * Match.deltaTime));
    }
}
```
{% endcode %}

* `Controls` is what a player presses. Cheetah sends it to the match.
* `Mover` extends `Simulated`. That makes it part of the match.
* `@simulate` runs `move` once every *tick*, a fixed step of the match's time, with the controls of **the player who owns this character**.
{% endtab %}
{% tab title="Unreal" %}
Save this as `Runner.h`:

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
```
{% endcode %}

* `ASimulatedActor` replaces `AActor`. It makes the class part of the match.
* `SIMULATE(WithOwner)` runs `Move` once every *tick*, a fixed step of the match's time, with the keys of **the player who owns this character**.
{% endtab %}
{% endtabs %}

Nothing here sends a position. Every machine runs this code with the same keys, so everyone sees the character in the same place.

## 3. Set up the scene

{% tabs %}
{% tab title="Unity" %}
1. Make a player prefab with `Mover` on it. Any model works: the video uses cats.
2. Add **PurrNet Cheetah > Player Spawner** to an empty GameObject, and set its **Player Prefab**.
3. Give the spawner two **Spawn Points**, so players don't start on the same spot.
4. Choose **GameObject > PurrNet Cheetah > Runner**. The runner starts the match when you press Play.
5. Save the scene.

The spawner creates a character for each player who joins, and makes them its *owner*, so they can control it. You can also [write your own spawner](../simulated-code/spawning.md#give-each-player-an-object).
{% endtab %}
{% tab title="Godot" %}
Make the character:

1. Make a scene with a `Node3D` root, and attach `mover.gd` to it.
2. Add a mesh, and save the scene as `player.tscn`.

Then your main scene:

1. Give it a camera and a light.
2. Add a **PurrPlayerSpawner3D** node, and set its **Player Scene** to `player.tscn`.
3. Give the spawner two `Marker3D` nodes as **Spawn Points**, so players don't start on the same spot.

The spawner creates a character for each player who joins, and makes them its *owner*, so they can control it. You can also [write your own spawner](../simulated-code/spawning.md#give-each-player-an-object).
{% endtab %}
{% tab title="Godot C#" %}
Make the character:

1. Make a scene with a `Node3D` root, and attach `Mover.cs` to it.
2. Add a mesh, and save the scene as `player.tscn`.

Then your main scene:

1. Give it a camera and a light.
2. Add a **PurrPlayerSpawner3D** node, and set its **Player Scene** to `player.tscn`.
3. Give the spawner two `Marker3D` nodes as **Spawn Points**, so players don't start on the same spot.

The spawner creates a character for each player who joins, and makes them its *owner*, so they can control it. You can also [write your own spawner](../simulated-code/spawning.md#give-each-player-an-object).
{% endtab %}
{% tab title="Three.js" %}
First, a script that creates a character for each player who joins. Save this as `src/spawner.ts`:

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

* `@on(Events.PlayerJoined)` runs `join` each time a player joins.
* `owner` is that player, so they control the character.
* `static` means it runs once for the whole match, not once per object.

Then the page that draws the match. Replace `src/main.ts` with:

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
{% endtab %}
{% tab title="Unreal" %}
1. Build, and open the editor.
2. Make a Blueprint of `Runner` and give it a mesh, so you can see it.
3. Drag **Purr Player Spawner** into the level from **Place Actors > PurrNet Cheetah**. Set its **Player Class** to that Blueprint.
4. Put two **Player Starts** in the level. Players appear at them one after another.
5. Add a **Camera Actor** that looks at them, and set its **Auto Activate for Player** to **Player 0**.

The spawner creates a character for each player who joins, and makes them its *owner*, so they can control it. You can also [write your own spawner](../simulated-code/spawning.md#give-each-player-an-object).
{% endtab %}
{% endtabs %}

## 4. Press Play

{% tabs %}
{% tab title="Unity" %}
Press **Play**. After about a second, your character appears. Move it with the arrow keys.

No character? Look in the Console for a mistake in a script. If there's none, check that the scene has the runner of step 3.
{% endtab %}
{% tab title="Godot" %}
Press **F5**. After about a second, your character appears. Move it with the arrow keys.

No character? The **Cheetah** panel lists mistakes in your scripts. Double-click one to open its line.
{% endtab %}
{% tab title="Godot C#" %}
Build the C# project, then press **F5**. After about a second, your character appears. Move it with the arrow keys.

No character? The **Cheetah** panel lists mistakes in your scripts. Double-click one to open its line.
{% endtab %}
{% tab title="Three.js" %}
Open the address `npm run dev` printed (`http://localhost:5173`). Your character appears. Move it with the arrow keys.

No character? The page shows a mistake in your scripts, at its line.
{% endtab %}
{% tab title="Unreal" %}
Press **Play**. After about a second, your character appears at a Player Start. Move it with WASD.

No character? The Output Log shows a mistake in your code, at its line.
{% endtab %}
{% endtabs %}

You're in a match, alone for now.

## 5. Add a second player

{% tabs %}
{% tab title="Unity" %}
1. Open a second editor on the same project, with [Multiplayer Play Mode](https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@latest) (Unity 6) or [ParrelSync](https://github.com/VeriorPies/ParrelSync) (any version).
2. Press **Play** in both (Multiplayer Play Mode does that for you). The second one joins by itself.

Both show two characters, and each moves its own. You need no build and no account for this.

To test with a build, [link a free project](../multiplayer/where-a-match-is-played/link-your-project.md) first.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Open **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2.
2. Press Play. Two windows open, and the second joins by itself.

Both show two characters, and each moves its own.
{% endtab %}
{% tab title="Three.js" %}
1. Save this small menu as `src/menu.ts`, and add `import "./menu.js";` at the top of `src/main.ts`:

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
    b.addEventListener("click", () => { pressed(); b.blur(); });   // The arrow keys stay the character's
    return b;
}
```
{% endcode %}

2. Open the page in a second browser window.
3. In one, press **Host**. It shows a room code.
4. In the other, type the code and press **Join**.

Both show two characters, and each moves its own.
{% endtab %}
{% tab title="Unreal" %}
1. Stop, open the menu beside **Play** and pick **Standalone Game**.
2. Pick it again. A second window opens, and joins by itself.

Both show two characters, and each moves its own.
{% endtab %}
{% endtabs %}

That's a multiplayer game, and you wrote no networking code.

## Next

* **[Play with friends anywhere](../multiplayer/where-a-match-is-played.md)**: a menu with a Host button, a room code and a Join button.
* **[How Cheetah works](../how-it-works.md)**: the few ideas behind what you just did.
* **[Simulated scripts](../simulated-code/simulated-scripts.md)**: what you can write in one.
