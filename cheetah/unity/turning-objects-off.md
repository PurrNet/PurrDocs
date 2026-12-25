---
description: Turn objects and scripts on and off on every machine with SetActive and enabled, and make a pool.
---

# Turn objects on and off

In simulated code, `gameObject.SetActive(false)` turns an object off on every machine. `enabled = false` turns off one script. Both work much as they do in Unity.

## Turn an object off and on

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

While an object is off:

* It isn't drawn.
* Its `[Simulate]` and `[View]` methods don't run, and neither does the `Update` of its plain scripts.
* It keeps all its values. `SetActive(true)` brings it back as you left it.
* Other scripts can still read and write its fields and call its methods.
* Events sent to it (`[On<T>]`) and commands from a player still run.

{% hint style="info" %}
**The change happens at the end of the tick.** A *tick* is one fixed step of the match's time. For the rest of that tick, `activeSelf` still reads the old value and the object's other methods still run. In Unity, the change happens at once.
{% endhint %}

Call `SetActive` in a `[Simulate]`, `[On<T>]` or `[Command]` method. A `[View]` method can't turn a simulated object off, because a view only shows the match.

## Check whether an object is on

Read `activeSelf` or `activeInHierarchy`, on your own `gameObject` or another's:

```csharp
if (!partner.gameObject.activeSelf) waited += 1;
```

## Run code when an object turns on or off

Use these events in an `[On<T>]` method. They match the Unity messages you know:

| Event | Like Unity's |
|---|---|
| `Events.EarlySpawned` | `Awake` |
| `Events.Enabled` | `OnEnable` |
| `Events.Spawned` | `Start` |
| `Events.Disabled` | `OnDisable` |
| `Events.Destroyed` | `OnDestroy` |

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

* **When it turns off**, it gets `Disabled`, and every coroutine its scripts started stops. A call set up with `Invoke` or `InvokeRepeating` still runs later.
* **When it turns on**, it gets `Enabled`.
* **The first time it is ever on**, it gets `EarlySpawned`, `Enabled` and then `Spawned`. An object that starts off gets none of them before that.
* **When it is destroyed**, it gets `Disabled` only if it was on, and `Destroyed` only if it was ever on.

If you turn an object off and on in the same tick, `OnDisabled` and then `OnEnabled` run once each. Turning off an object that is already off runs nothing.

## Turn one script off

`enabled = false` turns off one script, on its own object or another simulated object:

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

* Its `[Simulate]` methods don't run. The object's other scripts go on.
* Its coroutines and `Invoke` calls go on.
* Its `[On<T>]` events and commands still reach it. Other scripts can still read its fields and call its methods.

It gets `Disabled` when it turns off, and `Enabled` when it turns on. Like `SetActive`, the change happens at the end of the tick, and a `[View]` method can't make it.

`isActiveAndEnabled` is true when the object is on and the script is enabled.

## Turn off an object with children

Everything under the object turns off with it. Each child keeps its own `activeSelf`, and `activeInHierarchy` is false for all of them.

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

* **When the parent turns off**, each child that was on gets `Disabled`. Children get it before the object above them. A child you had already turned off gets nothing, and neither does anything under it.
* **When the parent turns on**, children come back on too, except those you turned off themselves and what is under those. The parent gets `Enabled` first, then its children.
* **If you turn on a child under a parent that is off**, it stays off until the parent is on.
* **If you move an object under a parent that is off**, with `SetParent` or `transform.parent = ...`, it turns off and gets `Disabled`. Moving it out turns it on again. `DetachChildren` and `Instantiate` with a parent follow the same rule.

If you turn and move an object in one tick, the changes apply in the order your code made them.

## Reuse objects with a pool

Make each object, turn it off, and keep it in a list:

```csharp
var made = Instantiate(shotPrefab);
made.SetActive(false);
var shot = made.GetComponent<Shot>();
if (shot != null) shot.speed = 5;
pool.Add(shot);
```

Each object gets `EarlySpawned` and `Enabled` as it is made, then `Disabled`. Its `Spawned` waits until you first turn it on.

### Take an object from the pool

