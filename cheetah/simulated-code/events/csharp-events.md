---
description: Use C# events, UnityEvents, Inspector listeners, lambdas and Action or Func fields between simulated scripts in Unity.
---

# C# events, UnityEvents and delegates

In Unity, scripts often talk through C# events, `UnityEvent`s and delegates. You can keep using them in simulated code.

{% tabs %}
{% tab title="Godot" %}
{% hint style="info" %}
This page is for Unity. In Godot, scripts talk through signals. See [Events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Godot C#" %}
{% hint style="info" %}
This page is for Unity. In Godot C#, scripts talk through the match's events. See [Events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Three.js" %}
{% hint style="info" %}
This page is for Unity. In Three.js, scripts talk through the match's events. See [Events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
This page is for Unity. In Unreal, simulated Actors talk through the match's [events](../events.md) (`ON`, `Send`, `Match::Send`), or call each other's methods through a pointer. Simulated C++ can't hold a lambda yet: make it a method.
{% endhint %}
{% endtab %}

{% tab title="Unity" %}
## Use a C# event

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

The second subscription is a method of another object, this spawner:

{% code title="Spawner.cs" %}
```csharp
public class Spawner : SimulatedIdentity
{
    public int respawns;

    public void Respawn(Enemy dead) => respawns++;
}
```
{% endcode %}

You write it as in any Unity project: subscribe with `+=`, take it off with `-=`, and raise the event with `?.Invoke(...)`.

- The subscribed methods run right there, inside the match, in the order they were subscribed.
- The subscription is part of the match, like any simulated field. Every machine has the same one.
- The class that raises the event is `partial`.

**Subscribe in simulated code**: in a `[Simulate]` method, an `[On<T>]` method, a `[Command]`, or a method they call.

Plain C# scripts, such as a HUD or a sound player, can subscribe to the same event. They hear it on each machine once the *tick* has run there. A tick is one step of the match, at [its tick rate](../../multiplayer/settings.md).

## Use a UnityEvent

A `UnityEvent` or `UnityEvent<T>` field works the same way, with Unity's method names:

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

A manager adds one to the player's `Health`, and takes the listeners off when the game is over:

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

`AddListener` does the same as `+=`: it adds at the end, and adding twice means being called twice.

A Button's `onClick` and other events of Unity's own objects are different: a click happens on one machine. Add their listeners in plain C#, and have the listener call a [command](../commands.md) to change the match.

## Set listeners in the Inspector

Wire `Health.onDeath` to `GameManager.GameOver` in the Inspector, as in any Unity project. Then save the scene or the prefab. The match calls `GameOver` once each time the event is raised, on every machine.

{% hint style="warning" %}
**Commit the `PurrListeners.g.cs` files with your scenes.** Cheetah writes them next to your scripts, and a build server needs them to build correctly.
{% endhint %}

The method must:

- be on a simulated script in the same assembly, on an object that is in the match
- return nothing
- take what the Inspector hands it

The Inspector can hand it:

- nothing
- the event's own values (Unity's "Dynamic" list)
- an `int`, `float`, `string` or `bool` you typed, kept for each object
- an object you set

Listeners set in the Inspector run first, then the ones your code added, as in Unity. A listener on one of Unity's own objects (a GameObject's `SetActive`, an AudioSource's `Play`) or on a plain script still works too. Unity calls it on each machine, once the tick has run.

## Subscribe a lambda

```csharp
[On<Events.Spawned>]
void OnSpawned()
{
    player.Died += c => SetPhase(Phase.Defeat);    // reaches its script's members: fine
    int reward = 5 + bonus;
    player.Died += _ => bonus += reward;           // takes a local that nothing changes later: fine
}
```

A lambda can use its script's fields and methods, its own parameters, and the locals and parameters of the method around it. It keeps those locals **as they are when you subscribe it**.

So a lambda can't take a local that changes later (PCS0580). Copy the value, or use a field:

