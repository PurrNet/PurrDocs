---
description: Read each player's keys, buttons, sticks and pointer in simulated code, with no networking to write.
---

# Player input

Read the players' keys, buttons and sticks right in your simulated code. Cheetah sends the input for you, so you write no networking.

This object moves or turns when its player presses the keys:

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/aBgGFdXmb5k" when="available" %}

```csharp
public class Turret : SimulatedIdentity
{
    public float speed = 90f;

    [Simulate]
    void OnTick()                                    // reads the owner's keys, mouse and camera
    {
        transform.Rotate(0f, Input.GetAxisRaw("Horizontal") * speed * Match.deltaTime, 0f);
    }
}
```

`[Simulate]` runs `OnTick` once every *tick*, a fixed step of the match's time. `Input` works as in any Unity script, except that it reads **the player who owns the object**.
{% endtab %}
{% tab title="Godot" %}
{% code title="mover.gd" %}
```gdscript
class_name Mover
extends SimulatedIdentity

@export var speed := 5.0


func _ready() -> void:
	Simulated.on(tick, _move)


func _move(delta: float) -> void:                    # reads the owner's actions
	var input := Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	position += Vector3(input.x, 0.0, input.y) * speed * delta
```
{% endcode %}

`Simulated.on(tick, _move)` runs `_move` once every *tick*, a fixed step of the match's time. `Input` works as in any Godot script, except that it reads **the player who owns the node**.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Mover.cs" %}
```csharp
public partial class Mover : SimulatedIdentity
{
    [Export] public float Speed = 5f;

    [Simulate]
    void Move()                                      // reads the owner's actions
    {
        Vector2 input = Input.GetVector("move_left", "move_right", "move_forward", "move_back");
        Position += new Vector3(input.X, 0f, input.Y) * Speed * Match.DeltaTime;
    }
}
```
{% endcode %}

`[Simulate]` runs `Move` once every *tick*, a fixed step of the match's time. `Input` works as in any Godot script, except that it reads **the player who owns the node**.
{% endtab %}
{% tab title="Three.js" %}
{% code title="mover.ts" %}
```ts
import { Match, simulate, Simulated, Vec3 } from "@purrnet/cheetah";
import { Controls } from "./controls.js";

export class Mover extends Simulated {
    speed = 5;

    @simulate move(controls: Controls) {             // the owner's input
        this.position = this.position.add(new Vec3(controls.move.x, 0, -controls.move.y).scale(this.speed * Match.deltaTime));
    }
}
```
{% endcode %}

`Controls` is a class of yours that holds what the player presses. Save this as `controls.ts`:

```ts
import { Input, Vec2, type Devices } from "@purrnet/cheetah";

export class Controls extends Input {
    move = Vec2.zero;

    sample(devices: Devices) {
        const k = devices.keyboard;
        this.move = new Vec2((k.d.pressed ? 1 : 0) - (k.a.pressed ? 1 : 0), (k.w.pressed ? 1 : 0) - (k.s.pressed ? 1 : 0));
    }
}
```

* `sample` runs on the player's own machine, once every *tick* (a fixed step of the match's time). It reads the devices into the fields.
* Only those fields are sent to the match.
* A `@simulate` method that takes `Controls` as a parameter gets the input of **the player who owns the object**.

The fields can be numbers, booleans, vectors and the like. Text, lists, maps and sets give an error (`PTS0001`). [Your own input type](your-own-input.md) covers input classes in full.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Turret.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Turret.generated.h"

UCLASS()
class ATurret : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 90;

	SIMULATE(WithOwner) void Turn()                      // reads the owner's keys, mouse and camera
	{
		const float Way = Input::IsKeyDown(EKeys::D) - Input::IsKeyDown(EKeys::A);
		AddActorWorldRotation(FRotator(0, Way * Speed * Match::DeltaTime(), 0));
	}
};
```
{% endcode %}

Unreal has its own page: [Input in Unreal](../../unreal/input.md). It shows keys, axes, Enhanced Input actions and input of your own. The ideas on this page apply there too.
{% endtab %}
{% endtabs %}

## Whose input it is

Each object has an *owner*: the player whose input it reads. Every machine runs the same line for the object, and every machine reads that same player's keys.

An object nobody owns reads **the host's** input. To skip those objects in C#, mark the method `[Simulate, With<Owner>]`.

## Give an object to a player

In a game for one player, that player is the owner, so you do nothing. In a game for several, give each player's object its owner when you create it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Spawner : SimulatedIdentity
{
    public Turret turretPrefab;

    [On<Events.PlayerJoined>]
    void AddPlayer(Events.PlayerJoined joined)
    {
        foreach (var theirs in FindAll<Turret>())
            if (theirs.owner == joined.player) return;   // they came back, and still have it

        var turret = Instantiate(turretPrefab);
        turret.GiveOwnership(joined.player);         // their input turns it
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="spawner.gd" %}
```gdscript
class_name Spawner
extends SimulatedIdentity

@export var player_scene: PackedScene


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _join)


func _join(player: int) -> void:
	for theirs: Mover in Simulated.find_all(Mover):
		if theirs.owner_id == player:
			return                                   # they came back, and still have it

	var body := player_scene.instantiate() as Mover
	body.give_ownership(player)                      # their input moves it
	add_sibling(body)