`activeSelf` changes at the end of the tick, so two requests in one tick could pick the same shot. To prevent that, give `Shot` a simulated field `public bool reserved;` and set it as you take the shot:

```csharp
foreach (var shot in pool)
{
    if (shot.reserved || shot.gameObject.activeSelf) continue;
    shot.reserved = true;
    shot.gameObject.SetActive(true);
    break;
}
```

### Return an object to the pool

Set `shot.reserved = false;` and call `shot.gameObject.SetActive(false);`. The shot still reads as active for the rest of that tick.

A method that takes the object works too:

```csharp
public void Return(GameObject obj)
{
    if (!obj.activeSelf) return;
    obj.SetActive(false);
}
```

### Search a pool with lambdas and LINQ

You can use a list's own methods or LINQ on a pool:

* `pool.ForEach(o => o.SetActive(false))` turns them all off.
* `pool.Count(o => o.activeSelf)` counts the ones that are on.
* `pool.Find(o => !o.activeSelf)` gives one that is off, or `null`.

These also work: `Where`, `OrderBy` and other steps that only pick or order objects, `Union`, `Except` and `Intersect` of two pools, and `Select` that gives objects (`shots.Select(s => s.gameObject)`). So do `Zip` and `Join`, as in `pool.Zip(shots, (o, s) => o.activeSelf && s != null)`.

## Start with an object or script off

Turn an object off in a scene or a prefab, and it starts the match off, with its Inspector values. It comes on when your code turns it on.

The same works for a script you disable in the Inspector. It stays off until your code enables it. It gets `EarlySpawned` if its object is on, and `Spawned` once, when it is first enabled.

Your code must use the feature somewhere:

* If no code in the game turns objects off or asks whether they are on, an object saved off is left out of the match.
* If no line reads or writes that class's `enabled`, a script saved disabled runs anyway. The build warns you, and names the object and the line that would keep it off.

## Find objects that are off

Searches leave out objects that are off, as in Unity. This is true for:

* `FindObjectsOfType<T>()` and `FindObjectsByType<T>(...)`;
* `FindFirstObjectByType<T>()` and `FindAnyObjectByType<T>()`;
* `FindAll<T>()` and the tag searches.

To find them too, write `FindObjectsOfType<T>(true)` or pass `FindObjectsInactive.Include`.

## Physics

When you turn off an object with a `PurrRigidbody` (or `PurrRigidbody2D`), it leaves the physics with its colliders. Nothing hits it and it doesn't fall. A move you asked for with `MovePosition` or `MoveRotation` is forgotten.

When it turns on, it is back where it was:

| | 3D | 2D |
|---|---|---|
| **Its speed** | Kept, or what your code set while it was off | It comes back still |
| **Exit messages as it turns off** | None, for it or what it touched | `OnCollisionExit2D` and `OnTriggerExit2D`, for both, as in Unity (`Physics2D.callbacksOnDisable`) |
| **Enter messages, if it comes back touching something** | Yes | Yes |

With 2D physics, the exit and enter messages come a tick later than Unity's.

An object saved off is out of the physics until your code turns it on. `FindObjectsOfType<PurrRigidbody>()` leaves out bodies that are off, and `FindObjectsOfType<PurrRigidbody>(true)` finds them.

## Objects that are not part of the match

Some `GameObject` fields hold an object that only Unity uses, such as a UI panel. If only local code uses the field, the object isn't part of the match. Turn it on or off in a view, on this machine: `View(() => gameOver.SetActive(true));` or a `[View]` method ([Showing the match on screen](../simulated-code/views.md)). In a simulated method without `View`, the line is an error, and its fix adds the `View`.

Don't use such a field for a simulated object. The object follows the match, so it comes back on the next frame. Use a field of its class instead: `public Lamp partner;` and `partner.gameObject.SetActive(...)`.

`SetActive` changes the match when you call it on:

* your own `gameObject`;
* another simulated object's, such as `partner.gameObject` or one from `GetComponent`;
* a `GameObject` field the match keeps as its own object. It does when simulated code reads the object's place, or compares, sets or passes on the field.

## If you get an error

