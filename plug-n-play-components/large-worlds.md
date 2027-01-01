---
description: Sync positions with PurrNet Lion in a large world, where each player moves their own world origin.
---

# Large worlds

In a very large world, many games keep the player near `0, 0, 0` and move the world instead (a floating origin). Each player's machine then has its own origin, and a position from one machine means something else on another. Players who are far apart would appear next to each other.

A **position transform** fixes this. It turns the Unity position into one that all machines share, a `double3`, before it is sent, and back when it arrives.

## Write a position transform

One component can serve [Network Transform](network-transform.md) and [Network Rigidbody](network-rigidbody.md), in 3D and 2D. `WorldOrigin.Current` stands for your own code that knows how far this machine has moved its origin:

```csharp
using PurrNet;
using Unity.Mathematics;
using UnityEngine;

public class FloatingOrigin : MonoBehaviour,
    INetworkTransformPositionTransform, INetworkRigidbodyPositionTransform
{
    private void Awake()
    {
        NetworkTransform.defaultPositionTransform = this;
        NetworkRigidbodyBase.defaultPositionTransform = this;
    }

    public double3 ToAbsolute(NetworkTransform self, Vector3 position)
        => ToAbsolute(position);

    public double3 ToAbsolute(NetworkRigidbodyBase self, Vector3 position)
        => ToAbsolute(position);

    public Vector3 ToLocal(NetworkTransform self, double3 position)
        => ToLocal(position);

    public Vector3 ToLocal(NetworkRigidbodyBase self, double3 position)
        => ToLocal(position);

    // This machine's Unity position -> the shared position
    private static double3 ToAbsolute(Vector3 p)
        => new double3(p.x, p.y, p.z) + WorldOrigin.Current;

    // The shared position -> this machine's Unity position
    private static Vector3 ToLocal(double3 position)
    {
        var local = position - WorldOrigin.Current;
        return new Vector3((float)local.x, (float)local.y, (float)local.z);
    }
}
```

Put it on an object in your first scene that is never destroyed. It has to be there before anything spawns.

## Use another one for one object

Call `SetPositionTransform` on the Network Transform or Network Rigidbody before the object spawns, for example in `Awake`:

```csharp
GetComponent<NetworkTransform>().SetPositionTransform(myTransform);
```

A Network Rigidbody also uses a component with `INetworkRigidbodyPositionTransform` on its own object. A Network Transform doesn't look for one.

## Good to know

* **Every machine needs it**, for the same objects, and `ToLocal` has to undo exactly what `ToAbsolute` does.
* **Moving the origin.** Change your offset and move your objects in the same frame.
* **Keep Position in Interpolate Settings** on a Network Transform. Without it, an object jumps to its old place when you move the origin, until the next update arrives.
* **Objects with a parent** keep sending their position relative to the parent, unless you sync them in world space. Rotation and velocity are the same on every machine and aren't changed.
* **Pooled Network Rigidbodies** lose what you set with `SetPositionTransform` when they despawn. Set it again, or use the default.
