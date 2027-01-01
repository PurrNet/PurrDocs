---
description: What you can yield, start and stop in a coroutine of a simulated script in Unity, also on another object.
---

# Coroutines

A coroutine in a simulated script works as in any Unity script. It waits in the match's time, so every machine continues on the same tick. [Timers and waiting](../simulated-code/waiting-and-timers.md) has the first examples.

## What you can yield

| Write | It waits for |
|---|---|
| `yield return null` | One tick |
| `yield return new WaitForFixedUpdate()` | The next physics step |
| `yield return new WaitForSeconds(1)` | Seconds, and at least one tick |
| `yield return new WaitForSecondsRealtime(1)` | Seconds, also during a pause |
| `yield return new WaitUntil(() => ready)` | A condition. `WaitWhile` is the opposite |
| `yield return Reload();` | Another coroutine, inside this one |
| `yield return other.Flash();` | Another object's coroutine, inside this one |
| `yield return routine;` | A coroutine you started before |

`WaitForEndOfFrame` gives an error, because the match has no frames.

You can keep a wait and use it again: `readonly WaitForSeconds beat = new WaitForSeconds(0.5f);`.

## Stop a coroutine

| Write | It stops |
|---|---|
| `StopCoroutine(routine)` | The one that `StartCoroutine` returned |
| `StopCoroutine(nameof(Flash))` | Every `Flash` you started by its name |
| `StopAllCoroutines()` | Every coroutine of this script |
| `other.StopCoroutine(routine)`, `other.StopAllCoroutines()` | The same on another object |
| `CancelInvoke()`, `CancelInvoke(nameof(Ring))` | Calls from `Invoke` and `InvokeRepeating`, and no coroutine |

* If you stop a coroutine that waits for one inside it, both stop.
* A coroutine you started with `StartCoroutine` goes on when the one that started it is stopped.
* A coroutine that waits for a stopped one waits forever, as in Unity.

## Start one on another object

```csharp
using PurrNet;

public class Striker : SimulatedIdentity
{
    public Target target;

    [Command]
    public void Strike([Sender] PlayerID sender = default)
    {
        if (target == null) return;
        target.StartCoroutine(target.Flash());
    }
}
```

The coroutine belongs to the target. It goes on if the striker is destroyed, and ends with the target.

## Start one by its name

`StartCoroutine(nameof(Flash))` works, and so does `StartCoroutine(nameof(Blink), 2f)` with one value. The name has to be written in the line.

## Good to know

* **The first part runs right away,** up to the first `yield`. The rest runs after the tick's `[Simulate]` methods.
* **An event can start a coroutine.** Return `IEnumerator` from an `[On<T>]` method.
* **A method that starts a coroutine runs on one thread.** If hundreds of objects start one in the same tick, send them an event and make the coroutine their `[On<T>]` method. The hint PCS0915 shows you where.
* **Don't search before the first wait.** A coroutine that starts with `FindObjectsOfType` slows down the method that starts it. Put a `yield return null;` first.

## If you get an error

| You wrote | Write instead |
|---|---|
| `StartCoroutine(other.Flash())` | `other.StartCoroutine(other.Flash())` |
| `other.StartCoroutine(nameof(Flash))` | `other.StartCoroutine(other.Flash())` |
| `StartCoroutine(hurt ? "Flash" : "Blink")` | One `StartCoroutine` for each name |
| `StartCoroutine(nameof(Flash))` where a derived class overrides `Flash` | `StartCoroutine(Flash())` |
| `StopCoroutine(nameof(Flash))` for one you started with `StartCoroutine(Flash())` | Keep what `StartCoroutine` returned, and stop that |
| A start or stop by name of a base class's coroutine | Do it in a method of the base class |
| `StopAllCoroutines()` where a base or a derived class has coroutines too | Stop each one you kept |

## Next

* [Timers and waiting](../simulated-code/waiting-and-timers.md): a first example, and `async` methods.
* [Turn objects on and off](turning-objects-off.md): what happens to coroutines on an object that is off.
* [Pause, slow motion and the match clock](../simulated-code/time-scale.md): what a pause does to a wait.
