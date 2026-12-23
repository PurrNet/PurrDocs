---
description: C# events, UnityEvents, Inspector listeners, lambdas and Action or Func fields between simulated scripts.
---

# C# events, UnityEvents and delegates

This page is about the C# events and delegates Unity projects use to connect scripts. Every engine can use the
match's own [events](../events.md) for that.

{% tabs %}
{% tab title="Godot" %}
{% hint style="info" %}
This page is for Unity. In Godot, scripts talk through signals, which are the match's [events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Godot C#" %}
{% hint style="info" %}
This page is for Unity. In Godot C#, scripts talk through the match's [events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Three.js" %}
{% hint style="info" %}
This page is for Unity. In Three.js, scripts talk through the match's [events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
This page is for Unity. In Unreal, simulated Actors talk through the match's [events](../events.md) (`ON`,
`Send`, `Match::Send`) and by calling each other's methods through a pointer. Simulated C++ holds no lambda yet: make
it a method.
{% endhint %}
{% endtab %}

{% tab title="Unity" %}
A C# event or a `UnityEvent` that one simulated script raises and another subscribes to works the way you would write
it in any Unity project. Subscribe a method or a lambda with `+=` or `AddListener`, take it off with `-=` or
`RemoveListener`, and raise the event with `?.Invoke(...)`.

The difference is where it lives. When your simulated code subscribes, the subscription is part of the match: it is the
same on every machine, rolled back and replayed with the match, kept in a snapshot and checked every tick, like any
field. A raise calls the subscribed methods right there, inside the match, in the order they were subscribed. (A tick
is one step of the match, at [its tick rate](../../multiplayer/settings.md).)

Plain C# scripts, such as a HUD or a sound player, can subscribe to the same event. They hear each raise as before, on
each machine, once the tick has run there, the way a View runs (see [What only this machine shows](../views.md)).

