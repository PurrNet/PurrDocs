---
description: Several input types, reading devices in an input, limits against cheaters, and your own guesses.
---

# More about your own input

[Your own input type](../your-own-input.md) shows how to write one. This page has the rest.

## Use several input types

A game can have several input types, such as one for moving and one for aiming. Set each one from the script that knows it. A simulated method takes the ones it needs, in any order:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct MoveInput : IInput
{
    public Vector2 direction;
}

public struct AimInput : IInput
{
    [Absolute] public float yaw;
    [Accumulate] public bool fire;
}

public class Hover : SimulatedIdentity
{
    public int shots;

    [Simulate]
    void Fly(in MoveInput move, in AimInput aim)
    {
        transform.localRotation = Quaternion.Euler(0f, aim.yaw, 0f);
        Vector3 way = new Vector3(move.direction.x, 0f, move.direction.y);
        transform.localPosition += way * 5f * Match.deltaTime;
        if (aim.fire) shots++;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="move_input.gd" %}
```gdscript
class_name MoveInput
extends SimulatedInput

var direction := Vector2.ZERO
```
{% endcode %}

{% code title="aim_input.gd" %}
```gdscript
class_name AimInput
extends SimulatedInput

#@absolute
var yaw := 0.0
#@accumulate
var fire := false
```
{% endcode %}

{% code title="hover.gd" %}
```gdscript
class_name Hover
extends SimulatedIdentity

var shots := 0


#@simulate
func _fly(delta: float, move: MoveInput, aim: AimInput) -> void:
	quaternion = Quaternion(Vector3.UP, aim.yaw)
	position += Vector3(move.direction.x, 0.0, move.direction.y) * 5.0 * delta
	if aim.fire:
		shots += 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Hover.cs" %}
```csharp
public struct MoveInput : IInput
{
    public Vector2 Direction;
}

public struct AimInput : IInput
{
    [Absolute] public float Yaw;
    [Accumulate] public bool Fire;
}

public partial class Hover : SimulatedIdentity
{
    public int Shots;

    [Simulate]
    void Fly(in MoveInput move, in AimInput aim)
    {
        Quaternion = new Quaternion(Vector3.Up, aim.Yaw);
        Vector3 way = new Vector3(move.Direction.X, 0f, move.Direction.Y);
        Position += way * 5f * Match.DeltaTime;
        if (aim.Fire) Shots++;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="hover.ts" %}
```ts
import {
    absolute, accumulate, type i32, Input, Match, Quat, simulate, Simulated, Vec2, Vec3,
} from "@purrnet/cheetah";

export class MoveInput extends Input {
    direction = Vec2.zero;
}

export class AimInput extends Input {
    @absolute yaw = 0;
    @accumulate fire = false;
}

export class Hover extends Simulated {
    shots: i32 = 0;

    @simulate fly(move: MoveInput, aim: AimInput) {
        this.rotation = Quat.euler(0, aim.yaw, 0);
        const way = new Vec3(move.direction.x, 0, move.direction.y);
        this.position = this.position.add(way.scale(5 * Match.deltaTime));
        if (aim.fire) this.shots++;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Hover.h" %}
```cpp
USTRUCT(BlueprintType)
struct FMoveInput : public FMatchInput
{
	GENERATED_BODY()

	UPROPERTY(BlueprintReadWrite) FVector2D Direction = FVector2D::ZeroVector;
};

USTRUCT(BlueprintType)
struct FAimInput : public FMatchInput
{
	GENERATED_BODY()

	UPROPERTY(BlueprintReadWrite, meta = (Absolute)) float Yaw = 0;
	UPROPERTY(BlueprintReadWrite, meta = (Accumulate)) bool bFire = false;
};

UCLASS()
class AHover : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Shots = 0;

