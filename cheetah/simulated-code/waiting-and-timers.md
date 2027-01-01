---
description: Make your gameplay code wait a number of seconds or ticks, at the same moment on every machine.
---

# Timers and waiting

Use a wait for what should happen later: a mine that arms itself, a gun that reloads, a door that closes after three seconds. Every machine wakes up on the same tick.

## Wait a few seconds

This mine arms itself a second after it spawns, and explodes three seconds later:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections;

public class TimedMine : SimulatedIdentity
{
    public bool armed;

    [On<Events.Spawned>]
    IEnumerator ArmAndExplode()
    {
        yield return new WaitForSeconds(1);
        armed = true;
        yield return new WaitForSeconds(3);
        Destroy(gameObject);
    }
}
```

[Coroutines](../unity/coroutines.md) work as you know them. You can also write it with `await`:

```csharp
[On<Events.Spawned>]
async PurrTask ArmAndExplode()
{
    await Wait.Seconds(1);
    armed = true;
    await Wait.Seconds(3);
    Destroy(gameObject);
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="timed_mine.gd" %}
```gdscript
class_name TimedMine
extends SimulatedIdentity

var armed := false


#@on(spawned)
func _on_spawned() -> void:
	arm_and_explode()


func arm_and_explode() -> void:
	await get_tree().create_timer(1.0).timeout
	armed = true
	await get_tree().create_timer(3.0).timeout
	queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="TimedMine.cs" %}
```csharp
public partial class TimedMine : SimulatedIdentity
{
    public bool Armed;

    [On<Events.Spawned>]
    async PurrTask ArmAndExplode()
    {
        await Wait.Seconds(1);
        Armed = true;
        await Wait.Seconds(3);
        QueueFree();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="timed-mine.ts" %}
```ts
import { Events, Match, on, Simulated } from "@purrnet/cheetah";

export class TimedMine extends Simulated {
    armed = false;

    @on(Events.Spawned) async armAndExplode() {
        await Match.wait(1);
        this.armed = true;
        await Match.wait(3);
        this.destroy();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="TimedMine.h" %}
```cpp
UCLASS()
class ATimedMine : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() bool bArmed = false;

	ON(Spawned) FMatchTask ArmAndExplode()
	{
		co_await Match::Wait(1);
		bArmed = true;
		co_await Match::Wait(3);
		Destroy();
	}
};
```
{% endcode %}

In a Blueprint, use **Delay**. See [Blueprints](../unreal/blueprints/details.md#wait-with-delay).
{% endtab %}
{% endtabs %}

## Choose how to wait

{% tabs %}
{% tab title="Unity" %}
| Wait for | In a coroutine | In an `async PurrTask` method |
|---|---|---|
| Seconds | `yield return new WaitForSeconds(1)` | `await Wait.Seconds(1)` |
| Ticks | `yield return null` waits one | `await Wait.Ticks(5)` |
| A condition | `yield return new WaitUntil(() => ready)` | |

`Invoke`, `InvokeRepeating` and `CancelInvoke` work too.
{% endtab %}
{% tab title="Godot" %}
| Write | It waits for |
|---|---|
| `await get_tree().create_timer(1.0).timeout` | Seconds |
| `await get_tree().physics_frame` | One tick |
| `await reload()` | Your own function that waits |
| `await door.close()` | A function that waits on another simulated node |

If you call such a function without `await`, your code goes on right away, as `_on_spawned` does above.
{% endtab %}
{% tab title="Godot C#" %}
| Write | It waits for |
|---|---|
| `await Wait.Seconds(1)` | Seconds |
| `await Wait.Ticks(5)` | Ticks |
| `await Wait.NextTick()` | One tick |

Godot's own waits also work in simulated code:

* `await ToSignal(GetTree().CreateTimer(1), SceneTreeTimer.SignalName.Timeout)`
* `await ToSignal(GetTree(), SceneTree.SignalName.PhysicsFrame)`
{% endtab %}
{% tab title="Three.js" %}
| Write | It waits for |
|---|---|
| `await Match.wait(1)` | Seconds |
| `await Match.nextTick()` | One tick |
| `await this.reload()` | Your own `async` method, and gives you its result |

If you call an `async` method without `await`, your code goes on right away.
{% endtab %}
{% tab title="Unreal" %}
| Write | It waits for |
|---|---|
| `co_await Match::Wait(1);` | Seconds |
| `co_await Match::NextTick();` | One tick |
| `co_await Match::WaitUntil([this] { return bReady; });` | A condition. `WaitWhile` is the opposite |
| `co_await Reload();` | Your own method that waits |

If you call such a method without `co_await`, your code goes on right away.
{% endtab %}
{% endtabs %}

## Stop a wait

{% tabs %}
{% tab title="Unity" %}
Stop a coroutine with `StopCoroutine`. Here, putting the gun away stops the reload:

```csharp
using System.Collections;

public class Gun : SimulatedIdentity
{
    public int ammo = 6;
    Coroutine reloading;

    [Command, WithOwnership]
    public void Fire()
    {
        if (ammo > 0) ammo--;
        else if (reloading == null) reloading = StartCoroutine(Reload());
    }

