---
description: Look up Inspector listeners, the order of calls, what a subscribed method or a lambda can do, and the errors about C# events in Unity.
---

# More about C# events

What to look up once [C# events, UnityEvents and delegates](../csharp-events.md) work in your game.

## Subscribe and raise

| To | Write |
|---|---|
| Subscribe your own method | `enemy.Died += Count;` |
| Subscribe another simulated object's method | `enemy.Died += spawner.Respawn;` |
| Subscribe a static method, or to a static event | `Enemy.AnyDied += Record;` |
| Raise the event | `Died?.Invoke(x)`, `Died.Invoke(x)` or `Died(x)` |
| Ask whether anything is subscribed | `Died != null` |
| Remove every subscription, in the event's own script | `Died = null;` |

* Methods are called in the order you subscribed them. A method you subscribe twice is called twice, and `-=` removes the last one.
* A method you add during a raise is called from the next raise on. One you remove during a raise is still called in that raise.
* The lines after the raise see what the methods changed.

## Stop listening while an object is off

```csharp
[On<Events.Enabled>] void OnEnabled()   { bell.Rang += Count; }
[On<Events.Disabled>] void OnDisabled() { bell.Rang -= Count; }
```

See [Turn objects on and off](../turning-objects-off.md).

## What a subscribed method can do

It can change its own script's fields, move its own `transform`, use its object's other components and its own `PurrRigidbody`, call methods and raise other events.

These give an error at the `+=` (PCS0581):

| It can't | Do this instead |
|---|---|
| Start a coroutine | Send its object an event, `Send(new DiedHeard())`, and start the coroutine in the `[On<DiedHeard>]` method |
| Loop over `FindAll`, read a player's input, or ask the physics | Do that in a `[Simulate]` method, and keep the result in a field |
| Change the object it gets: `dead.hp = 0;` | Call a method of that object: `dead.Hit(3);` |
| Use Unity's own objects, such as an `AudioSource` | Subscribe it in an unmarked method such as `Start` |
| Take other parameters than the event has | Match the event's parameters |

## UnityEvents

* `RemoveListener` removes every subscription of that method, as in Unity. `-=` on a C# event removes only the last one.
* `RemoveAllListeners()` removes what your simulated code added. Inspector listeners and those of plain scripts stay.
* `onDeath = new UnityEvent();` removes the Inspector's listeners too.
* `onDeath != null` is always true, because Unity creates every `UnityEvent` it saves.
* You get an error for a removal that can't remove anything, such as `RemoveListener` of a method your simulated code never adds. Remove a plain script's listener in that plain script.

## Inspector listeners

Inspector listeners run first, then those from code. The method has to:

* be on a simulated script in the same assembly
* return nothing
* take no parameter, the event's own values, one `int`, `float`, `string` or `bool` you type, or one object you set

Each object has its own listeners, also when a prefab's instance changes one. A listener on one of Unity's own objects or on a plain script works too. Unity calls that one on each machine once the tick is done.

**`PurrListeners.g.cs`** lists each pair, such as `Health.onDeath -> GameManager.GameOver void`. If it doesn't match your scenes and prefabs, a batch build stops and names the pair. Open the project in the editor to write the file again.

**A method you haven't connected yet** gets the hint PCS0937. If only a Button or plain C# calls it, make it a `[Command]`.

These listeners give a warning at the object, and the match doesn't call them:

| The listener | What to do |
|---|---|
| A `[Command]` method | Remove `[Command]`. Every machine would send it |
| A `[Simulate]`, `[On<T>]` or `[View]` method | Connect a plain method, and call it from there |
| A missing object or method | Set it again in the Inspector |
| An object that the prefab's instance removed | Restore the object, or remove the listener |
| A simulated script in another assembly | Move the script, or send an event that the other assembly listens to |
| A method of the script's base class | Not supported. Add a method to the script itself |

A `static` `UnityEvent` field isn't supported either.

## What a lambda can keep

A lambda can use its script's fields and methods, its own parameters, and locals of the method around it. Such a local has to be a type that [a field can hold](../../simulated-code/simulated-scripts/field-types.md).

A local that changes later gives an error (PCS0580). A `for` loop's counter counts as one, and a `foreach` variable doesn't. Copy the value first:

```csharp
int levelNow = level;
enemy.Died += _ => Reward(levelNow);
```

## `Action` and `Func` fields

* Calling an empty one does nothing. An empty `Func` returns `0`, `false` or its type's default.
* If you add to the field with `+=`, it is a list like an event. `onRing = Count;` leaves only `Count`, and `= null` empties it.
* The field starts empty, as Unity doesn't save delegates.
* A field of your own data class works too, such as an upgrade's `Action<Hero> apply`.

## If you get an error

| Code | Cause | Fix |
|---|---|---|
| PCS0540 | The class that raises the event isn't `partial` | Add `partial` |
| PCS0506 | Plain C# raises the event, so your simulated methods wouldn't run | Raise it in a `[Command]` |
| PCS0580 | A lambda takes a local that changes later | Copy the value, or use a field |
| PCS0580 | `+=` of a local that holds an `Action` | Subscribe a method or a lambda |
| PCS0580 | `Died = OnDied;` | Use `+=`, or `= null` to clear it |
| PCS0580 | A subscription through a loop's variable or `Previous()` | Subscribe through a field that references the object |
| PCS0580, PCS0581 | `+=` or a raise in a `[View]` or `[On<T>, Local]` method | Do it in a `[Simulate]`, `[On<T>]` or `[Command]` method |
| PCS0581 | The event's methods return a value: `event Func<int>` | Have them set a value that the raiser reads |
| PCS0582 | A method raises the event it is subscribed to, and never stops | Raise it again only under a test, such as `if (chain < 3)` |
| PCS0583 | A static field holds code | Keep it in a field of a simulated script |
| PCS0583 | A method of .NET or Unity: `scale = Math.Abs;` | Use a lambda: `value => Math.Abs(value)` |
| PCS0583 | Code in a list or an array | Keep an enum, and pick the method with a `switch` |
| PCS0583 | A local function | Use a method of the script or a lambda |
| PCS0583 | `onDone == other` | Compare each with `null`, or compare what they are for |
| PCS0583 | `scale?.Invoke(2) ?? 0` | `scale != null ? scale(2) : 0` |
| PCS0583 | A list handed on: `Later(onRing)` | `Later(() => onRing?.Invoke())` |

## Speed

A method that raises an event runs on one thread if the subscribed methods change their objects. The hint PCS0936 names the event. When many objects raise it in a tick, have the method send its object an event with `Send`, and change the fields in the `[On<T>]` method. That runs at the end of the tick, on every thread.
