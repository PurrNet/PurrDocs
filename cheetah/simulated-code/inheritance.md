---
description: Build simulated classes on top of a shared base class, abstract ones included, with overrides, base calls and searches that find every class under the base.
---

# Simulated classes under other classes

A simulated class can derive from another simulated class, including an abstract one. This works the way it does anywhere else in your language: you override the base's methods, call the base's body from an override, find every object of the base, and test which class a particular one is.

Use it when several kinds of object share most of their behavior, like pickups that all spin and all give points, but each gives a different number of points or moves a little differently.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: a Blueprint graph that overrides a C++ virtual method, and two methods of one name
(overloads) where one is the match's. A Blueprint of a simulated C++ class, and a child Blueprint of a Blueprint, work:
a child's event runs after its parent's (see [Blueprints](../unreal/blueprints.md)).
{% endhint %}
{% endtab %}
{% endtabs %}

## An example: pickups

Here the base, `Pickup`, is abstract. It has a method that each class under it gives a body (`Points`), and a tick method that a class may override (`Spin`). A coin gives its own points. A jump boost gives one point and overrides the tick: it calls the base's body first, then bobs up and down.

{% tabs %}
{% tab title="Unity" %}
```csharp
public abstract class Pickup : SimulatedIdentity
{
    public abstract int Points();

    [Simulate]
    protected virtual void Spin()
    {
        transform.Rotate(0, 90 * Match.deltaTime, 0);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="pickup.gd" %}
```gdscript
class_name Pickup
extends SimulatedIdentity


func _ready() -> void:
	Simulated.on(tick, _spin)


func points() -> int:
	return 0


func _spin(delta: float) -> void:
	rotate_y(delta)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Pickup.cs" %}
