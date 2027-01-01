---
description: Show or hide a child, turn an object off for every player with SetActive, and turn off one script with enabled.
---

# Turn objects on and off

`SetActive` and `enabled` work in simulated code much as they do in Unity, and turn things off for every player. For something you only show, such as a pose or a lamp, call `SetActive` in a view.

## Show or hide a child

Keep a simulated field that says what to show, and call `SetActive` in a `[View]` method:

```csharp
public class Racket : SimulatedIdentity
{
    public GameObject racketUp;      // two children of the prefab
    public GameObject racketDown;
    public bool raised;

    [Simulate]
    void Swing()
    {
        if (Input.GetKeyDown(KeyCode.Mouse0)) raised = !raised;
    }

    [View]
    void ShowPose()
    {
        racketUp.SetActive(raised);
        racketDown.SetActive(!raised);
    }
}
```

The view runs every frame on each machine, so a player who joins later sees the right pose too.

A view only hides the child. If the child has a collider, that collider still touches things, and the build warns you. Turn such a child off in simulated code, as below.

## Turn an object off for everyone

Call `SetActive` in a `[Simulate]`, `[On<T>]` or `[Command]` method:

```csharp
public class Lamp : SimulatedIdentity
{
    public Lamp partner;
    public int ticks;

    [Simulate]
    void Blink()
    {
        ticks += 1;
        if (ticks == 30) gameObject.SetActive(false);
        if (ticks == 60) partner.gameObject.SetActive(true);
    }
}
```

While an object is off:

* It isn't drawn, and it leaves the physics with its colliders.
* Its `[Simulate]` and `[View]` methods don't run, and neither do those of its children.
* It keeps every value, and other scripts can still use its fields and methods.
* Events and commands sent to it still run.

{% hint style="info" %}
**The change happens at the end of the tick.** Until then, `activeSelf` still reads the old value. In Unity, it changes instantly.
{% endhint %}

## Run code when an object turns on or off

| Event | Like Unity's |
|---|---|
| `Events.EarlySpawned` | `Awake` |
| `Events.Enabled` | `OnEnable` |
| `Events.Spawned` | `Start` |
| `Events.Disabled` | `OnDisable` |
| `Events.Destroyed` | `OnDestroy` |

```csharp
public class Torch : SimulatedIdentity
{
    public int flickers;

    [On<Events.Enabled>] void Light() => StartCoroutine(Flicker());

    IEnumerator Flicker()
    {
        while (true)
        {
            flickers += 1;
            yield return new WaitForSeconds(0.5f);
        }
    }
}
```

Coroutines stop when the object turns off, as in Unity. A call set up with `Invoke` still runs.

## Turn off one script

`enabled` turns off one script and leaves the rest of its object on:

```csharp
public class Switch : SimulatedIdentity
{
    public Lamp lamp;

    [Simulate]
    void Flip()
    {
        if (Input.GetKeyDown(KeyCode.E)) lamp.enabled = !lamp.enabled;
    }
}
```

Its `[Simulate]` and `[View]` methods stop. Its coroutines, `Invoke` calls, events and commands go on.

## Good to know

* **Children turn off with their parent**, and come back with it, except those you turned off yourself.
* **An object you save off starts off.** It comes on when your code turns it on.
* **Searches leave out objects that are off.** `FindObjectsOfType<T>(true)` finds them too.
* **`SetActive` in plain C# only changes that machine**, until the match next updates the object. The build warns you (`PCS0944`).
* **A UI panel that one player should see** belongs in a view: `View(() => gameOver.SetActive(true));`. Without the `View`, it turns on for every player.

## Next

* [More about turning objects off](turning-objects-off/details.md): pools, physics, parents, and what differs from Unity.
* [Show the match on screen](../simulated-code/views.md): play sounds, sparks and the score for each player.
* [Coroutines](coroutines.md): everything you can yield, stop and start.