```csharp
var levelNow = level;                  // the value it has now
player.Died += _ => Reward(levelNow);

player.Died += _ => Reward(level);     // ...or keep `level` in a field, read when the lambda runs
```

You can't take a lambda off with `-=`, because each lambda you write is a new delegate. To take it off later, subscribe a method instead.

## Keep code in an `Action` or `Func`

You can keep a method or a lambda in a field, and call it later:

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

This works for a field, an auto-property, a parameter, a local and a method's result. It also works for a field of one of your game's data classes, such as an upgrade's `Action<Hero> apply`.

It can hold a method of a simulated script, a lambda written in one, or a static method of your game.

- **Calling an empty one does nothing.** A `Func` then gives `0`, `false` or its type's default. In plain C#, the call would throw.
- **It isn't called once its object is destroyed.** For `wave = helper.Wave;`, that object is `helper`.
- **It can be a list.** If you add to a field with `+=`, it works like an event: `+=`, `-=`, and `?.Invoke(...)`. `onRing = Count;` makes the list hold `Count` alone, and `= null` empties it.
- **It always starts empty.** Unity doesn't save delegates, so you can't set these fields in the Inspector.

## Details

### What you can subscribe and raise

You can subscribe:

- a method of a simulated script, its own (`Tally`) or another's through a reference (`spawner.Respawn`)
- a static method of a simulated script: `Enemy.AnyDied += Record;`
- a lambda: `enemy.Died += e => kills++;`

You can subscribe to the script's own event (`Died += OnDied;`), to another object's event through a field that references it (`enemy.Died += Tally;`), and to a `static event`.

| To | Write |
|---|---|
| Raise the event | `Died?.Invoke(x)`, `Died.Invoke(x)` or `Died(x)` |
| Ask whether anything is subscribed | `Died != null`, `Died == null` |
| Take every subscription off, in the event's own script | `Died = null;` |

Subscriptions are rolled back and replayed with the match, kept in a snapshot and checked every tick.

### Order, and subscribing twice

These work as in C#:

- A method subscribed twice is called twice. `-=` takes off its last subscription for that object, and does nothing if there is none.
- A raise calls the methods that were subscribed when it began. A method taken off during the raise is still called in it. A method added during the raise is called from the next one.
- The lines after the raise see what the called methods changed.

### Destroyed, off and disabled objects

- **A destroyed subscriber isn't called.** In C# it still would be, because the C# object outlives Unity's. Its subscription is taken off at the next `+=` to that event, so the list doesn't keep growing.
- **A destroyed publisher's subscriptions go with it.**
- **An object that is off, or a script that is disabled, still hears its events**, as in C#. Being off stops Unity's messages and `[Simulate]` methods, not a delegate.

To stop hearing while off, subscribe at `Enabled` and take it off at `Disabled` (see [Turning objects off](../../unity/turning-objects-off.md)):

```csharp
[On<Events.Enabled>] void OnEnabled()   { bell.Rang += Count; }
[On<Events.Disabled>] void OnDisabled() { bell.Rang -= Count; }
```

### What a subscribed method can do

The method runs for the object it was subscribed for. It can:

- change its own script's fields and move its own `transform`
- use its object's other components (`GetComponent<...>()`) and its own `PurrRigidbody` or `PurrRigidbody2D`
- read the values it is handed, and use statics
- call other methods and raise other events

It can't do these (PCS0581, reported at the `+=`):

| Not allowed | Do this instead |
|---|---|
| Be a coroutine, or start one | Send its object an event (`Send(new DiedHeard())`), and start the coroutine in that object's `[On<DiedHeard>]` method |
| Loop over `FindAll` or `FindObjectsOfType`, read a player's devices or the screen, or ask the physics | Do that in a `[Simulate]` method, and keep what you need in a field |
| Change the object it is handed: `dead.hp = 0;` | Call a method of that object that makes the change: `dead.Hit(...)` |
| Take a different number of values than the event hands | Match the event's values |

