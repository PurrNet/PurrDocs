---
description: Make simulated code wait seconds or ticks in the match's own time, the same on every machine.
---

# Waiting in the match's time

Plenty of game logic needs to wait: a mine that arms itself after a moment, a reload, a door that closes three seconds after it opened. Simulated code can wait too, and the wait runs in the match's time, not this machine's. Every machine wakes up on the same tick.

A wait is part of the match like everything else. It is rolled back and replayed with the match, and whatever your code changes after it is checked every tick like the rest of the state. A wait in seconds counts whole ticks. It holds while the match is paused and stretches with slow motion (see [The match clock, pausing and slow motion](time-scale.md)).

## A mine that arms, then goes off

When this mine spawns, it waits 0.4 seconds, arms itself, waits another 0.4 seconds, and destroys itself:

{% tabs %}
{% tab title="Unity" %}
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
{% endtab %}

{% tab title="Godot" %}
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
{% endtab %}

{% tab title="Godot C#" %}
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
{% endtab %}

{% tab title="Three.js" %}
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
{% endtab %}

{% tab title="Unreal" %}
The Arena sample's target shows a wait: three hits bring it down, and it comes back three seconds later. `RiseLater` waits, and the target keeps its task in a `UPROPERTY` so it can stop it.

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
{% endtab %}
{% endtabs %}

## How to wait

{% tabs %}
{% tab title="Unity" %}
A method that waits is an `async PurrTask` method and waits with `await`. It can be an `[On<T>]` handler, as above, or a helper your simulated code calls.

- `await Wait.Seconds(seconds)` waits in the match's time.
- `await Wait.Ticks(ticks)` waits a number of ticks.