	SIMULATE(WithOwner) void Fly(const FMoveInput& Move, const FAimInput& Aim)
	{
		SetActorRotation(FRotator(0, Aim.Yaw, 0));
		const FVector Way(Move.Direction.X, Move.Direction.Y, 0);
		AddActorWorldOffset(Way * 500 * Match::DeltaTime());
		if (Aim.bFire) Shots++;
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

All of them together can have about 1 KB per tick. Only the types that your simulated code takes are sent.

{% tabs %}
{% tab title="Unity" %}
## Fill it from the devices

You can also fill an input without a `MonoBehaviour`. Give the struct a `Sample` method, which runs on the player's machine once per tick:

```csharp
public struct Aim : IInput
{
    public Vector2 stick;
    public bool kick;

    void Sample(in Devices devices)
    {
        stick = devices.gamepad.leftStick;
        kick = devices.keyboard.space.down || devices.mouse.left.down;
    }
}
```

* **`devices` has** a `keyboard`, a `mouse`, a `gamepad`, a `touchscreen` and a `pointer`.
* **Each button has** `pressed` (held), `down` (pressed this tick) and `up` (released this tick).
* **If you also call `SetInput`,** `Sample` starts with the values you set and can change them.
{% endtab %}
{% tab title="Godot C#" %}
## Fill it from the devices

You can also fill an input without another node. Give the struct a `Sample` method, which runs on the player's machine once per tick:

```csharp
public struct Aim : IInput
{
    public Vector2 Move;
    public bool Kick;

    public void Sample(Devices devices)
    {
        Move = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
        Kick = devices.keyboard.space.down || devices.mouse.left.down;
    }
}
```

* **`devices` has** a `keyboard` and a `mouse`. If you only read Godot's `Input`, leave out the parameter.
* **Each button has** `pressed` (held), `down` (pressed this tick) and `up` (released this tick).
* **If you also call `SetInput`,** `Sample` starts with the values you set and can change them.
{% endtab %}
{% tab title="Three.js" %}
## Use `sample` and `setInput` together

`sample` starts with the values you last gave to `sim.setInput`, and it can change them. Its changes last for that tick only. To remember something between key presses, such as the chosen lane, store it on the page and send it with `sim.setInput`.
{% endtab %}
{% endtabs %}

## Limit what a cheater can send

A changed game can send any number in your fields. Cheetah only removes NaN and infinity. So limit each value yourself:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Steering : IInput
{
    [Clamp(-1, 1)] public Vector2 move;
    [Clamp(0, 5)] public int weapon;
}
```

`[Clamp(-1, 1)]` limits each axis, so a diagonal can still be longer than 1. Limit its length where you use it: `Vector2.ClampMagnitude(input.move, 1f)`.
{% endtab %}
{% tab title="Godot" %}
```gdscript
var way := input.move.limit_length(1.0)
var weapon := clampi(input.weapon, 0, 5)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public struct Steering : IInput
{
    [Clamp(-1, 1)] public Vector2 Move;
    [Clamp(0, 5)] public int Weapon;
}
```

`[Clamp(-1, 1)]` limits each axis, so a diagonal can still be longer than 1. Limit its length where you use it: `input.Move.LimitLength(1f)`.
{% endtab %}
{% tab title="Three.js" %}
```ts
const x = Math.max(-1, Math.min(1, input.move.x));
const y = Math.max(-1, Math.min(1, input.move.y));
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
const FVector Way = FVector(In.Move.X, In.Move.Y, 0).GetClampedToMaxSize(1);
const int32 Weapon = FMath::Clamp(In.Weapon, 0, 5);
```
{% endtab %}
{% endtabs %}

Keys, sticks and triggers that simulated code reads directly already stay between -1 and 1. How far a mouse moved has no limit. See [Cheating](../../../multiplayer/cheating.md).

{% tabs %}
{% tab title="Unity" %}
## Write your own guess

Add an `Extrapolate` method to the input. It changes the guess for other players' input before each guessed tick. It never runs on real input. This one slows them down, so they [overshoot less when they stop](../../../multiplayer/settings/prediction.md#other-players-overshoot-when-they-stop):

```csharp
void Extrapolate()
{
    move *= 0.7f;       // lower: less overshoot, but shown further behind
}
```

It can only use the input's own fields.
{% endtab %}
{% tab title="Godot C#" %}
## Write your own guess

Add an `Extrapolate` method to the input. It changes the guess for other players' input before each guessed tick. It never runs on real input. This one slows them down, so they [overshoot less when they stop](../../../multiplayer/settings/prediction.md#other-players-overshoot-when-they-stop):

```csharp
public void Extrapolate()
{
    Move *= 0.7f;       // lower: less overshoot, but shown further behind
}
```

It can only use the input's own fields.
{% endtab %}
{% endtabs %}

## Good to know

* **A tap and a number can get separated.** If you send `place` with `slot = 2`, and set `slot = 5` one frame later, the tap can arrive with slot 5. Send the two in one [command](../../../simulated-code/commands.md) instead.
* **A tap before the player's object exists is lost.** Remember it in your script, and send it once the object has spawned.
* **When a player leaves,** their fields go back to the defaults. Absolute fields keep their value, unless they are bools.

{% tabs %}
{% tab title="Unity" %}
* **`SetInput` with a type that no simulated code takes** does nothing. The Console lists the types the game has.
{% endtab %}
{% tab title="Godot" %}
* **A field can also be a simulated node:** `var target: Player`. A field whose name starts with `_` isn't sent.
* **`Purr.set_input` returns `false`** for a type that no simulated code takes. The Output panel lists the types the game has.
{% endtab %}
{% tab title="Godot C#" %}
* **`SetInput` with a type that no simulated code takes** does nothing. The Output panel lists the types the game has.
{% endtab %}
{% tab title="Three.js" %}
* **`setInput` copies the fields,** so you can keep one object and change it.
* **`setInput` throws an error** for a type that no simulated code takes.
{% endtab %}
{% tab title="Unreal" %}
* **A field can also be a pointer to a simulated Actor.** A field without `UPROPERTY` isn't sent.
* **`Session::SetInput` returns `false`** for a type that no simulated code takes. The Output Log lists the types the game has.
{% endtab %}
{% endtabs %}

## Next

* [Taps, holds and late input](../presses-and-holds.md): count presses and holds reliably.
* [Commands](../../../simulated-code/commands.md): send a single request to the match.
