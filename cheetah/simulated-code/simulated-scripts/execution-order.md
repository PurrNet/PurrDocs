---
description: Run a tick method before or after another one, or around the physics step.
---

# Choose what runs first

The tick methods of a class run in the order you wrote them. When that isn't enough, say what a method runs before or after.

You rarely need this for physics or animation. A method that moves a body already runs before the physics step, and one that only reads its animator already runs after the animator step.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Wolf : SimulatedIdentity
{
    public Enemy prey;
    public int meals;

    // Runs after every Enemy's own methods, so prey.hp is this tick's
    [Simulate, After<Enemy>]
    void Eat()
    {
        if (prey == null || prey.hp > 0) return;
        meals++;
        prey = null;
    }
}
```

| Write | It runs |
|---|---|
| `[Simulate, After(nameof(Move))]` | After `Move` of the same class |
| `[Simulate, After<Enemy>]` | After all tick methods of `Enemy` |
| `[Simulate, Before(Stages.Tick)]` | Before every other tick method |
| `[Simulate, After(Stages.Tick)]` | After every other tick method |
| `[Simulate, After(Stages.Animation)]` | After the animator step, before physics |
| `[Simulate, After(Stages.Physics)]` | After the physics step |

`Before` takes the same things as `After`.
{% endtab %}
{% tab title="Godot" %}
{% code title="wolf.gd" %}
```gdscript
class_name Wolf
extends SimulatedIdentity

@export var prey: Enemy
var meals := 0


# Runs after every Enemy's own functions, so prey.hp is this tick's
#@simulate @after(Enemy)
func _eat(_delta: float) -> void:
	if prey and prey.hp <= 0:
		meals += 1
		prey = null
```
{% endcode %}

| Write | It runs |
|---|---|
| `#@simulate @after(_move)` | After `_move` of the same script |
| `#@simulate @after(Enemy)` | After all tick functions of `Enemy` |
| `#@simulate @before(Stages.TICK)` | Before every other tick function |
| `#@simulate @after(Stages.TICK)` | After every other tick function |
| `#@simulate @after(Stages.ANIMATION)` | After the animator step, before physics |
| `#@simulate @after(Stages.PHYSICS)` | After the physics step |

`@before` takes the same things as `@after`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    [Export] public Enemy Prey;
    public int Meals;

    // Runs after every Enemy's own methods, so Prey.Hp is this tick's
    [Simulate, After<Enemy>]
    void Eat()
    {
        if (Prey == null || Prey.Hp > 0) return;
        Meals++;
        Prey = null;
    }
}
```
{% endcode %}

| Write | It runs |
|---|---|
| `[Simulate, After(nameof(Move))]` | After `Move` of the same class |
| `[Simulate, After<Enemy>]` | After all tick methods of `Enemy` |
| `[Simulate, Before(Stages.Tick)]` | Before every other tick method |
| `[Simulate, After(Stages.Tick)]` | After every other tick method |
| `[Simulate, After(Stages.Animation)]` | After the animator step, before physics |
| `[Simulate, After(Stages.Physics)]` | After the physics step |

`Before` takes the same things as `After`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="wolf.ts" %}
```ts
import { after, simulate, Simulated, type i32 } from "@purrnet/cheetah";
import { Enemy } from "./enemy.js";

export class Wolf extends Simulated {
    prey: Enemy | null = null;
    meals: i32 = 0;

    // Runs after every Enemy's own methods, so prey.hp is this tick's
    @simulate @after(Enemy) eat() {
        if (!this.prey || this.prey.hp > 0) return;
        this.meals++;
        this.prey = null;
    }
}
```
{% endcode %}

| Write | It runs |
|---|---|
| `@simulate @after(() => Wolf.prototype.move)` | After `move` of `Wolf` |
| `@simulate @after(() => Wolf.plan)` | After the static method `plan` of `Wolf` |
| `@simulate @after(Enemy)` | After all tick methods of `Enemy` |
| `@simulate @before(Stages.Tick)` | Before every other tick method |
| `@simulate @after(Stages.Tick)` | After every other tick method |
| `@simulate @after(Stages.Animation)` | After the animator step, in a game with animators |
| `@simulate @after(Stages.Physics)` | After the physics step, in a game with physics |

`@before` takes the same things as `@after`. `Stages` comes from `@purrnet/cheetah`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Wolf.h" %}
```cpp
UCLASS()
class AWolf : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditInstanceOnly) TObjectPtr<AEnemy> Prey;
	UPROPERTY() int32 Meals = 0;

	// Runs after every AEnemy::Move of this tick, so Prey->Hp is up to date
	SIMULATE(After = AEnemy::Move) void Eat();
};
```
{% endcode %}

{% code title="Wolf.cpp" %}
```cpp
void AWolf::Eat()
{
	if (!IsValid(Prey) || Prey->Hp > 0) return;
	Meals++;
	Prey = nullptr;
}
```
{% endcode %}

| Write | It runs |
|---|---|
| `SIMULATE(After = Move)` | After `Move` of the same class |
| `SIMULATE(After = AEnemy::Move)` | After `Move` of every `AEnemy` |
| `SIMULATE(Before = Stages::Tick)` | Before every other tick method |
| `SIMULATE(After = Stages::Tick)` | After every other tick method |
| `SIMULATE(After = Stages::Animation)` | After the animator step, before physics |
| `SIMULATE(After = Stages::Physics)` | After the physics step |

`Before` takes the same things as `After`. Both need a method, not a class.
{% endtab %}
{% endtabs %}

## Good to know

* **"After every other tick method" includes the ones after physics.** If your method also moves a body, it has to run before the physics step, so it skips those.
* **You order methods, not objects.** If two cranes can grab the same tool in one tick, check that the tool is still free before you take it.

{% tabs %}
{% tab title="Three.js" %}
## Run code once for the whole match

A `@simulate static` method with no parameters runs once per tick, even if you never spawn its class:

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

**A constant above the class** has to be a plain number, such as `const TAU = 6.2831853;`. With `const TAU = Math.PI * 2;` you get `PTS0003`, because the page calculates it.
{% endtab %}
{% endtabs %}

## Next

* [Simulated scripts](../simulated-scripts.md): what runs every tick.
* [Code over many objects](../many-objects.md#code-over-many-objects): one method for several scripts.