### More about UnityEvents

- `RemoveListener` takes off **every** place the method has for that object, as Unity's does. C#'s `-=` takes off only the last one.
- `RemoveAllListeners()` takes off what your simulated code added. It leaves the Inspector's listeners, as Unity's does, and those that plain scripts added.
- `onDeath = new UnityEvent();` drops the Inspector's listeners too.
- `onDeath != null` is always true, because Unity makes a `UnityEvent` for each field it saves.
- Plain scripts that add listeners, such as a health bar, hear each `Invoke` once the tick has run.

A line that would take nothing off gives an error that tells you where to take listeners off instead:

- `RemoveAllListeners()` or `RemoveListener(M)`, on an event your simulated code adds no listener to
- `RemoveListener(M)`, when your simulated code never adds `M`
- `-=` or `RemoveListener` of a lambda

Take a plain script's listeners off where they were added, for example in an unmarked `void OnDisable()`.

For Unity's own events, such as a Button's `onClick`, add the listeners in a script that isn't simulated, or in a message with no `[On<T>]`, such as `void OnEnable()`. A `[Command]` that the listener calls is sent to the match from there (PCS0108).

### More about Inspector listeners

**The generated file.** The build reads your simulated scripts' UnityEvents from the scenes and the prefabs. It lists each pair (`Health.onDeath -> GameManager.GameOver void`) in `PurrListeners.g.cs`, next to the script with the event. The file holds only comments. Unity compiles it into that script's assembly and no other, and that compile makes the call part of the match.

With the file committed, a build server's batch build or a fresh clone builds correctly in one go. If the file doesn't match the scenes and prefabs, a batch build stops with an error that names the pair. Open the project in the editor to write the file again.

**Each object has its own listeners.** Two instances of a prefab each call their own, also when one instance changes the listener. A simulated object you set as the value is handed as itself, like any reference.

**Off, Editor and Runtime, Runtime Only.** This switch works as in Unity: **Off** isn't called, the other two are.

**A method you haven't wired yet.** You can write `public void Score(int points) { score += points; }` first and wire it later. It compiles, so the Inspector can list it. Until you wire it, a hint (PCS0937) says that nothing calls it. If a Button's OnClick or plain C# called it, it would run as plain C#, and its changes would stay on that machine. Make such a method a `[Command]` instead.

**No double calls.** For a listener the match calls, Cheetah turns off Unity's own call. For this, the script with the UnityEvent must be `partial` when it has no View of its own (PCS0540).

**Not supported yet**: a listener on a method of the script's base class, which the Inspector may name by that base class, and a `static` `UnityEvent` field.

The game still builds with these, but you get a warning at the object:

| The listener is | What happens, and the fix |
|---|---|
| A `[Command]` method | Every machine would send it, and the match would run it once for each. Take `[Command]` off: the match then calls it once |
| A `[Simulate]`, `[On<T>]` or `[View]` method | The match runs those itself. Wire a plain method of the script, and call it from there |
| A missing object or method (the Inspector shows it as missing) | Neither Unity nor the match calls anything |
| On an object that isn't in the match, because it's inactive | Make it active, or take the listener off |
| A method of a simulated script in another assembly | One assembly's simulated code can't call another's. Move the script into the publisher's assembly, or raise an event of the other assembly's own and listen there |
| On a UnityEvent that only plain C# raises | Its listeners stay Unity's |

### What a lambda can keep

