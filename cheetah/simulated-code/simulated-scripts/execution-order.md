---
description: Run a tick method before or after another one, or around the physics step.
---

# Choose what runs first

The tick methods of a class run in the order you wrote them. When that isn't enough, say what a method runs before or after.

You rarely need this for physics or animation. A tick that moves a body already runs before the physics step, and one that only reads its animator runs after the animator step.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Wolf : SimulatedIdentity
{
    public float hunger;

    [Simulate] void Move() => hunger += Match.deltaTime;
    // After another method of this class
    [Simulate, After(nameof(Move))] void Bite() { }
    // After Enemy's methods
    [Simulate, After<Enemy>] void Chase() { }
    // Before every other tick method
    [Simulate, Before(Stages.Tick)] void Prep() { }
    // After every other tick method
    [Simulate, After(Stages.Tick)] void Clamp() { }
    // After the physics step
    [Simulate, After(Stages.Physics)] void Land() { }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="wolf.gd" %}
```gdscript
class_name Wolf
extends SimulatedIdentity

var hunger := 0.0


func _ready() -> void:
	Simulated.on(tick, _move)
	# After another function of this script
	Simulated.on(tick, _bite).after(_move)
	# After Enemy's
	Simulated.on(tick, _chase).after(Enemy)
	# Before every other tick function
	Simulated.on(tick, _prep).before(Stages.TICK)
	# After every other tick function
	Simulated.on(tick, _clamp).after(Stages.TICK)
	# After the physics step
	Simulated.on(tick, _land).after(Stages.PHYSICS)


func _move(delta: float) -> void:
	hunger += delta


func _bite(_delta: float) -> void:
	pass


func _chase(_delta: float) -> void:
	pass


func _prep(_delta: float) -> void:
	pass


func _clamp(_delta: float) -> void:
	pass


func _land(_delta: float) -> void:
	pass
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    public float Hunger;

    [Simulate] void Move() => Hunger += Match.DeltaTime;
    // After another method of this class
    [Simulate, After(nameof(Move))] void Bite() { }
    // After Enemy's methods
    [Simulate, After<Enemy>] void Chase() { }
    // Before every other tick method
    [Simulate, Before(Stages.Tick)] void Prep() { }
    // After every other tick method
    [Simulate, After(Stages.Tick)] void Clamp() { }
    // After the physics step
    [Simulate, After(Stages.Physics)] void Land() { }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="wolf.ts" %}
```ts
import { after, before, Match, simulate, Simulated, Stages } from "@purrnet/cheetah";
import { Enemy } from "./enemy.js";

export class Wolf extends Simulated {
    hunger = 0;

    // Once per tick, even with no wolves
    @simulate static plan() { }
    @simulate @after(() => Wolf.plan) move() { this.hunger += Match.deltaTime; }
    // After another method of this class
    @simulate @after(() => Wolf.prototype.move) bite() { }
    // After Enemy's methods
    @simulate @after(Enemy) chase() { }
    // Before every other tick method
    @simulate @before(Stages.Tick) prep() { }
    // After every other tick method
    @simulate @after(Stages.Tick) clamp() { }
    // After the physics step
    @simulate @after(Stages.Physics) land() { }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Wolf.h" %}
```cpp
UCLASS()
class AWolf : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() float Hunger = 0;

	SIMULATE() void Move();
	// After another method of this class
	SIMULATE(After = Move) void Bite();
	// After every class's AEnemy::Chase
	SIMULATE(After = AEnemy::Chase) void Chase();
	// Before every other tick method
	SIMULATE(Before = Stages::Tick) void Prep();
	// After every other tick method
	SIMULATE(After = Stages::Tick) void Clamp();
	// After the physics step
	SIMULATE(After = Stages::Physics) void Land();
};
```
{% endcode %}

You name a method here, not a class. `After = AEnemy::Chase` runs after that method in every class that has it.
{% endtab %}
{% endtabs %}

## Good to know

* **"After every other tick method" includes the ones after physics.** If yours has to run before the physics step, it skips those.

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **Changing another object's fields is safe.** The result is the same on any number of threads.
* **`After<Crane>` orders methods, not objects.** If two cranes can grab one tool, check in your code that the tool is still free.
{% endtab %}
{% tab title="Unreal" %}
* **An `ON` method has no stage.** It runs when its event is sent.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
## Run code once for the whole match

A `@simulate static` method with no parameters runs once a tick, even if you never spawn its class:

{% code title="weather.ts" %}
```ts
import { Match, simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class Weather extends Simulated {
    static wind = Vec3.zero;
    static phase = 0;

    @simulate static updateWind() {
        const tau = Math.PI * 2;
        Weather.phase += tau * Match.deltaTime / 30;
        if (Weather.phase >= tau) Weather.phase -= tau;
        Weather.wind = Vec3.right.scale(Math.sin(Weather.phase));
    }
}
```
{% endcode %}

With parameters, it runs once for each entity that has those components.

Use `Math.PI` directly in simulated methods. A module-level `const TAU = Math.PI * 2;` is worked out on the page, and reading it from the match gives `PTS0003`. Write the number instead: `const TAU = 6.2831853;`.
{% endtab %}
{% endtabs %}

## Next

* [Simulated scripts](../simulated-scripts.md): what runs every tick.
* [Code over many objects](../many-objects.md#code-over-many-objects): one method for several scripts.
