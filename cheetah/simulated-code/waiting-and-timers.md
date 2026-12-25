---
description: Make your gameplay code wait a number of seconds or ticks, at the same moment on every machine.
---

# Timers and waiting

Use a wait when something should happen later: a mine that arms itself, a gun that reloads, a door that closes after three seconds. The wait is part of the match, so every machine wakes up on the same *tick* (a fixed step of the match's time).

## Wait a few seconds

{% tabs %}
{% tab title="Unity" %}
This mine waits 0.4 seconds after it spawns and arms itself. Then it waits again and destroys itself:

```csharp
public class TimedMine : SimulatedIdentity
{
    public bool armed;

    [On<Events.Spawned>]
    async PurrTask ArmAndDetonate()
    {
        await Wait.Seconds(0.4f);
        armed = true;
        await Wait.Seconds(0.4f);
        Destroy(gameObject);
    }
}
```

What's new here:

- `async PurrTask` marks a method that can wait.
- `await Wait.Seconds(0.4f)` waits 0.4 seconds of the match. The lines after it run when the wait ends.
{% endtab %}

{% tab title="Godot" %}
This mine waits 0.4 seconds after it spawns and arms itself. Then it waits again and frees itself:

{% code title="timed_mine.gd" %}
```gdscript
class_name TimedMine
extends SimulatedIdentity

var armed := false


func _ready() -> void:
	Simulated.on(spawned, _on_spawned)


func _on_spawned() -> void:
	arm_and_detonate()


func arm_and_detonate() -> void:
	await get_tree().create_timer(0.4).timeout
	armed = true
	await get_tree().create_timer(0.4).timeout
	queue_free()
```
{% endcode %}

You wait with Godot's own `await` and `create_timer`. In simulated code (code that is part of the match), the timer counts the match's time.
{% endtab %}

{% tab title="Godot C#" %}
This mine waits 0.4 seconds after it spawns and arms itself. Then it waits again and frees itself:

{% code title="TimedMine.cs" %}
```csharp
public partial class TimedMine : SimulatedIdentity
{
    public bool Armed;

    [On<Events.Spawned>]
    async PurrTask ArmAndDetonate()
    {
        await Wait.Seconds(0.4f);
        Armed = true;
        await Wait.Seconds(0.4f);
        QueueFree();
    }
}
```
{% endcode %}

What's new here:

- `async PurrTask` marks a method that can wait.
- `await Wait.Seconds(0.4f)` waits 0.4 seconds of the match. The lines after it run when the wait ends.
{% endtab %}

{% tab title="Three.js" %}
This mine waits 0.4 seconds after it spawns and arms itself. Then it waits again and destroys itself:

```ts
import { Events, Match, on, Simulated } from "@purrnet/cheetah";

export class TimedMine extends Simulated {
    armed = false;

    @on(Events.Spawned) async armAndDetonate() {
        await Match.wait(0.4);
        this.armed = true;
        await Match.wait(0.4);
        this.destroy();
    }
}
```

What's new here:

- An `async` method can wait.
- `await Match.wait(0.4)` waits 0.4 seconds of the match. The lines after it run when the wait ends.
{% endtab %}

{% tab title="Unreal" %}
This target from the Arena sample goes down after three hits and comes back three seconds later:

{% code title="Target.h (part of it)" %}
```cpp
	UPROPERTY() int32 Hp = 3;
	UPROPERTY() bool bDown = false;
	UPROPERTY() FVector Home = FVector::ZeroVector;
	UPROPERTY() FMatchTask Rising;

	ON(Damaged) void Hurt(const FDamaged& D);
	ON(Restarted) void Reset();

private:
	FMatchTask RiseLater();
	void Rise();
```
{% endcode %}

{% code title="Target.cpp (part of it)" %}
```cpp
void ATarget::Hurt(const FDamaged& D)
{
	if (bDown) return;
	Hp -= D.Amount;
	if (Hp > 0) return;
	if (D.From) D.From->Send(FScored{.Points = 1});
	bDown = true;
	SetActorLocation(Home - FVector(0, 0, 500));
	Rising = RiseLater();
}

FMatchTask ATarget::RiseLater()
{
	co_await Match::Wait(3);
	Rise();
}

void ATarget::Reset()
{
	Rising.Cancel();
	Rise();
}
```
{% endcode %}

What's new here:

- A method that waits returns an `FMatchTask`.
- `co_await Match::Wait(3)` waits three seconds of the match. The lines after it run when the wait ends.
- `Rising` keeps the task in a `UPROPERTY`, so `Reset` can stop it with `Rising.Cancel()`.
{% endtab %}
{% endtabs %}

## Choose how to wait

{% tabs %}
{% tab title="Unity" %}
| You write | What it does |
|---|---|
| `await Wait.Seconds(seconds)` | Waits that many seconds of the match |
| `await Wait.Ticks(ticks)` | Waits a number of ticks |

A method that waits can be an `[On<T>]` handler, as above, or a helper that your simulated code calls.

If you prefer Unity's coroutines, they work too. See [Coroutines](#coroutines).
{% endtab %}

{% tab title="Godot" %}
| You write | What it does |
|---|---|
| `await get_tree().create_timer(seconds).timeout` | Waits that many seconds of the match |
| `await get_tree().physics_frame` | Waits one tick |
| `await` on a function of this script that waits | Runs that function and goes on when it ends |

You can also call a function that waits without `await`. It runs on its own while the caller carries on. `_on_spawned` above calls `arm_and_detonate()` this way.
{% endtab %}

{% tab title="Godot C#" %}
| You write | What it does |
|---|---|
| `await Wait.Seconds(seconds)` | Waits that many seconds of the match |
| `await Wait.Ticks(ticks)` | Waits a number of ticks |
| `await Wait.NextTick()` | Waits one tick |

A method that waits can be an `[On<T>]` handler, as above, or a helper that your simulated code calls.

Godot's own waits also count the match's time in simulated code:

- `await ToSignal(GetTree().CreateTimer(seconds), SceneTreeTimer.SignalName.Timeout)` waits that many seconds.
- `await ToSignal(GetTree(), SceneTree.SignalName.PhysicsFrame)` waits one tick.
{% endtab %}

{% tab title="Three.js" %}
| You write | What it does |
|---|---|
| `await Match.wait(seconds)` | Waits that many seconds of the match |
| `await Match.nextTick()` | Waits one tick |
| `await this.method()` | Runs an `async` method of the class, goes on when it ends, and gives you what it returns |

A method that waits can be an `@on(...)` handler, as above, or a method that your simulated code calls.

You can also call an `async` method without `await`. It runs on its own while the caller carries on.
{% endtab %}

{% tab title="Unreal" %}
| You write | What it does |
|---|---|
| `co_await Match::Wait(Seconds);` | Waits that many seconds of the match |
| `co_await Match::NextTick();` | Waits one tick |
| `co_await Reload(4);` | Runs another method of the class that waits, and goes on when it ends |
| `co_await Again;` | Waits for a task you kept |
| `co_return;` | Ends the method early. A plain `return` gives an error |

A method that waits can be an `ON` method, such as `ON(Lit) FMatchTask Burn(const FLit& Lit);`, or a helper that your simulated code calls.

To wait for a condition, write `co_await Match::WaitUntil([this] { return bReady; });`. It asks once a tick. `WaitWhile` waits as long as the condition is true.

In a Blueprint, use **Delay**, **Delay Until Next Tick** or **Retriggerable Delay**. They count the match's time in any simulated graph. See [Blueprints](../unreal/blueprints.md).

### Use a timer

`GetWorldTimerManager()` in simulated code is the match's. A timer you set there counts the match's time, and is rolled back with it:

{% code title="Turret.h" %}
```cpp
UCLASS()
class ATurret : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FTimerHandle Aiming;
	UPROPERTY() int32 Shots = 0;

	ON(Spawned) void Begin() { GetWorldTimerManager().SetTimer(Aiming, this, &ATurret::Shoot, 0.5f, true); }

	void Shoot()
	{
		Shots++;
		if (Shots == 6) GetWorldTimerManager().ClearTimer(Aiming);
	}
};
```
{% endcode %}

- `SetTimerForNextTick`, `PauseTimer`, `UnPauseTimer`, `IsTimerActive` and `GetTimerRemaining` work too.
- A timer calls a method of its own class that takes nothing. A lambda gives an error.
- In a Blueprint, use **Set Timer by Event** or **Set Timer by Function Name**.
- `SetLifeSpan(3)` destroys the Actor after three seconds of the match.

### Use a Timeline

A Blueprint's **Timeline** can play in the match, so a door is as far open for every player:

1. In your simulated Blueprint's Event Graph, choose **Add Timeline** and draw its tracks as usual.
2. Wire a simulated event, such as **On Spawned (Simulated)**, to its **Play**.
3. Wire its **Update** to what it moves. **Update**, **Finished** and event tracks run in the match.

Leave **AutoPlay** off. A Timeline with it on plays on each machine by itself, and can't change the match.

C++ has no Timelines in simulated code. Keep a time in a variable, and read a curve at it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
## Cancel a wait

You can't stop a wait once it has started. Instead, make it do nothing when it wakes up:

1. Keep an integer field on the object, such as `job`.
2. Add one to it each time you start or cancel the job.
3. Pass the current number to the method that waits, as a parameter such as `int mine`.
4. After each wait, write `if (job != mine) return;` before you apply the result.

The old wait still wakes up, but it can't finish a job that replaced it. If the job had reserved items, return them when you cancel. Another player can then use them right away.
{% endtab %}

{% tab title="Unreal" %}
## Stop a wait

Calling a method that waits starts it. It runs until its first wait, then your code carries on. Keep what the call returns in a `UPROPERTY() FMatchTask`:

- `Rising.Cancel()` ends the task where it waits. A task that is already done stays as it is.
- `Rising.IsRunning()` tells you whether the task has started and has more to do.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Coroutines

You write a coroutine as in any Unity script: an `IEnumerator` method that waits with `yield return`. Start it with `StartCoroutine`. In simulated code it counts the match's time.

This gun reloads 0.3 seconds after it runs out of ammo:

```csharp
using System.Collections;

public class Gun : SimulatedIdentity
{
    public int ammo = 6, reloads;
    Coroutine reloading;

    [Command, WithOwnership]
    public void Fire()
    {
        if (ammo == 0 || reloading != null) return;
        ammo -= 1;
        if (ammo == 0) reloading = StartCoroutine(Reload(0.3f));
    }

    IEnumerator Reload(float seconds)
    {
        yield return new WaitForSeconds(seconds);
        ammo = 6;
        reloads += 1;
        reloading = null;
    }
}
```

### What you can yield

| You write | What it does |
|---|---|
| `yield return null`, `yield return new WaitForFixedUpdate()` | Waits one tick |
| `yield return new WaitForSeconds(seconds)` | Waits that many seconds of the match, and at least one tick |
| `yield return new WaitUntil(() => ready)`, `new WaitWhile(() => busy)` | Tests the condition once a tick |
| `yield return Other();` | Runs another coroutine inside this one and goes on when it ends |
| `yield return routine;` | Waits for a coroutine you started before (what `StartCoroutine` returned) |
| `yield break` | Ends the coroutine |

### Stop a coroutine

| What you write | What it stops |
|---|---|
| `StopCoroutine(routine)`, with what `StartCoroutine` returned | That one coroutine |
| `StopCoroutine(nameof(Flash))`, `StopCoroutine("Flash")` | Every `Flash` started by its name (`StartCoroutine(nameof(Flash))`), and no other |
| `StopAllCoroutines()` | Every coroutine of the object, however it was started, `IEnumerator Start()` included. None of another script's. |
| `other.StopCoroutine(...)`, `other.StopAllCoroutines()` | The same, on `other` |
| `CancelInvoke()`, `CancelInvoke(nameof(Ring))` | The later calls that `Invoke` and `InvokeRepeating` asked for, and no coroutine |

Three things to know, all the same as in Unity:

- If you stop a coroutine while it waits for one inside it (`yield return Inner();`), both end.
- If a coroutine started another with `StartCoroutine`, stopping the first doesn't stop the second.
- If a coroutine waits for one that gets stopped, it waits forever.

### Start a coroutine by its name

You can write `StartCoroutine(nameof(Flash))` or `StartCoroutine("Flash")`. To pass one value, write `StartCoroutine(nameof(Blink), 2f)`.

The value is converted to the type the coroutine takes, the way a C# cast does it. `2` or `2.0` becomes `2f` for a `float`. `2.7f` becomes `2` for an `int`, and `-2.7f` becomes `-2`.

### Use another object's coroutines

You can start and stop a coroutine on another object:

```csharp
using PurrNet;

public class Striker : SimulatedIdentity
{
    public Target target;
    Coroutine flashing;

    [Command]
    public void Strike([Sender] PlayerID sender = default)
    {
        if (target == null) return;
        target.TakeDamage(3);                                 // a method of Target's that starts a coroutine
        flashing = target.StartCoroutine(target.Flash());     // Target's own coroutine
        if (target.hp < 10) target.StopCoroutine(flashing);
    }
}
```

- The coroutine belongs to the other object. It uses that object's fields and ends when that object is destroyed.
- It keeps going if the object that started it is destroyed.
- The other object can be in a field, a local or a parameter. It can also come from a loop, such as `foreach (var found in FindAll<Target>())`.
- Write the start on its own line, or keep what it returns in a field.

### When a coroutine runs

- `StartCoroutine` runs the coroutine up to its first `yield` right away. The next line already sees what the coroutine did.
- The rest runs after the tick's `[Simulate]` methods, as Unity runs coroutines after its `Update`s.
- A coroutine ends with its object.
- An ordinary method can start one, and may return a value: `void Hurt() { hp -= 1; StartCoroutine(Flash()); }`.
{% endtab %}
{% endtabs %}

## Details

- **Rollback.** A wait is part of the match. When the match goes back and replays, the wait does too.
- **Whole ticks.** A wait in seconds lasts a whole number of ticks.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
- **Pause and slow motion.** Waits stop while the match is paused and take longer in slow motion. See [Pause, slow motion and the match clock](time-scale.md).
{% endtab %}

{% tab title="Unreal" %}
- **Shortest wait.** `Match::Wait` waits at least one tick, so `Match::Wait(0)` waits a tick too.
- **Owner of the task.** A task belongs to the Actor it was called on, whoever called it. It ends when that Actor is destroyed.
- **Parameters.** What you pass is copied and kept across the waits. A method that waits takes values, not `T&` references.
- **Other Actors.** An Actor the method holds may be gone after a wait. Test it before you use it.
- **Only the match runs it.** Don't call a method that waits from local code, which runs only on this machine. If you do, the Output Log says the method is for simulated code.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### Read other objects after a wait

After a wait, a `FindAll<T>()` loop in a helper still reads the stored values. If you changed your own count a moment ago, the loop can still see the old one. This is true even when you call the helper on another object.

To add up everyone's counts, add your own directly and skip your own object in the loop. Or do the sum on the next tick.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Coroutines in slow motion

If your game sets `Match.timeScale`, `WaitForSeconds` waits scaled time. `WaitForSecondsRealtime` then works too: it waits unscaled time, straight through a pause.

### What a start or a stop costs

Coroutines start in order, on one thread. That is fine when few objects start one in the same tick.

When many do, hint `PCS0915` shows you where. Send the object an event, and make the coroutine the `[On<T>]` method that hears it: `[On<FlashAsked>] IEnumerator Flash(FlashAsked asked)`.

A coroutine's first step runs inside `StartCoroutine`. If that step searches (`FindObjectsOfType<Enemy>()`, `GameObject.FindGameObjectsWithTag("Enemy")`), the method that starts it has to wait for every method that changes those objects. To avoid that, make the coroutine's first line a wait. It can be `yield return null;`, `yield return new WaitForFixedUpdate();`, or `yield return new WaitForSeconds(0.5f);` with the number written there.

These stops cost nothing, and the method can still run on every thread:

- Your own `StopAllCoroutines()`.
- Your own stop by name, of a coroutine you only start by name.
- `CancelInvoke`.

These stops keep the method on one thread, as starts do:

- Another object's `StopCoroutine` and `StopAllCoroutines`.
- Your own stop by name, of a coroutine that you also start by its call, that waits for another, or that another waits for.

Hint `PCS0915` points these out too. Where many objects stop one in a tick, it gives you a count to keep in the class instead. In a sharded game these stops give an error, because one shard can't end another shard's tasks yet. The error shows the count to write.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## If you get an error

Each error names what to write instead.

**What you wait for**

| You write | Why | Write instead |
|---|---|---|
| `WaitForSecondsRealtime`, in a game that never sets `Match.timeScale` | It uses the machine's own clock, which differs between machines | `WaitForSeconds` |
| `WaitForEndOfFrame` | The match draws nothing, so it has no end of frame | Another wait from the table above |

**Starting by name**

| You write | Why | Write instead |
|---|---|---|
| A value for a coroutine that takes none | Unity would ignore the value | Start it by its name alone, or give the coroutine a parameter |
| `StartCoroutine(hurt ? "Flash" : "Blink")` | The name must be written in the code | One start for each name |
| A name that isn't a coroutine of the class, or no value for a coroutine that takes one | Unity would fail while the game runs | The right name, with its value |
| A `long` for an `int`, or text for a number | The type doesn't match | The value you mean, in the right type |
| `other.StartCoroutine(nameof(Flash))` | You can't start by name on another object | Keep what `other.StartCoroutine(other.Flash())` returns, or start it in a method of the other class |
| A start or stop by name of a coroutine from your base class | It must be done where the coroutine is declared | A method of the base class that starts or stops it. Call that method |

**Stopping**

| You write | Why | Write instead |
|---|---|---|
| `StopCoroutine(nameof(Flash))`, when your class only starts it with `StartCoroutine(Flash())` | A stop by name only finds coroutines started by name. In Unity it silently does nothing | Stop what `StartCoroutine` returned, or start it by its name |
| `void Halt() => StopCoroutine(nameof(Flash));`, when `Flash` is only started by its call | The stop isn't a statement of its own, and it stops nothing | The same fix |
| `StopAllCoroutines()`, when a base class or a class under yours has coroutines of its own | The stop doesn't cover both classes | What the error says |

A stop by name also doesn't find a `Flash` that runs inside another coroutine (`yield return Flash();`). Unity starts `IEnumerator Start()` by its name, so `StopCoroutine("Start")` ends it.

**Another object's coroutines**

| You write | Why | Write instead |
|---|---|---|
| `StartCoroutine(other.Flash())` or `other.StartCoroutine(Flash())` | One object's coroutine would run another object's code | `other.StartCoroutine(other.Flash())`, or a coroutine of yours that takes the object: `IEnumerator FlashOf(Target other) { ... other.hp ... }` with `StartCoroutine(FlashOf(other))` |
| `yield return other.Flash();` | It would run the other object's coroutine inside yours | `flashing = other.StartCoroutine(other.Flash()); yield return flashing;` |
| `Coroutine kept = other.StartCoroutine(...)` in a local | Starting it changes the other object, so it needs a line of its own | Keep it in a field |
| `hp += other.Bleed();`, when `Bleed` starts a coroutine | The same reason | Call the method on its own line |
{% endtab %}

{% tab title="Godot" %}
## If you get an error

Simulated code can only use the waits in the table above. Any other `await` gives an error (`PGD0062`).
{% endtab %}

{% tab title="Three.js" %}
## If you get an error

These give an error:

- **An `async` method marked `@simulate` or `@command`.** Have it call another method that is `async`.
- **A generator method** (`*method()`). Use an `async` method.
- **An `async` method called on another entity.** Send that entity an [event](events.md), and wait in its `async @on(...)` method.
{% endtab %}

{% tab title="Unreal" %}
## If you get an error

Each error names what to write instead.

| You write | Write instead |
|---|---|
| A `SIMULATE` or `COMMAND` method that waits | Make it `void`, and have it start a method that waits |
| `Match::Wait(1);` without `co_await` | `co_await Match::Wait(1);` |
| An `FMatchTask` method that never waits | An ordinary method |
| `co_await Other->Fine();`, or keeping another Actor's task | `Other->Fine();` on a line of its own. The task belongs to that Actor |
| A value taken from `co_await` | Put the result in a `UPROPERTY`, and read it once the task is done |
{% endtab %}
{% endtabs %}

## Next

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
- [Pause, slow motion and the match clock](time-scale.md): how a pause affects your waits.
{% endtab %}

{% tab title="Unreal" %}
- [Pause, slow motion and the match clock](time-scale.md): read the match's time.
{% endtab %}
{% endtabs %}

- [Events](events.md): start a wait when something happens.
- [Long work on another thread](workers.md): wait for heavy work outside the match.