- A local that a lambda keeps must be something a script's field can hold: a number, a bool, an enum, a vector or other struct, a string, or a simulated object (PCS0580).
- A local counts as changing later in three cases: it is changed after the lambda, in a loop around it (such as a `for` loop's counter), or by another lambda or a local function.
- A `foreach` loop's variable is a new one each time round, so a lambda can take it.

### What it costs

A raise calls each subscribed method right there. If a subscribed method changes its object's fields, each raise has to see what the one before it changed. The method that raises the event then runs on one thread. The Schedule window and a hint (PCS0936) tell you, and name the event and the methods.

That's fine when few objects raise the event in a tick. When many do, have the subscribed method send its object an event, and change the fields in that object's `[On<T>]` method. That runs at the end of the tick and keeps the work spread over threads.

## If you get an error

### PCS0580: the subscription

| Cause | Fix |
|---|---|
| A lambda takes a local that changes later | Copy it to a new local, or use a field (see [Subscribe a lambda](#subscribe-a-lambda)) |
| `+=` of something that isn't a method or a lambda, such as a local that holds an `Action` | Subscribe a method, or write the lambda there |
| An event set to a delegate: `Died = OnDied;` | Subscribe with `+=`, or clear with `= null` |
| A subscription through a loop's row, or through `Previous()` | Subscribe through a field that references the object |
| `+=` in a `[View]` method or an `[On<T>, Local]` handler | Subscribe in a `[Simulate]` method, an `[On<T>]` method or a `[Command]` |

### PCS0581: the method or the raise

| Cause | Fix |
|---|---|
| A subscribed method does something it can't | See [What a subscribed method can do](#what-a-subscribed-method-can-do) |
| An event whose methods return a value: `event Func<int>` | Have the methods set a value that the raiser reads, or write a method the publisher calls |
| A raise in a `[View]` method or an `[On<T>, Local]` handler, or a call there of an `Action` or `Func` field | Do it in a `[Simulate]` method, an `[On<T>]` method or a `[Command]` |
| An `Action` or `Func` field holds a method that starts a coroutine | Have it send an event, and start the coroutine in that event's handler |

### PCS0582: a raise that can't end

A method can raise the event it is subscribed to, as in C#, if something ends the chain. These can't end:

- a method of the publisher's own script, when only the publisher subscribes, that raises the same event again on every path
- a method subscribed to a `static event` that raises it again on every path
- a method that calls the `Action` or `Func` field that holds it, on every path

Raise it again only under a test that ends (`if (chain < 3)`). Or send an event, which the script's `[On<T>]` method hears once the raise is done.

### PCS0583: an `Action` or `Func` field

| Cause | Fix |
|---|---|
| A static field that holds code | Keep it in a field of a simulated script |
| A method of .NET's or Unity's: `scale = Math.Abs;` | Keep a lambda that calls it: `value => Math.Abs(value)` |
| A method of a plain class's object | Keep a method of a simulated script that changes it |
| Code kept in a list or an array | Keep which one it is (an enum or a number), and pick the method with a `switch` |
| A local function | Make it a method of the script, or a lambda |
| Two delegates compared: `onDone == other` | Compare what they are for, or test each against `null` |
| A `Func`'s result that may be null: `scale?.Invoke(2) ?? 0` | Test it first: `scale != null ? scale(2) : 0` |
| A list you `+=` to, handed on as one value: `Later(onRing)` | Hand on a lambda that raises it: `() => onRing?.Invoke()` |

### PCS0506: a raise in plain C#

The raise is in a method that nothing in the match calls, or in one of Unity's messages such as `OnMouseDown`. It would call only plain C#'s listeners, on this machine, and none of the methods your simulated code subscribed.

Make the method that raises it a `[Command]` (your IDE offers to), or call it from a `[Simulate]` or `[On<T>]` method. **Make Simulated** does this for you: it makes that method the command, and leaves the subscribed methods as you wrote them.

### PCS0540: the script isn't `partial`

Add `partial` to the class that raises the event. Plain C# may listen to it too, and the part generated for you calls those listeners on each machine.

## Next

- [Messages by name](send-message.md): `SendMessage`, `BroadcastMessage` and `SendMessageUpwards`.
- [Events](../events.md): Cheetah's own events, and hearing them on this machine.
{% endtab %}
{% endtabs %}