    [Command, WithOwnership]
    public void Holster()
    {
        if (reloading != null) StopCoroutine(reloading);
        reloading = null;
    }

    IEnumerator Reload()
    {
        yield return new WaitForSeconds(1.5f);
        ammo = 6;
        reloading = null;
    }
}
```

You can't stop an `async` method. Use a coroutine if you need that.
{% endtab %}
{% tab title="Godot" %}
You can't stop a wait, so check after it whether it still counts. This bomb gives each fuse a number:

{% code title="bomb.gd" %}
```gdscript
class_name Bomb
extends SimulatedIdentity

var fuse := 0


#@command @with_ownership
func light() -> void:
	fuse += 1
	burn(fuse)


#@command @with_ownership
func put_out() -> void:
	fuse += 1


func burn(mine: int) -> void:
	await get_tree().create_timer(3.0).timeout
	if fuse == mine:   # nobody put it out
		queue_free()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
You can't stop a wait, so check after it whether it still counts. This bomb gives each fuse a number:

{% code title="Bomb.cs" %}
```csharp
public partial class Bomb : SimulatedIdentity
{
    public int Fuse;

    [Command, WithOwnership]
    public void Light()
    {
        Fuse++;
        Burn(Fuse);
    }

    [Command, WithOwnership]
    public void PutOut() => Fuse++;

    async PurrTask Burn(int mine)
    {
        await Wait.Seconds(3);
        if (Fuse == mine) QueueFree();   // nobody put it out
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
You can't stop a wait, so check after it whether it still counts. This bomb gives each fuse a number:

{% code title="bomb.ts" %}
```ts
import {
    command, Match, Simulated, withOwnership, type i32,
} from "@purrnet/cheetah";

export class Bomb extends Simulated {
    fuse: i32 = 0;

    @command @withOwnership light() {
        this.fuse += 1;
        this.burn(this.fuse);
    }

    @command @withOwnership putOut() {
        this.fuse += 1;
    }

    async burn(mine: i32) {
        await Match.wait(3);
        if (this.fuse === mine) this.destroy();   // nobody put it out
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Keep the task that the call returns. Here, putting the gun away stops the reload:

{% code title="Gun.h" %}
```cpp
UCLASS()
class AGun : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Ammo = 6;
	UPROPERTY() FMatchTask Reloading;

	COMMAND(WithOwnership) void Fire()
	{
		if (Ammo > 0) Ammo--;
		else if (!Reloading.IsRunning()) Reloading = Reload();
	}

	COMMAND(WithOwnership) void Holster() { Reloading.Cancel(); }

	FMatchTask Reload()
	{
		co_await Match::Wait(1.5f);
		Ammo = 6;
	}
};
```
{% endcode %}

## Use a timer

Unreal's own timers work in simulated code. This turret shoots every half second, six times:

{% code title="Turret.h" %}
```cpp
UCLASS()
class ATurret : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FTimerHandle Aiming;
	UPROPERTY() int32 Shots = 0;

	ON(Spawned) void Begin()
	{
		GetWorldTimerManager().SetTimer(
			Aiming, this, &ATurret::Shoot, 0.5f, true);
	}

	void Shoot()
	{
		Shots++;
		if (Shots == 6) GetWorldTimerManager().ClearTimer(Aiming);
	}
};
```
{% endcode %}

Give the timer a method of the same class that takes no parameters. A lambda gives an error. `SetLifeSpan(3)` works too, and destroys the Actor after three seconds.
{% endtab %}
{% endtabs %}

## Good to know

* **Waits follow the match clock.** They stop during a [pause](time-scale.md) and take longer in slow motion.
* **A wait in seconds lasts whole ticks,** and at least one.
* **A wait ends when its object is destroyed.**
* **A player who joins later** gets the countdowns that are running, and theirs end on the same tick.

{% tabs %}
{% tab title="Godot" %}
* **To wait through a pause,** pass `true` as the fourth value: `create_timer(1.0, true, false, true)`.
* **Any other `await` gives an error** in simulated code (PGD0062).
{% endtab %}
{% tab title="Godot C#" %}
* **To wait through a pause,** use Godot's timer: `CreateTimer(1, ignoreTimeScale: true)`.
{% endtab %}
{% tab title="Three.js" %}
* **A `@simulate` or `@command` method can't be `async`.** Have it call one that is.
* **You can't call another object's `async` method.** Send that object an [event](events.md), and wait in its `async @on(...)` method.
{% endtab %}
{% tab title="Unreal" %}
* **A `SIMULATE` or `COMMAND` method can't wait.** Have it call one that does.
* **Test an Actor after a wait** if the method kept a pointer to it. It may be destroyed by then.
* **A Blueprint's Timeline** works too. Leave **AutoPlay** off, and wire a simulated event, such as **On Spawned (Simulated)**, to its **Play**. C++ has no Timelines in simulated code.
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity" %}
* [Coroutines](../unity/coroutines.md): everything you can yield, stop and start.
{% endtab %}
{% endtabs %}

* [Pause, slow motion and the match clock](time-scale.md): stop or slow down every wait.
* [Long work on another thread](workers.md): do heavy work without a stutter.