Listeners you set in the Inspector are called in the match too (see [Listeners set in the
Inspector](#listeners-set-in-the-inspector)).

## Subscribing and raising

An enemy raises `Died` when its health runs out:

{% code title="Enemy.cs" %}
```csharp
using System;

public partial class Enemy : SimulatedIdentity
{
    public int hp = 10;
    public event Action<Enemy> Died;

    public void TakeDamage(int amount)
    {
        hp -= amount;
        if (hp <= 0) Died?.Invoke(this);   // calls Tally, then the Spawner's Respawn, inside the match
    }
}
```
{% endcode %}

A manager subscribes to it:

{% code title="TurnManager.cs" %}
```csharp
public class TurnManager : SimulatedIdentity
{
    public Enemy enemy;
    public Spawner spawner;
    public int kills;

    [On<Events.Spawned>]
    void OnSpawned()
    {
        if (enemy == null) return;
        enemy.Died += Tally;               // this object's method
        enemy.Died += spawner.Respawn;     // another simulated object's method
    }

    [Simulate]
    void Strike()
    {
        if (enemy != null) enemy.TakeDamage(1);   // a hit a tick, as a sword would
    }

    void Tally(Enemy dead) => kills++;
}
```
{% endcode %}

And here is the spawner whose method it subscribes:

{% code title="Spawner.cs" %}
```csharp
public class Spawner : SimulatedIdentity
{
    public int respawns;

    public void Respawn(Enemy dead) => respawns++;
}
```
{% endcode %}

What you can subscribe:

- a method of a simulated script, either the script's own (`Tally`) or another's through a reference
  (`spawner.Respawn`);
- a static method of a simulated script (`Enemy.AnyDied += Record;`);
- a lambda written right there (`enemy.Died += e => kills++;`), see [Lambdas](#lambdas) below.

Where you can subscribe: in a `[Simulate]` method, an `[On<T>]` method (`OnSpawned`, ...) or a `[Command]`, and in
whatever they call. You can subscribe to the script's own event (`Died += OnDied;`), to another object's event through
a field that references it (`enemy.Died += Tally;`), and to a `static event`.

A raise is written `Died?.Invoke(x)`, `Died.Invoke(x)` or `Died(x)`. `Died != null` and `Died == null` ask whether
anything is subscribed, and `Died = null;` (in the event's own script) takes every subscription off.

## UnityEvents

A `UnityEvent` or `UnityEvent<T>` field of a simulated script works the same way, with Unity's method names:

{% code title="Health.cs" %}
```csharp
using UnityEngine.Events;

public partial class Health : SimulatedIdentity
{
    public int hp = 3;
    public UnityEvent onDeath;
    public UnityEvent<int> onHit;

    [Simulate]
    void OnTick()
    {
        hp -= 1;
        onHit?.Invoke(hp);
        if (hp == 0) onDeath.Invoke();      // calls OnDied and GameOver, inside the match
    }
}
```
{% endcode %}

An enemy adds a listener to its own `Health`:

{% code title="EnemyChaser.cs" %}
```csharp
public class EnemyChaser : SimulatedIdentity
{
    [On<Events.Spawned>] void OnSpawned() { GetComponent<Health>().onDeath.AddListener(OnDied); }
    void OnDied() { transform.localPosition += Vector3.up; }
}
```
{% endcode %}

And a manager adds one to the player's, then takes `onDeath`'s listeners off when the game is over:

{% code title="GameManager.cs" %}
```csharp
public class GameManager : SimulatedIdentity
{
    public Health playerHealth;

    [On<Events.Spawned>]
    void OnSpawned()
    {
        if (playerHealth == null) return;
        playerHealth.onDeath.AddListener(GameOver);
    }

    void GameOver() { playerHealth.onDeath.RemoveAllListeners(); }
}
```
{% endcode %}

How the methods behave:

- `AddListener` is the same as `+=`: it adds at the end, and adding twice means being called twice.
- `RemoveListener` takes off **every** place the method has for that object, as Unity's does. (C#'s `-=` takes off only
  the last one.)
- `RemoveAllListeners()` takes off what your simulated code added. It leaves the listeners set in the Inspector, as
  Unity's does, and those that plain scripts added. `onDeath = new UnityEvent();` drops the Inspector's listeners too.
- A line that would take nothing off is an error that tells you where to take listeners off instead. That covers
  `RemoveAllListeners()` or `RemoveListener(M)` on an event your simulated code adds no listener to (or never adds `M`
  to), and `-=` or `RemoveListener` of a lambda (a lambda is a delegate of its own, so in plain C# it takes nothing off
  either). Take plain scripts' listeners off where they were added, such as in an unmarked `void OnDisable()`.
- `onDeath != null` is always true: Unity makes a `UnityEvent` for each field it saves.
- Plain scripts that add listeners (a health bar, say) hear each `Invoke` as before, once the tick has run, the way a
  View runs.

A `UnityEvent` that belongs to one of Unity's own objects, such as a Button's `onClick`, stays Unity's: a click happens
on one machine. Add its listeners in plain C# (a message with no `[On<T>]`, such as `void OnEnable()`, or a script that
isn't simulated). A `[Command]` that the listener calls is sent to the match from there (PCS0108).

## Listeners set in the Inspector

Wire `Health.onDeath` to `GameManager.GameOver` in the Inspector, as you would in any Unity project, and save the scene
or the prefab. That's all. The match calls `GameOver` when the simulation raises `onDeath`, once, on every machine
alike, in Unity's order (the Inspector's listeners first, then what code added).

### What happens behind it

The build reads the listeners of your simulated scripts' UnityEvents from the scenes and the prefabs, and lists each
pair (`Health.onDeath -> GameManager.GameOver void`) in a file beside the publisher's script, `PurrListeners.g.cs`. The
file holds only comments. Unity compiles it into that script's assembly and no other, and that compile is what makes
the call part of the simulation.

{% hint style="warning" %}
**Commit `PurrListeners.g.cs` with your scenes.** A build server's batch build, or a fresh clone, builds correctly in
one go from it. A batch build stops with an error (naming the pair) where the file doesn't match the scenes and the
prefabs. Opening the project in the editor writes the file again.
{% endhint %}

### What the match can call

A method of a simulated script in the same assembly, on an object that is in the match, that returns nothing and takes
what the Inspector hands it:

- nothing;
- the event's values (Unity's "Dynamic" list);
- an `int`, `float`, `string` or `bool` you typed in the Inspector, kept per object;
- an object you set in the Inspector (a simulated object is handed as itself, as any reference is).

Each object keeps its own listeners: two instances of a prefab, or one whose instance changes the listener, each call
their own. The **Off** / **Editor and Runtime** / **Runtime Only** switch is Unity's: **Off** is not called, the other
two are.

A method you write for wiring (`public void Score(int points) { score += points; }`) compiles before you wire it, so
the Inspector can list it. Until you wire it, a hint (PCS0937) says nothing calls it yet. If it were called some other
way, from a Button's OnClick or from plain C#, it would run as plain C#, whose changes stay on that machine alone. Make
such a method a `[Command]` instead.

### What stays Unity's

A listener on one of Unity's own objects (a GameObject's `SetActive`, an AudioSource's `Play`), or on a plain script's
method, is called by Unity on each machine once the tick has run, as before. For a listener the match calls, the
runner switches off Unity's own call, so it never runs twice.

### What the build warns about and doesn't compile

Each of these is a warning at the object, and the game still builds:

- **A `[Command]` method**: every machine would send it as the raise plays, and the match would run it once for each.
  Take `[Command]` off: the match then calls it once, as the event is raised.
- **A `[Simulate]`, `[On<T>]` or `[View]` method**: the simulation runs those itself. Wire a plain method of the
  script's, and call it from there.
- **A missing object or method** (the Inspector shows it as missing): Unity calls nothing, and neither does the match.
- **An object that isn't in the match** (it's inactive): make it active, or take the listener off.
- **A method of a simulated script in another assembly**: the simulation code of one assembly can't call another's.
  Move the script into the publisher's assembly, or raise an event of the other assembly's own and listen there.
