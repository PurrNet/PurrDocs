---
description: Pools with SetActive, what happens to physics, children and scripts, and what differs from Unity.
---

# More about turning objects off

[Turn objects on and off](../turning-objects-off.md) shows the usual ways. This page has pools, the rules for physics and children, and the differences from Unity.

## Make a pool

A pool of objects in the match works as in Unity. As `activeSelf` changes at the end of the tick, mark a shot as taken, so that two requests in one tick don't get the same one:

{% code title="Shot.cs" %}
```csharp
public class Shot : SimulatedIdentity
{
    public bool taken;
    public float left;

    [Simulate]
    void Fly()
    {
        transform.position += transform.forward * (20f * Match.deltaTime);
        left -= Match.deltaTime;
        if (left > 0f) return;
        taken = false;
        gameObject.SetActive(false);    // back in the pool
    }
}
```
{% endcode %}

{% code title="Gun.cs" %}
```csharp
public class Gun : SimulatedIdentity
{
    public Shot shotPrefab;
    public List<Shot> pool = new List<Shot>();

    [On<Events.Spawned>]
    void Fill()
    {
        for (int i = 0; i < 10; i++)
        {
            Shot shot = Instantiate(shotPrefab);
            shot.gameObject.SetActive(false);
            pool.Add(shot);
        }
    }

    [Simulate]
    void Fire()
    {
        if (!Input.GetKeyDown(KeyCode.Mouse0)) return;
        foreach (Shot shot in pool)
        {
            if (shot.taken) continue;
            shot.taken = true;
            shot.left = 2f;
            shot.transform.position = transform.position;
            shot.gameObject.SetActive(true);
            break;
        }
    }
}
```
{% endcode %}

* Each shot gets `EarlySpawned` and `Enabled` when it is spawned, then `Disabled`. Its `Spawned` waits until you first turn it on.
* For `Spawned` to wait, write `SetActive(false)` in the same block as `Instantiate`. Between them, only set up the object or add it to a list.
* A list's own methods and LINQ work on a pool: `pool.ForEach(s => s.gameObject.SetActive(false))`, `pool.Find(s => !s.taken)`.

To reuse balls you placed in the scene, without `SetActive`, see [Reuse projectiles](../projectile-pool.md).

## Physics

| | 3D | 2D |
|---|---|---|
| **Speed when it comes back** | The one it had, or what your code set while it was off | Zero |
| **Exit messages as it turns off** | None | `OnCollisionExit2D` and `OnTriggerExit2D`, for both sides |
| **Enter messages if it comes back touching** | Yes | Yes |

* It comes back where it was. A move from `MovePosition` or `MoveRotation` is forgotten.
* A child with a collider and no `PurrRigidbody` is part of the body above it. Turn the child off, and its collider leaves that body until it's on again.
* With 2D physics, exit and enter messages come a tick later than Unity's.

## Children and parents

* **When the parent turns off**, each child that was on gets `Disabled`, before the parent does. `activeInHierarchy` is false for all of them, and each keeps its `activeSelf`.
* **When the parent turns on**, it gets `Enabled` first, then the children that come back.
* **A child you turn on under a parent that is off** stays off until the parent is on.
* **An object you move under a parent that is off** turns off too, and comes back when you move it out. `SetParent`, `DetachChildren` and `Instantiate` with a parent all follow this.

## Objects and scripts saved off

* An object saved off gets `EarlySpawned`, `Enabled` and `Spawned` when your code first turns it on, and none of them before.
* An object saved off is left out of the match if no code in your game turns objects off or reads `activeSelf`. One that a simulated field points to stays in.
* A script saved disabled stays off until your code enables it. If no line reads or writes `enabled` of that class, it runs anyway, and the build warns you.

## Which objects the match turns off

`SetActive` in simulated code works on your own `gameObject`, on another simulated object's, and on what is in a `GameObject` or `Transform` field, a list or a parameter. The object doesn't need a simulated script.

* **A field that only views turn** holds Unity's object. Each machine turns it on its own. Don't put a simulated object in such a field: it comes back in the next frame.
* **A field that simulated code turns** holds an object of the match, off or on for every player. That includes a UI panel.
* **What only Unity knows** about the object, such as its `Renderer` or `AudioSource`, belongs in a [view](../../simulated-code/views.md).

## Differences from Unity

* **`LateUpdate` still runs** in the tick an object turned off in its `Update`.
* **`Spawned` still comes** if you turn off an object, or disable a script, in the tick it was spawned.
* **The scripts on one object** get events in the order their classes are written, not their order on the object.
* **An object spawned under a parent that is off** gets `EarlySpawned` and `Enabled`, then `Disabled`. In Unity, it gets nothing until it comes on.
* **A child destroyed in the tick its parent turns off** gets `Disabled` and `Destroyed` where your code destroys it. In Unity, `OnDestroy` comes at the end of the frame.
* **A static list a class keeps of itself** holds only the objects that are on, also if you fill it in `EarlySpawned` and `Destroyed`.
* **A class and the classes derived from it share one `enabled`.**
* **A parent changed by your own C** (an `extern` function) doesn't turn the moved object on or off.

## If you get an error

| Error | Fix |
|---|---|
| `PCS0510`: `enabled` or `SetActive` inside a longer expression, such as `enabled ^= true;` | Write it as a separate line. `torch.enabled = !torch.enabled;` works. |
| `PCS0510`: a helper takes any `Component` or `MonoBehaviour` | Take a `GameObject`, a `Transform` or your own class. |
| `PCS0538`: a search gets a variable, as in `FindObjectsOfType<T>(includeOff)` | Write `true` or `FindObjectsInactive.Include`, or two searches under an `if`. |
| `PCS0548`: a simulated method uses the object's `Renderer`, `AudioSource` or `name` | Put that line in a `View`. |
| `obj.activeSelf` fails in a method that takes a `GameObject` | One call passes an object that isn't in the match. The error names that call. |

## Limits

* Code can't turn off objects of another assembly. Put it in the same assembly as their classes.
* `Instantiate` of a prefab saved off spawns an object that stays off until your code turns it on. This isn't tested yet.