| Error | Fix |
|---|---|
| **PCS0510**: `enabled` is set inside a longer expression, such as `enabled ^= true;` or `was = torch.enabled = false;` | Give it a line of its own. The error says what to write. `torch.enabled = !torch.enabled;` and `torch.enabled = ticks < 30;` work. |
| `SetActive` is part of a longer expression | Give it a line of its own: `x.SetActive(false);` |
| **PCS0538**: a search gets a variable, `FindObjectsOfType<T>(includeOff)` | Write `true` or `FindObjectsInactive.Include`, or write two searches under an `if`. The choice must be known when the code compiles. |
| `obj.activeSelf` gives an error in a method that takes a `GameObject` | One of the calls passes an object that isn't part of the match, such as one you ask for its `Light`. The error names that call. Pass `pool[i]`, `shot.gameObject` or what `Instantiate` made. A `Transform` or simulated script also works: `Hide(shot.transform)`, `Mute(shot)`. |

## Limits

* **A child collider under a body stays in the physics.** This means an object with a collider but no `PurrRigidbody`, under an object that has one.
  * If you turn off the child, its collider still touches things and adds its weight. Unity takes it out.
  * The build warns about one that is saved off. The Console warns once for each object your code turns off.
  * To stop it touching things, also turn off the collider in a class on that object: `GetComponent<Collider>().enabled = false;`. Its mass stays in the body.
  * A child with its own `PurrRigidbody` leaves the physics whole, as in Unity.
* **`Instantiate` of a prefab saved off** makes an object that is off until your code turns it on. This isn't tested yet.
* **Code can't turn off objects of another assembly.** Put the code in the same assembly as the objects' classes.
* **A class and the classes derived from it share one `enabled`.** An object has one script of each such family.

## Other differences from Unity

### Timing

* **`LateUpdate` still runs.** An object turned off in its `Update` still runs its own `LateUpdate` that tick.
* **`Spawned` still comes** if you turn off an object, or disable a script, in the tick it was made. A script that disables itself in `EarlySpawned` gets `Enabled` and `Spawned` that tick. In Unity, neither `OnEnable` nor `Start` comes.
* **The scripts on one object** get an event in the order their classes are written, not in their order on the object.

### Pools

`Spawned` waits only if `SetActive(false)` surely runs in the same block as `Instantiate`. Between the two, only write lines that set up the object or add it to a list (`pool.Add(b);`). Those values are part of how the object is made, even if you set them after `SetActive(false)`.

`Spawned` comes as the object is made if you turn it off under an `if`, in another block, or after a line that passes it to a method.

### Parents and children

* **A child destroyed in the tick its parent turns off** gets `Disabled` and `Destroyed` as your code destroys it. The parent gets `Disabled` after. In Unity, the child gets `OnDisable` before the parent's, and `OnDestroy` at the end of the frame.
* **An object made under a parent that is off** (`Instantiate(prefab, parent)`) gets `EarlySpawned` and `Enabled` as it is made, then `Disabled`. `Spawned` waits until it is on. In Unity, it gets nothing until it comes on.
* **A parent changed by your own C** (an `extern` function) doesn't turn the moved object on or off. Change parents in C#.

### Scripts and lists

* **`[View]` methods and plain `Update` follow `enabled`.** Unity's own script turns off or on in the frame that shows the change. These methods stop and go on with it.
* **Plain C# that sets `enabled`** changes it only on this machine, until the match next sets it.
* **A static list a class keeps of itself** holds only the objects that are on. This is true whether it is filled at `Enabled` and `Disabled`, in a plain `OnEnable` and `OnDisable`, or at `EarlySpawned` and `Destroyed`. In Unity, the last kind also holds objects that are off. The list still includes scripts that are disabled.

### Rollback

Whether an object is on is part of the match's state. It is rolled back, saved in snapshots and checked every tick, like any simulated field.

## Next

* [Spawning, owners and finding objects](../simulated-code/spawning.md): make and remove objects in the match.
* [Physics](../world/physics/README.md) and [2D physics](../world/physics-2d/README.md).
* [Timers and waiting](../simulated-code/waiting-and-timers.md): coroutines and `Invoke` in the match.