- **A UnityEvent the simulation never raises** (only plain C# does): its listeners stay Unity's.

The script whose UnityEvent the Inspector wires needs to be `partial` when it has no View of its own (PCS0540): the
part generated for you is what switches Unity's own call off.

{% hint style="info" %}
Not supported yet: an Inspector listener on a method of the script's base class, which the Inspector may name by that
base class; and a `static` `UnityEvent` field.
{% endhint %}

## Lambdas

```csharp
[On<Events.Spawned>]
void OnSpawned()
{
    player.Died += c => SetPhase(Phase.Defeat);    // reaches its script's members: fine
    int reward = 5 + bonus;
    player.Died += _ => bonus += reward;           // takes a local that nothing changes later: fine
}
```

A lambda can use its script's fields and methods, its own parameters, and the locals and parameters of the method it is
written in. Those locals are kept **as they are when the lambda is subscribed**, which is also what C# does as long as
nothing changes them later. So a lambda is refused (PCS0580) when it takes a local that is changed after it, in a loop
around it (a `for` loop's counter), or by another lambda or a local function. Write one of these instead:

```csharp
var levelNow = level;                  // the value it has now
player.Died += _ => Reward(levelNow);

player.Died += _ => Reward(level);     // ...or keep `level` in a field, read when the lambda runs
```

A local the lambda keeps must be something a script's field can hold: a number, a bool, an enum, a vector or other
struct, a string, or a simulated object (PCS0580 otherwise). A `foreach` loop's variable is a new one each time round,
so a lambda can take it.

`-=` of a lambda takes nothing off, as in C#: each lambda you write is a delegate of its own. To take one off later,
subscribe a method instead.

## Code kept in a field: `Action`, `Func`

```csharp
using System;

public partial class Door : SimulatedIdentity
{
    public Action onDone;
    public Func<int, int> scale;
    public Func<int> Bonus { get; set; }
    public int ticks, done;

    [On<Events.Spawned>]
    void OnSpawned()
    {
        onDone = Finish;                  // a method of this script
        int factor = 3;
        scale = x => x * factor;          // a lambda, with the local it takes
        Bonus = () => ticks;
    }

    [Simulate]
    void OnTick()
    {
        if (onDone != null) { onDone(); onDone = null; }
        done += scale(1) + Bonus();
        Later(Count);                     // a parameter
        Action step = Pick();             // a local, from a method's result
        step();
    }

    void Later(Action then) { then(); }
    Action Pick() => ticks % 2 == 0 ? (Action)Finish : Count;
    void Finish() { done += 10; }
    void Count() { ticks++; }
}
```

An `Action` or a `Func` that your simulated code keeps works as you write it. That includes a field, an auto-property,
a parameter, a local, what a method returns, and a field of a class of your game's data (such as an upgrade's
`Action<Hero> apply`). The match keeps *which* method or lambda it holds and the object it was set for, so it is the
same on every machine, rolled back and replayed, and kept in a snapshot.

Calling it calls that method for that object, right there. Calling it while it holds nothing does nothing (a `Func`
gives `0`, `false` or the type's default), where C# would throw. A method of another simulated object
(`wave = helper.Wave;`) is called for that object, and is **not called once that object is destroyed**. A lambda keeps
the locals it takes, just like a subscribed lambda does (see [Lambdas](#lambdas)).

A field or an auto-property that you add to with `+=` is a list, like an event: `+=`, `-=`, a raise with
`?.Invoke(...)`. `onRing = Count;` makes the list hold `Count` alone, and `= null` empties it.

It can hold a method of a simulated script (called for its object), a lambda written in one, or a static method of
your game. These are refused, each with what to write instead (PCS0583):

- **Code from somewhere the game can't see when it is built**:
  - a static field that holds code: keep it in a field of a simulated script;
  - a method of .NET's or Unity's (`scale = Math.Abs;`): keep a lambda that calls it, `value => Math.Abs(value)`;
  - a method of a plain class's object: keep a method of a simulated script that changes it;
  - code kept in a list or an array: keep which one (an enum or a number), and pick the method with a `switch`;
  - a local function.
- **Two delegates compared** (`onDone == other`): compare what they are for, or test each against `null`.
- **A `Func`'s result where it may be null** (`scale?.Invoke(2) ?? 0`): test it first, `scale != null ? scale(2) : 0`.
- **A list you `+=` to, handed on as one value** (`Later(onRing)`): hand on a lambda that raises it,
  `() => onRing?.Invoke()`.
- **A call that can't end** (a method that calls the field that holds it again on every path, PCS0582), **a method that
  starts a coroutine** (PCS0581), and **a call in a `[View]` method** (PCS0581), the same as for events.

Unity doesn't save delegates, so these fields are never set in the Inspector: every object starts with them empty.

## Order, twice, and taking off

These work as in C#:

- the methods are called in the order they were subscribed;
- a method subscribed twice is called twice; `-=` takes off its last subscription for that object, and does nothing
  where it has none;
- a raise calls the methods that were subscribed when it began: a method taken off by one the raise called is still
  called in that raise, and one put on is called from the next raise;
- the lines after the raise see what the called methods changed.

## Objects that are destroyed, off or disabled

- **A destroyed subscriber is not called, and its subscription goes.** This differs from C#, where a destroyed
  object's method would still be called (Unity's object is gone, the C# object isn't). The subscription is taken off at
  the next `+=` to that event, so the list doesn't keep growing with objects that are gone.
- **A destroyed publisher's subscriptions go with it.**
- **An object that is off, and a script whose `enabled` is false, still hear their events**, as in C#: being off stops
  Unity's messages and `[Simulate]` methods, not a delegate. To stop hearing while off, do what you would in Unity's
  `OnEnable` and `OnDisable`: subscribe when the object hears `Enabled` and take it off at `Disabled`. Both come as the
  object is turned on and off (see [Turning objects off](../../unity/turning-objects-off.md)).

```csharp
[On<Events.Enabled>] void OnEnabled()   { bell.Rang += Count; }
[On<Events.Disabled>] void OnDisabled() { bell.Rang -= Count; }
```

## What a subscribed method can do

A raise calls the method from the code that raises it, for the object it was subscribed for. The method can change its
own script's fields, move its own `transform`, use its object's other components (`GetComponent<...>()`) and its own
`PurrRigidbody` or `PurrRigidbody2D`, read what it is handed, use statics, call other methods and raise other events.

These are refused, each with what to write instead (PCS0581, reported at the `+=`):

- **A coroutine, or a method that starts one.** Have the method send its object an event (`Send(new DiedHeard())`)
  and start the coroutine in that object's `[On<DiedHeard>]` method.
- **A method that loops over `FindAll`/`FindObjectsOfType`, reads a player's devices or the screen, or asks the
  physics.** Do that in a `[Simulate]` method and keep what you need in a field.
- **A method that changes the object it is handed** (`dead.hp = 0;`): call a method of that object instead
  (`dead.Hit(...)`), which changes the object itself.
- **A method that takes a different number of values than the event hands.**

## Raises that can't end

A method that raises the event it was subscribed to again works as in C#, as long as something ends it (a test, or a
raise of another object's). One that can't end is refused (PCS0582): a method of the publisher's own script that only
the publisher subscribes, or a method subscribed to a `static event`, that raises the same event again on every path.
Raise it again only under a test that ends (`if (chain < 3)`), or send an event that the script's `[On<T>]` method
hears once the raise is done.

## What it costs

A raise is a call of each subscribed method, made right there. A subscribed method that changes its object's fields
changes another object in the middle of the raiser's code, so the method that raises the event runs on one thread:
each raise has to see what the one before it changed. The Schedule window and a hint (PCS0936) tell you so, naming the
event and the methods.

That's fine where few objects raise the event in a tick. Where many do, have the subscribed method send its object an
event, and change the fields in that object's `[On<T>]` method. That runs at the end of the tick and keeps the work
spread over threads.

## Also refused

- **A `+=` that hands no method or lambda** (a local that holds an `Action`): subscribe a method or write the lambda
  there (PCS0580).
- **An event set to a delegate** (`Died = OnDied;`): subscribe with `+=`, or clear with `= null` (PCS0580).
- **A subscription through a loop's row**, or through `Previous()`: subscribe through a field that references the
  object (PCS0580).
- **An event whose methods return a value** (`event Func<int>`): have the methods set what they give where the raiser
  reads it, or make it a method the publisher calls (PCS0581).
- **A `+=` or a raise in a `[View]` method or an `[On<T>, Local]` handler**: a view shows the match and changes nothing
  in it. Subscribe and raise in a `[Simulate]` method, an `[On<T>]` method or a `[Command]` (PCS0580, PCS0581).
- **A raise in plain C#** (a method nothing in the match calls, or one of Unity's messages such as `OnMouseDown`): it
  calls only plain C#'s listeners, on this machine, and none of the methods your simulated code subscribed. Make the
  method that raises it a `[Command]` (your IDE offers to), or call it from a `[Simulate]` or `[On<T>]` method
  (PCS0506). **Make Simulated** does this for you: it makes the method that raises the event the command, and leaves
  the subscribed methods as you wrote them.
- **A script that raises an event and isn't `partial`**: plain C# may listen, so the raise also runs for it on each
  machine, from a part of the class generated for you, which needs `partial` (PCS0540).

## What to read next

- [Messages by name](send-message.md): `SendMessage`, `BroadcastMessage` and `SendMessageUpwards` in simulated code.
- [Events](../events.md): the match's own events, and hearing them on this machine.
{% endtab %}
{% endtabs %}