```csharp
public abstract partial class Pickup : SimulatedIdentity
{
    public abstract int Points();

    [Simulate]
    protected virtual void Spin()
    {
        Rotation += new Vector3(0, Match.DeltaTime, 0);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="pickup.ts" %}
```ts
import { Match, Quat, simulate, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export abstract class Pickup extends Simulated {
    abstract points(): i32;

    @simulate spin() {
        this.rotation = this.rotation.mul(Quat.axisAngle(Vec3.up, Match.deltaTime));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Pickup.h" %}
```cpp
UCLASS(Abstract)
class APickup : public ASimulatedActor
{
	GENERATED_BODY()

public:
	virtual int32 Points() const PURE_VIRTUAL(APickup::Points, return 0;);

	SIMULATE() virtual void Spin();
};
```
{% endcode %}

{% code title="Pickup.cpp" %}
```cpp
void APickup::Spin()
{
	AddActorLocalRotation(FRotator(0, 90 * Match::DeltaTime(), 0));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

The coin, in a file of its own:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Coin : Pickup
{
    public int bonusPoints = 5;

    public override int Points() => bonusPoints;
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="coin.gd" %}
```gdscript
class_name Coin
extends Pickup

@export var bonus_points := 5


func points() -> int:
	return bonus_points
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Coin.cs" %}
```csharp
public partial class Coin : Pickup
{
    [Export] public int BonusPoints = 5;

    public override int Points() => BonusPoints;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="coin.ts" %}
```ts
import { type i32 } from "@purrnet/cheetah";
import { Pickup } from "./pickup.js";

export class Coin extends Pickup {
    bonusPoints: i32 = 5;

    points(): i32 { return this.bonusPoints; }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Coin.h" %}
```cpp
UCLASS()
class ACoin : public APickup
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) int32 BonusPoints = 5;

	virtual int32 Points() const override { return BonusPoints; }
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

The jump boost, in a file of its own:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class JumpBoost : Pickup
{
    public float duration = 5f;

    public override int Points() => 1;

    [Simulate]
    protected override void Spin()
    {
        base.Spin();                                   // Pickup's turn, then a bob of its own
        transform.localPosition += Vector3.up * Mathf.Sin(Match.time * 3) * 0.01f;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="jump_boost.gd" %}
```gdscript
class_name JumpBoost
extends Pickup

@export var duration := 5.0


func points() -> int:
	return 1


func _spin(delta: float) -> void:
	super(delta)                                  # Pickup's turn, then a bob of its own
	position.y += sin(Match.time * 3.0) * 0.01
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="JumpBoost.cs" %}
```csharp
public partial class JumpBoost : Pickup
{
    [Export] public float Duration = 5f;

    public override int Points() => 1;

    [Simulate]
    protected override void Spin()
    {
        base.Spin();                                   // Pickup's turn, then a bob of its own
        Position += Vector3.Up * Mathf.Sin(Match.Time * 3) * 0.01f;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="jump_boost.ts" %}
```ts
import { Match, Vec3, type i32 } from "@purrnet/cheetah";
import { Pickup } from "./pickup.js";

export class JumpBoost extends Pickup {
    duration = 5;

    points(): i32 { return 1; }

    override spin() {                                  // no mark: a @simulate, as Pickup's
        super.spin();                                  // Pickup's turn, then a bob of its own
        this.position = this.position.add(Vec3.up.scale(Math.sin(Match.time * 3) * 0.01));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="JumpBoost.h" %}
```cpp
UCLASS()
class AJumpBoost : public APickup
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Duration = 5;

	virtual int32 Points() const override { return 1; }
	virtual void Spin() override;                      // no mark: a SIMULATE, as APickup's
};
```
{% endcode %}

{% code title="JumpBoost.cpp" %}
```cpp
void AJumpBoost::Spin()
{
	Super::Spin();                                     // APickup's turn, then a bob of its own
	AddActorWorldOffset(FVector::UpVector * FMath::Sin(Match::Time() * 3));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

A collector finds every pickup near it, whichever class it is, adds its points and removes it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Collector : SimulatedIdentity
{
    public int score;
    public float boosted;

    [Simulate]
    void Collect()
    {
        foreach (var pickup in FindAll<Pickup>())     // every Coin and every JumpBoost
        {
            if (Vector3.Distance(pickup.transform.position, transform.position) > 1) continue;
            score += pickup.Points();                  // the Coin's or the JumpBoost's
            if (pickup is JumpBoost boost) boosted = boost.duration;
            Destroy(pickup.gameObject);
        }
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="collector.gd" %}
```gdscript
class_name Collector
extends SimulatedIdentity

var score := 0
var boosted := 0.0


func _ready() -> void:
	Simulated.on(tick, _collect)


func _collect(_delta: float) -> void:
	for pickup: Pickup in Simulated.find_all(Pickup):        # every Coin and every JumpBoost
		if pickup.global_position.distance_to(global_position) > 1.0:
			continue
		score += pickup.points()                              # the Coin's or the JumpBoost's
		if pickup is JumpBoost:
			boosted = (pickup as JumpBoost).duration
		pickup.queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Collector.cs" %}
```csharp
public partial class Collector : SimulatedIdentity
{
    public int Score;
    public float Boosted;

    [Simulate]
    void Collect()
    {
        foreach (var pickup in FindAll<Pickup>())     // every Coin and every JumpBoost
        {
            if (pickup.GlobalPosition.DistanceTo(GlobalPosition) > 1) continue;
            Score += pickup.Points();                  // the Coin's or the JumpBoost's
            if (pickup is JumpBoost boost) Boosted = boost.Duration;
            pickup.QueueFree();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="collector.ts" %}
```ts
import { simulate, Simulated, type i32 } from "@purrnet/cheetah";
import { JumpBoost } from "./jump_boost.js";
import { Pickup } from "./pickup.js";

export class Collector extends Simulated {
    score: i32 = 0;
    boosted = 0;

    @simulate collect() {
        for (const pickup of Pickup.findAll()) {       // every Coin and every JumpBoost
            if (pickup.position.distance(this.position) > 1) continue;
            this.score += pickup.points();             // the Coin's or the JumpBoost's
            if (pickup instanceof JumpBoost) this.boosted = pickup.duration;
            pickup.destroy();
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Collector.cpp" %}
```cpp
void ACollector::Collect()                             // SIMULATE() void Collect();
{
	for (APickup* Pickup : Match::FindAll<APickup>())  // every ACoin and every AJumpBoost
	{
		if (FVector::Dist(Pickup->GetActorLocation(), GetActorLocation()) > 100) continue;
		Score += Pickup->Points();                     // the ACoin's or the AJumpBoost's
		if (AJumpBoost* Boost = Cast<AJumpBoost>(Pickup)) Boosted = Boost->Duration;
		Pickup->Destroy();
	}
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## How it works in the match

- **Each class holds the fields it declares.** A `Coin` holds its own fields and `Pickup`'s, and is found both as a `Coin` and as a `Pickup`.
- **Finding the base finds every class under it.** A search for `Pickup`, in simulated code and in this machine's code, gives every `Coin` and every `JumpBoost`. Test which one it is the way your language does, and read the class's own fields after the test.
- **An override runs for the objects of its class**, both where the base's own code calls the method and where it is called through a reference of the base's type. Which body runs is known when the game is built, so a call costs what a plain call does; only a call through a reference tests the object's class.
- **An override calls the base's body where it wants it**: before its own lines, after them, or not at all.
- **This machine's code is inherited too.** The base's views and local handlers run for the classes under it, and an override runs in place of the base's.

{% tabs %}
{% tab title="Unity" %}
In plain C#, `UnityEngine.Object.FindObjectsByType<Pickup>(FindObjectsSortMode.None)` finds active Unity objects of the base class and its subclasses. In simulated code use `FindAll<Pickup>()`. A scene's field typed by the base (`public Pickup next;`) takes an object of any class under it.
{% endtab %}
{% tab title="Godot" %}
A script extends a simulated script by its `class_name` (`extends Pickup`) or by its file (`extends "res://pickup.gd"`).

What the base registers in `_ready()` holds for the scripts under it. A script that writes `_spin` again replaces the base's function for its own nodes, and the base's `Simulated.on(tick, _spin)` calls it. A script under another may have a `_ready()` of its own for what only it registers.
{% endtab %}
{% tab title="Three.js" %}
An override of a `@simulate` or `@on(...)` method takes no mark: it is the same kind of method as the one it replaces, and runs in the same order.

`Pickup.spawn({...})` of an abstract class is refused: spawn a class under it. Give each field to `spawn`, whichever class declares it (`Coin.spawn({ bonusPoints: 7 })`).
{% endtab %}
{% tab title="Unreal" %}
An override of a `SIMULATE` or `ON` method is the match's with no mark of its own, and keeps its base's `After`,
`Before` and `WithOwner`. It may repeat the same mark with an order of its own; another mark is an error.
`SIMULATE(After = APickup::Spin)` runs after every class's `Spin`.

`Super::Spin()` and `APickup::Spin()` run that class's own body. `final`, `PURE_VIRTUAL(...)` and `= 0` are read as C++
has them. `Cast<T>` tests which class an Actor is.
{% endtab %}
{% endtabs %}

## Refused

These are refused when you build, at the line, with what to write instead.

{% tabs %}
{% tab title="Unity / Godot C#" %}
- **Hiding a member of the base** (`new`, or the same name without `override`), and an override marked as another kind (PCS0501): mark the base's member `virtual` and write `override`, or give the member its own name.
- **An abstract method called where no class the code runs for gives it a body** (PCS0501): give it a body under that class, or make it `virtual` with a body in the base.
- **A `[Command]` overridden, or one that calls what a class under it overrides** (PCS0501): a command is one for every class. Send an event in it and hear it in a `virtual` `[On<T>]` method that each class overrides (see [Events](events.md)).
- **A generic simulated class** (PCS0500): write a class for each type, with what they share in a base class.
- **`is` or `as` on the method's own object** (PCS0534): write a virtual method each class overrides.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
- **A base class in another assembly** (PCS0501): keep both classes in one assembly.
{% endtab %}
{% tab title="Godot" %}
- **`super` of a function no script above has** (PGD0081).
- **A function that a command of the base reaches, written again under it** (PGD0080): a command is one for every script. Emit a signal in the command and handle it in a function each script writes again (see [Events](events.md)).
{% endtab %}
{% tab title="Three.js" %}
- **`this instanceof Coin`** in a method a class under it overrides (PTS0002): override the method instead.
- **`spawn` of an abstract class** (PTS0002), and **`instanceof` of a class the reference can never be** (PTS0002).
- **An override marked as another kind** (PTS0004): leave its mark out.
- **A `@command` overridden, or one that calls what a class under it overrides** (PTS0004): send an event in it and hear it in an `@on(...)` method each class overrides (see [Events](events.md)).
- **A field a class above declares, declared again** (PTS0008), and **an event or an input class under another** (PTS0008).
{% endtab %}
{% tab title="Unreal" %}
- **A `virtual` `COMMAND`** (PUE0002): a command is sent by the class that has it. Have it call a virtual method.
- **An override that changes its Actor and returns a value, called where it may not run** (right of `&&` or `||`, in
  `?:`, or a `while`'s condition) (PUE0002): put it in a local on the line before.
- **`Super::M()` where no simulated base has an `M`** (PUE0007).
{% endtab %}
{% endtabs %}

## Next

- [Simulated scripts](simulated-scripts.md): the rules every simulated class follows.
- [Events](events.md): the way around overriding a command.
- [Commands and ownership](commands.md): why a command is one for every class.