```
{% endcode %}

`player_scene` is a scene whose root node has `mover.gd` on it. Set it on the spawner in the Inspector.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Spawner.cs" %}
```csharp
public partial class Spawner : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;

    [On<Events.PlayerJoined>]
    void AddPlayer(Events.PlayerJoined joined)
    {
        foreach (var theirs in FindAll<Mover>())
            if (theirs.OwnerId == joined.Player) return;   // they came back, and still have it

        var body = PlayerScene.Instantiate<Mover>();
        body.GiveOwnership(joined.Player);           // their input moves it
        AddSibling(body);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="spawner.ts" %}
```ts
import { Events, on, Simulated, Vec3 } from "@purrnet/cheetah";
import { Mover } from "./mover.js";

export class Spawner extends Simulated {
    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        for (const theirs of Mover.findAll())
            if (theirs.owner === e.player) return;                  // they came back, and still have it

        Mover.spawn({ position: Vec3.zero, owner: e.player });      // their input moves it
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="TurretSpawner.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Turret.h"
#include "TurretSpawner.generated.h"

UCLASS()
class ATurretSpawner : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TSubclassOf<ATurret> TurretClass;

	ON(PlayerJoined) void AddPlayer(FPlayerID Player)
	{
		for (ATurret* Theirs : Match::FindAll<ATurret>())
		{
			if (Theirs->OwnerId == Player) return;       // they came back, and still have it
		}

		ATurret* Turret = Match::Spawn(TurretClass, GetActorLocation(), FRotator::ZeroRotator);
		Turret->GiveOwnership(Player);                   // their input turns it
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

See [Spawning objects](../../simulated-code/spawning.md) for more.

## Input or a command

Not every key press belongs in input. Some are better sent as a [command](../../simulated-code/commands.md), a single request to the match.

| Use | For | Examples |
|---|---|---|
| **Input** | What the player steers all the time, or what only makes sense at one exact tick | Moving, turning, aiming, holding a button, kicking a ball |
| **A command** | A single request that can wait a tick or two | Buying an item, a menu button, a ping on the map |

Send one command per press, from a local script. When the command runs, check that it is allowed: the owner, the range, the cooldown, the price. The command uses the player's position at that later tick.

Input can arrive late, and a very short tap can even be lost. [Taps, holds and late input](presses-and-holds.md) shows how to handle that.

## Read input in code that only shows things

A [view method](../../simulated-code/views.md) runs every frame and only shows things. There, input is **this machine's own**, as it is in that frame.

{% tabs %}
{% tab title="Unity" %}
A view method is a `[View]` method.
{% endtab %}
{% tab title="Godot" %}
A view method is `_process`.
{% endtab %}
{% tab title="Godot C#" %}
A view method is a `[View]` method, or an unmarked `_Process`.
{% endtab %}
{% tab title="Three.js" %}
A view method is a `@view` method.
{% endtab %}
{% tab title="Unreal" %}
A view method is `Tick`, a method marked `ON(Event, Local)`, or a `VIEW_CALL()` method.
{% endtab %}
{% endtabs %}

## Details

### What happens to late input

Your own movement shows at once, because your machine predicts it. Your input also goes to the server. If it arrives after the server has run that tick, your machine goes back to the server's result and carries on from there.

### What differs from your engine's input

* **A tick, not a frame.** A key going down is true for one tick. If a tap starts and ends between two ticks, the next tick still sees it.
* **The owner's input, not this machine's.** This is true everywhere in simulated code.

{% tabs %}
{% tab title="Unity" %}
* **`GetAxis` has no easing.** It reads as `GetAxisRaw`.
* **The camera is read once per tick.** You get what the owner's machine worked out in the frame its input was taken.
* **A finger lifts like a key.** You see it go up on the tick after it lifted. On that tick, it comes after the fingers still on the screen. So when the first finger lifts while a second one holds, `GetTouch(0)` is the second.
* **Touch phases.** Canceled reads as Ended. A tap within one tick reads Began, then Ended on the next tick.
* **A key field holds only keys the build found by name.** If the build never saw the object that sets it (one from an asset bundle, for example), that key is never held.

**Joystick axes** in the old Input Manager use Unity's Windows numbering for an Xbox pad, on every machine:

| Axis | What it is |
|---|---|
| X and Y | Left stick |
| 3rd | Both triggers |
| 4th and 5th | Right stick |
| 6th and 7th | D-pad |
| 9th and 10th | Each trigger on its own |

Off Windows, Unity numbers some axes differently per driver. On macOS the right stick is typically the 3rd and 4th. On Linux the triggers are the 3rd and 6th. For gamepads that work the same everywhere, use the Input System package.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **One pad per machine.** A second gamepad on the same machine isn't read.
{% endtab %}
{% endtabs %}

## Next

* [Keys, buttons and actions](keys-and-buttons.md): everything you can read from the keyboard, mouse and gamepad.
* [Camera, pointer and touch](camera-and-pointer.md): aim with the mouse, and read fingers on a touch screen.
* [Taps, holds and late input](presses-and-holds.md): count presses and holds reliably.
* [Your own input type](your-own-input.md): send values that your own code works out.
