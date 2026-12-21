---
description: SetActive(false) and enabled = false in simulated code - turning objects and scripts off on every machine, with pools, physics and the hierarchy.
---

# Turning objects off

`gameObject.SetActive(false)` in your simulated code turns the object off as Unity does, on every machine. The object stays, with every value it has, and none of its `[Simulate]` or `[View]` methods run until it is on again. Unity's own object is off too, so it is not drawn and its plain scripts' `Update` isn't called.

Whether an object is on is part of the match's state. It is rolled back and replayed with the match, kept in a snapshot and checked every tick, like any field. (A tick is one step of the match: Unity's Fixed Timestep, or `[assembly: Settings(tickRate = ...)]`.)

You can also turn a single script off with `enabled = false`, as in Unity ([Turning a script off](#turning-a-script-off)).

This page covers what works, what is refused and what to write instead, where the simulation behaves differently from Unity, and what isn't supported yet.

## Turning one off and on

```csharp
public class Lamp : SimulatedIdentity
{
    public int ticks;
    public Lamp partner;

    [Simulate]
    void OnTick()
    {
        ticks += 1;
        if (ticks == 30) gameObject.SetActive(false);         // this object
        if (ticks == 60) partner.gameObject.SetActive(true);  // another, through a reference
    }
}
```

`SetActive` works on:

* the object's own `gameObject`;
* another simulated object's (`partner.gameObject`, or `GetComponent` of one);
* a `GameObject` field that the simulation keeps as an object of the match: one whose place it reads, or that it compares, sets or passes on ([Unity's own objects](#unitys-own-objects) explains the difference).

`SetActive(true)` puts the object back as it was left, with every field as it was.

While an object is off:

* its `[Simulate]` and `[View]` methods don't run;
* other objects still read and write its fields through references, and call its methods, which run, as in Unity;
* an event sent to it (`[On<T>]`) and a player's command to it still run, since they are calls of its methods;
* Unity's object is off on every machine.

## Events as an object turns

Your `[On<T>]` methods for an object's lifecycle run the way Unity runs its messages when an object turns on or off:

| Event | Like Unity's |
|---|---|
| `Events.EarlySpawned` | `Awake` |
| `Events.Enabled` | `OnEnable` |
| `Events.Spawned` | `Start` |
| `Events.Disabled` | `OnDisable` |
| `Events.Destroyed` | `OnDestroy` |

* **Turned off**: `Disabled` comes, and every coroutine its scripts started stops, as `StopAllCoroutines` would. A call that `Invoke` or `InvokeRepeating` put off still runs later, as in Unity.
* **Turned on**: `Enabled` comes. An object that was never on (saved off in a scene or a prefab, or made off) gets `EarlySpawned`, `Enabled` and then `Spawned` the first time it comes on, and none of them before.
* **Destroyed**: `Disabled` comes only if the object was on, and `Destroyed` only if it was ever woken.

```csharp
using System.Collections;

public class Torch : SimulatedIdentity
{
    public int lit, doused, flickers;

    [On<Events.Enabled>] void OnEnabled() => lit += 1;
    [On<Events.Disabled>] void OnDisabled() => doused += 1;
    [On<Events.Spawned>] void OnSpawned() => StartCoroutine(Flicker());   // stops while the torch is off, as Unity's does

    IEnumerator Flicker()
    {
        while (true) { flickers += 1; yield return new WaitForSeconds(0.5f); }
    }
}
```

Turning an object off and on in one tick runs `OnDisabled` and then `OnEnabled`, each once. Turning off an object that is already off runs nothing.

## Asking whether one is on

`activeSelf` and `activeInHierarchy` read the match's state, of the object's own `gameObject` or another's:

```csharp
if (!partner.gameObject.activeSelf) waited += 1;
```

## Turning a script off

`enabled = false` turns one script off, its own or another simulated object's, as in Unity:

```csharp
public class Switch : SimulatedIdentity
{
    public Torch torch;
    public int ticks;

    [Simulate]
    void OnTick()
    {
        ticks += 1;
        if (ticks == 30) torch.enabled = false;            // another script, through a reference
        if (ticks == 60) GetComponent<Torch>().enabled = true;
        if (!torch.enabled) Debug.Log("dark");             // reading it
    }
}
```

While a script is off:

* its `[Simulate]` methods don't run, but its `[View]` methods still do (see [Where it behaves differently from Unity](#where-it-behaves-differently-from-unity)). Its object's other scripts go on;
* turning it off sends it `Disabled`, and turning it on again sends `Enabled`;
* its coroutines and its `Invoke`s go on, its `[On<T>]` events and commands still reach it, and other objects still read its fields and call its methods, as in Unity;
* `EarlySpawned` has come if its object is on. `Spawned` waits until the script is first enabled, and then comes once.

`isActiveAndEnabled` is the two together: the object is on and the script is enabled.

Writing `enabled` is a statement of its own, as `SetActive` is. `torch.enabled = !torch.enabled;` works, and so does `torch.enabled = ticks < 30;`. But `enabled ^= true;` and `was = torch.enabled = false;` are refused (PCS0510), with the line to write instead.

A class and the classes derived from it share one `enabled`: an object has one script of each such family.

### Scripts saved disabled

A simulated script you saved disabled in the Inspector is in the match, off, with every value it has, until your code enables it.

That needs your code to mention that class's `enabled` somewhere. Where no line reads or writes it, nothing could keep the script off, so it runs, on, and the build warns you, naming the object and the line that would keep it off until then.

## Searches

As in Unity, searches leave out objects that are off: `FindObjectsOfType<T>()`, `FindObjectsByType<T>(...)`, `FindFirstObjectByType<T>()`, `FindAnyObjectByType<T>()`, `FindAll<T>()` and the tag searches. The forms that ask for them find them too: `FindObjectsOfType<T>(true)` and `FindObjectsInactive.Include`.

Whether a search includes objects that are off has to be known when the code is compiled. `FindObjectsOfType<T>(includeOff)` with a variable is refused (PCS0538). Write `true` or `FindObjectsInactive.Include`, or two searches under an `if`.

## Objects under others

Turning an object off turns off everything under it, as in Unity. Each keeps its own `activeSelf`, and `activeInHierarchy` is false for all of them.

* **Going off**: each one that was on hears `Disabled`, as Unity's hear `OnDisable`. The objects under an object hear it before the object itself, in the hierarchy's order, so the object you turned off hears it last. Their `[Simulate]` and `[View]` methods stop and their bodies leave the physics. One already off by its own flag, and what is under it, hears nothing.
* **Coming on again**: each object under it comes on whose own flag, and every flag between it and the object, is on. Each hears `Enabled` (with `EarlySpawned` before it and `Spawned` after, if it was never on), the object first and then what is under it. One you turn on by itself under an object that is off stays off, and comes on with that object.

```csharp
public class Door : SimulatedIdentity
{
    public Transform hinge;     // the door's panel and handle are under it
    public Transform shelf;     // saved off in the scene
    public Transform crate;
    public int ticks;

    [Simulate]
    void OnTick()
    {
        ticks += 1;
        if (ticks == 30) hinge.gameObject.SetActive(false);   // the panel and handle go off too
        if (ticks == 60) crate.SetParent(shelf);               // off while the shelf is
        if (ticks == 90) shelf.gameObject.SetActive(true);    // the shelf on, and the crate with it
    }
}
```

Moving an object with `SetParent` (or `transform.parent = ...`) under an object that is off turns it off, with its `Disabled`. Moving it out from under one turns it on again. `DetachChildren` and `Instantiate` with a parent do the same. A turn and a move in one tick apply in the order your code ran them, as Unity's do.

## Objects saved off

An object you saved off in a scene or a prefab is in the match, off, with every value the Inspector gave it, and comes on when your code turns it on.

In a game whose code never turns objects off or asks whether they are on, an object saved off is left out of the match.

## Physics

An object you turn off leaves the physics world with its `PurrRigidbody` (or `PurrRigidbody2D`) and colliders, as Unity's does. Nothing hits it, it doesn't fall, and a body sent to a place (`MovePosition`, `MoveRotation`) doesn't move: the place is forgotten. `FindObjectsOfType<PurrRigidbody>()` leaves it out, as Unity's does, and `FindObjectsOfType<PurrRigidbody>(true)` finds it.

Turned on, it is back where it was:

* **3D**: it keeps its speeds while off, and comes back moving with them, or with what your code set while it was off. Neither it nor what it touched hears `OnCollisionExit` or `OnTriggerExit` as it goes off, as in Unity.
* **2D**: it comes back still. Both it and what it touched hear `OnCollisionExit2D` and `OnTriggerExit2D` as it goes off, as in Unity (`Physics2D.callbacksOnDisable`).

In both, the enter messages come again if it comes back touching something. An object saved off in a scene or prefab is out of the physics until your code turns it on.

## A pool

A pool that fills itself works as in Unity:

```csharp
var made = Instantiate(shotPrefab);
made.SetActive(false);
var shot = made.GetComponent<Shot>();
if (shot != null) shot.speed = 5;
pool.Add(shot);
```

Each object hears `EarlySpawned` and `Enabled` as it is made, and `Disabled` as it is turned off. Its `Spawned` waits until you first turn it on. What the lines after the `Instantiate` set (here `speed`) is what it is made with, whether the `SetActive(false)` is among them or not.

### Claiming a pooled object

**`activeSelf` changes at the end of the tick**, so two requests in the same tick can both pick the same inactive shot. Give `Shot` a simulated field `public bool reserved;` and claim the shot before turning it on:

```csharp
foreach (var shot in pool)
{
    if (shot.reserved || shot.gameObject.activeSelf) continue;
    shot.reserved = true;
    shot.gameObject.SetActive(true);
    break;
}
```

When returning the shot, set `shot.reserved = false;` alongside `shot.gameObject.SetActive(false);`. An active shot still reads as active for the rest of that tick.

### Returning one

A method that takes the object back works too:

```csharp
public void Return(GameObject obj)
{
    if (!obj.activeSelf) return;
    obj.SetActive(false);
}
```

`obj` is the simulation's object where every call hands it one: `Return(pool[i])`, `Return(shot.gameObject)`, or what `Instantiate` made. Where a call hands it one of Unity's own objects (one your code asks Unity-only things of, such as its `Light`), `obj` is Unity's object, and the error at `obj.activeSelf` names that call. A `Transform` or a simulated script handed in (`Hide(shot.transform)`, `Mute(shot)`) is always the simulation's object.

### Lambdas and LINQ over a pool

A lambda passed to a list's own `ForEach` or search, or to LINQ, over a list the simulation keeps, is handed the simulation's objects, just as a `foreach` over it is. For example, `pool.ForEach(o => o.SetActive(false))`, `pool.Count(o => o.activeSelf)`, and `pool.Find(o => !o.activeSelf)`, whose answer is one of them (or `null`).

The same goes for `Where`, `OrderBy` and the other steps that only pick or order objects, `Union`, `Except` and `Intersect` of two such lists, a `Select` that gives the objects (`shots.Select(s => s.gameObject)`), and `Zip` and `Join`, whose lambdas are handed the objects of each list (`pool.Zip(shots, (o, s) => o.activeSelf && s != null)`).

## Unity's own objects

A `GameObject` field that only lines reaching Unity use (a UI panel: `View(() => gameOver.SetActive(true));`, or a `[View]`) is Unity's object, not the match's. The line runs on each machine ([What only this machine shows](../simulated-code/views.md)) and turns off nothing of the match. Left in a simulated method outside a View, the line is an error whose fix wraps it.

Don't point such a field at a simulated object: that object follows the match, and comes back on the next frame. Reach a simulated object through its class instead (`public Lamp partner;` and `partner.gameObject.SetActive(...)`), and it is the match's.

## Where it behaves differently from Unity

* **A turn happens at the end of the tick**, as `AddComponent` and `Destroy` do. Unity's happens at once. So after `SetActive(false)`, `activeSelf` still reads `true` for the rest of that tick, and another object's `[Simulate]` method later in the same tick still runs for it. From the next tick it is off everywhere.
* **`SetActive` is a statement of its own** (`x.SetActive(false);`), not part of a longer expression.
* **Not in a `[View]` method.** A view shows the match and changes nothing of it, and an object turned off is off on every machine. Turn it off in a `[Simulate]` method, an `[On<T>]` method or a `[Command]`. The same goes for `enabled`.
* **A script turned off is turned at the end of the tick too**: `enabled` reads `true` for the rest of that tick.
* **A `Spawned` already on its way still comes.** An object turned off, or a script disabled, in the tick it was made still gets its `Spawned` (and a script that disables itself as it hears `EarlySpawned` gets `Enabled` and `Spawned` that tick). Unity's gets neither `OnEnable` nor `Start`.
* **Unity's own script follows `enabled`.** In the frame that shows the turn, Unity's script is disabled or enabled as the match has it, so its `[View]` methods and its plain `Update` stop and go on with it. Plain C# that turns it turns it on this machine alone, until the match next does.
* **One object's scripts hear a turn in the order their classes are written**, not in the order of the scripts on the object.
* **An object turned off in its `Update` still runs its own `LateUpdate` that tick**, since the turn happens at the end of the tick.
* **With 2D physics, the exit and the enter come a tick later than Unity's.**
* **A pooled object's `Spawned` waits only where the `SetActive(false)` surely runs in the same block as its `Instantiate`**, with nothing between them but the lines that set it and keep it in a list (`pool.Add(b);`). Turned off under an `if`, in another block, or after a line that hands it to a method, it gets its `Spawned` as it is made.
* **A child destroyed in the tick its parent is turned off**, before or after: the child hears its `Disabled` and `Destroyed` as your code destroys it, and the parent hears its `Disabled` after. Unity's child is still there until the frame ends: it hears its `OnDisable` as the parent goes off, before the parent's, and its `OnDestroy` at the frame's end.
* **An object made under one that is off** (`Instantiate(prefab, parent)` with the parent off) hears `EarlySpawned` and `Enabled` as it is made, then `Disabled`, and its `Spawned` waits until it is on. Unity's hears nothing until it comes on.
* **A parent changed by your own C** (an `extern` function) doesn't turn what it moves on or off: change parents in C#.
* **A list a class keeps of itself** (a static list it adds to as it hears `Enabled` and removes from at `Disabled`, or in a plain `OnEnable` and `OnDisable`) holds the objects that are on, which is what Unity gives for that idiom. One kept at `EarlySpawned` and `Destroyed` would include the objects that are off too in Unity, and doesn't here. Neither leaves out a script that is disabled.

## Not supported yet

* **A collider in a body above it.** An object with a collider and no `PurrRigidbody` of its own, under an object with one, is part of that body. If it is turned off itself, or is under an object turned off below the body, its collider stays in the body, touching and weighing, until it is on again; Unity takes it out. The build warns of one saved that way, at the object, and the Console warns of one your code turns off, once for each object. Where it must stop touching, turn its collider off as well, in a class on that object (`GetComponent<Collider>().enabled = false;`), which leaves its mass in the body. An object with a `PurrRigidbody` of its own leaves the physics whole, as in Unity.
* **`Instantiate` of a prefab saved off** is made off and waits for your code to turn it on, but this isn't tested yet.
* **One assembly turning off another assembly's objects.** Put the code that turns objects off in the same assembly as their classes.

## Read next

* [Spawning, owners and finding objects](../simulated-code/spawning.md): making and removing objects in the match.
* [Physics](../world/physics/README.md) and [2D physics](../world/physics-2d/README.md).
* [Waiting in the match's time](../simulated-code/waiting-and-timers.md): coroutines and `Invoke` in the match.