Unity coroutines work as well, see [Coroutines](#coroutines) below.
{% endtab %}

{% tab title="Godot" %}
A simulated function waits with Godot's own `await`:

- `await get_tree().create_timer(seconds).timeout` waits in the match's time.
- `await get_tree().physics_frame` waits one tick.
- `await` on a function of this script that waits runs that function and goes on when it ends.

A function that waits, called without `await`, runs on by itself while the caller carries on. That is what `arm_and_detonate()` does above. Any other `await` is refused (`PGD0062`).
{% endtab %}

{% tab title="Godot C#" %}
A method that waits is an `async PurrTask` method and waits with `await`. It can be an `[On<T>]` handler, as above, or a helper your simulated code calls.

- `await Wait.Seconds(seconds)` waits in the match's time.
- `await Wait.Ticks(ticks)` waits a number of ticks.
- `await Wait.NextTick()` waits one tick.

Godot's own waits also run in the match's time when you use them in simulated code:

- `await ToSignal(GetTree().CreateTimer(seconds), SceneTreeTimer.SignalName.Timeout)` waits in the match's time.
- `await ToSignal(GetTree(), SceneTree.SignalName.PhysicsFrame)` waits a tick.
{% endtab %}

{% tab title="Three.js" %}
A method that waits is an `async` method and waits with `await`. It can be an `@on(...)` handler, as above, or a method your simulated code calls.

- `await Match.wait(seconds)` waits in the match's time.
- `await Match.nextTick()` waits one tick.
- `await this.method()` runs an `async` method of the class and goes on when it ends, with whatever it returns.

An `async` method called without `await` runs on by itself while the caller carries on.

A few things are refused:

- A `@simulate` or `@command` method can't be `async`. Have it call one that is.
- A generator method (`*method()`).
- An `async` method called on another entity. Send that entity an event instead, and wait in its `async @on(...)` method.
{% endtab %}

{% tab title="Unreal" %}
A method that waits returns an `FMatchTask` and waits with C++20's `co_await`. It can be an `ON` method, such as `ON(Lit) FMatchTask Burn(const FLit& Lit);`, or a helper your simulated code calls.

- `co_await Match::Wait(Seconds);` goes on that many seconds of the match later: whole ticks, and one tick at the soonest, so `Match::Wait(0)` waits a tick too.
- `co_await Match::NextTick();` goes on in the next tick.
- `co_await Reload(4);` runs another method of the class that waits, and goes on when it ends. So does `co_await Again;` for a task you kept.
- `co_return;` ends it early. A plain `return` is refused.

Calling a method that waits starts it. It runs until its first wait inside the call, and then goes on by itself. Keep what it returns in a `UPROPERTY() FMatchTask` to stop it or wait for it:

- `Rising.IsRunning()` says whether it has started and has more to do.
- `Rising.Cancel()` ends it where it waits. One that is done is left as it is.

A task is the match's state, rolled back and checked like the rest. It belongs to the Actor it was called on, whoever called it, and ends when that Actor is destroyed. What it was called with is copied and kept across its waits, so a method that waits takes values, not `T&` references. An Actor it holds may be gone after a wait: test it before you use it.

The build refuses these, each with what to write instead:

- A `SIMULATE` or `COMMAND` method that waits. Make it `void`, and have it start one that does.
- `Match::Wait(1);` without `co_await`.
- An `FMatchTask` method that never waits.
- Keeping or waiting for another Actor's task, as in `co_await Other->Fine();`. Start it on a line of its own, `Other->Fine();`: the task is that Actor's.
- A value taken from `co_await`. Put what the method has to say in a `UPROPERTY`, and read it once it's done.
- `Match::WaitUntil`, which doesn't exist. Write the loop: `while (!bReady) co_await Match::NextTick();`.

Unreal compiles a method that waits, but only the match runs it. Called from this machine's own code, it says in the Output Log that it is for simulated code.

In a Blueprint, **Delay**, **Delay Until Next Tick** and **Retriggerable Delay** wait in the match's time in any simulated graph ([Blueprints](../unreal/blueprints.md)).

{% hint style="info" %}
Not available in Unreal yet: timers and Timelines, in C++ and in Blueprints. Use a method that waits, or a Delay node, instead.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
## Cancelling a wait

A wait can't be taken back once it started, but you can make sure it does nothing when it wakes up. Keep an integer `job` on the object, and increment it every time you start or cancel the job. Pass the current number to the async helper as a parameter, say `int mine`. After each wait, check `if (job != mine) return;` before applying the result.

The old wait still wakes up, but it can no longer finish a job that replaced it. If the job had reserved items, return them when you cancel, so another player can use them right away.

## Reading other objects after a wait

After a wait, a `FindAll<T>()` loop in a helper still reads the stored rows. If you just increased your own count, the loop can still see its previous value, even when you call the helper on another object. To total everyone's counts, add your own directly and skip your row in the loop, or do the sum on the next tick.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Coroutines

A coroutine in your simulated code is written as in any Unity script: an `IEnumerator` method, started with `StartCoroutine`, that waits with `yield return`. It runs in the match's time too. A tick is one step of the match (`tickRate` in your game's settings, or Unity's Fixed Timestep).

This gun reloads itself 0.3 seconds after it runs out of ammo:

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

Coroutines run when Unity would run them:

- `StartCoroutine` runs the coroutine up to its first `yield` inside the call, so the line after it already sees what the coroutine did.
- The rest runs after the tick's `[Simulate]` methods, the way Unity runs coroutines after its `Update`s.
- A coroutine ends with its object.

A method that starts a coroutine is an ordinary method, and may return a value: `void Hurt() { hp -= 1; StartCoroutine(Flash()); }`.

### What you can yield

| You write | What it does |
|---|---|
| `yield return null`, `yield return new WaitForFixedUpdate()` | Waits one tick |
| `yield return new WaitForSeconds(seconds)` | Waits in the match's time: whole ticks, and at least one, as Unity waits at least a frame |
| `yield return new WaitUntil(() => ready)`, `new WaitWhile(() => busy)` | Tests the condition once a tick |
| `yield return Other();` | Runs another coroutine inside this one and goes on when it ends |
| `yield return routine;` | Waits for a coroutine started before (what `StartCoroutine` returned) |
| `yield break` | Ends the coroutine |

Two waits are refused, each with what to write instead:

- `WaitForSecondsRealtime` waits on this machine's clock, which no two machines agree on.
- `WaitForEndOfFrame` has no meaning here, because the simulation draws nothing.

In a game whose code sets `Match.timeScale` ([The match clock](time-scale.md)), `WaitForSeconds` waits the match's scaled time, and `WaitForSecondsRealtime` is accepted: it waits the ticks' own time, straight through a pause.

### Starting one by its name

As in Unity, you can start a coroutine by its name: `StartCoroutine(nameof(Flash))`, `StartCoroutine("Flash")`, and `StartCoroutine(nameof(Blink), 2f)` with one value.

The value is handed over the way Unity hands it, converted to the type the coroutine takes the way a C# cast converts it. `2` or `2.0` where it takes a `float` becomes `2f`, and `2.7f` where it takes an `int` becomes `2` (toward zero, so `-2.7f` becomes `-2`).

The build refuses these, with the call to write instead:

- A value for a coroutine that takes none, which Unity would leave out. Start it by its name alone, or give the coroutine a parameter for the value.
- A name worked out while the game runs, such as `StartCoroutine(hurt ? "Flash" : "Blink")`. The name has to be written in the code.
- A name that isn't a coroutine of the class, and no value for a coroutine that takes one. Unity would fail these while the game runs. Here you find out when the game is built.
- A value of another type, such as a `long` where it takes an `int`, or text where it takes a number. Hand it the value you mean.

### Stopping one

Stopping works as in Unity:

| What you write | What it stops |
|---|---|
| `StopCoroutine(routine)`, with what `StartCoroutine` returned | That one coroutine |
| `StopCoroutine(nameof(Flash))`, `StopCoroutine("Flash")` | Every `Flash` started by its name (`StartCoroutine(nameof(Flash))`), and no other |
| `StopAllCoroutines()` | Every coroutine of the object, however it was started, `IEnumerator Start()` included. None of another script's. |
| `other.StopCoroutine(...)`, `other.StopAllCoroutines()` | The same, on `other` |
| `CancelInvoke()`, `CancelInvoke(nameof(Ring))` | The later calls that `Invoke` and `InvokeRepeating` asked for, and no coroutine |

A stop by name doesn't find a `Flash` that was started by its call (`StartCoroutine(Flash())`), nor one running inside another coroutine (`yield return Flash();`). In Unity, that stop silently does nothing. Here, where your class only ever starts `Flash` by its call, the build refuses the stop and tells you what to write: keep what `StartCoroutine` returned and stop that, or start it by its name. Unity starts `IEnumerator Start()` by its name, so `StopCoroutine("Start")` ends it, here too.

These three behave as they do in Unity:

- A coroutine stopped while it waits for another inside it (`yield return Inner();`) ends together with that one.
- A coroutine started with its own `StartCoroutine` keeps going when the coroutine that started it is stopped.
- A coroutine that waits for one that gets stopped waits forever.

The build also refuses these, each with what to write:

- A start by name on another object, `other.StartCoroutine(nameof(Flash))`. Keep what `other.StartCoroutine(other.Flash())` returns, or have the other class start it in a method of its own.
- A start or stop by name of a coroutine declared by the class above yours. Start and stop it in a method of that class, and call that method.
- `StopAllCoroutines()` where a class above yours or below it has coroutines of its own.
- A stop by name that isn't a statement of its own and stops nothing, such as `void Halt() => StopCoroutine(nameof(Flash));` for a `Flash` started only by its call.

### On another object

You can start and stop another object's coroutines:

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

As in Unity, the coroutine belongs to the other object. It runs on that object's fields, keeps going when the object that started it is destroyed, and ends with the object it runs on. This works the same whether the other object is in a field, a local, a parameter, or each object `foreach (var found in FindAll<Target>())` finds.

Write the start on its own line, or keep what it returns in a field. Starting it changes the other object, and a change to another object has to be a statement of its own.

Refused, each with what to write instead:

- `StartCoroutine(other.Flash())`, your object's coroutine running another object's code, and `other.StartCoroutine(Flash())`, the other way round. Start it on the object whose code it is, `other.StartCoroutine(other.Flash())`. Or give your class a coroutine that takes the other object, `IEnumerator FlashOf(Target other) { ... other.hp ... }`, started with `StartCoroutine(FlashOf(other))`.
- `yield return other.Flash();` in your coroutine, which would run the other object's coroutine inside yours. Keep it in a field and wait for that: `flashing = other.StartCoroutine(other.Flash()); yield return flashing;`.
- `Coroutine kept = other.StartCoroutine(...)` in a local, and `hp += other.Bleed();` where `Bleed` starts a coroutine. Keep the coroutine in a field, and call the method on its own line.

### What a start or a stop costs

Coroutines start in order, so a `[Simulate]` method that starts one runs for one object after another, on one thread. That is fine when few objects start one in a tick. When many do, send the object an event and make the coroutine the `[On<T>]` method that hears it (`[On<FlashAsked>] IEnumerator Flash(FlashAsked asked)`). The build's hint `PCS0915` tells you where.

A coroutine's first step runs inside `StartCoroutine`. So if the coroutine searches (`FindObjectsOfType<Enemy>()`, `GameObject.FindGameObjectsWithTag("Enemy")`), the method that starts it counts as reading what it searches, and has to wait for every method that changes those objects. If the coroutine's first line is a wait (`yield return null;`, `yield return new WaitForFixedUpdate();`, or `yield return new WaitForSeconds(0.5f);` with the number written there), it only searches after the wait, and the method that starts it reads nothing for it.

Most stops cost nothing. Your own `StopAllCoroutines()`, your own stop by name of a coroutine you only start by name, and `CancelInvoke` are just a number the class keeps, and the method stays free to run on every thread.

These stops end the coroutines' tasks and keep the method on one thread, as starts do:

- Another object's `StopCoroutine` and `StopAllCoroutines`.
- Your own stop by name of a coroutine that you also start by its call, that waits for another, or that another waits for.

Hint `PCS0915` points them out, along with the count to keep in the class instead where many objects stop one in a tick. A sharded game can't end another shard's tasks yet, so there those stops are refused, with that count to write.
{% endtab %}

{% endtabs %}

## Next

- [The match clock, pausing and slow motion](time-scale.md): how pausing and slow motion affect waits.
- [Events](events.md): starting a wait when something happens.
- [Long work on another thread](workers.md): waiting for heavy work in this machine's code.
