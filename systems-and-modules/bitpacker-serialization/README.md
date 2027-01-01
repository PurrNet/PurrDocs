---
description: What PurrNet Lion can send over the network, and how to make it smaller.
icon: box-open-full
---

# BitPacker

The BitPacker turns your data into bits before it's sent, and back when it arrives. RPCs, SyncVars and broadcasts all use it for you. You only need these pages for special types, or to send less.

## What you can send

| Kind | Types |
|---|---|
| Values | Numbers, `bool`, `string`, enums, and nullable ones such as `int?` |
| Unity | `Vector2` and `Vector3`, `Quaternion`, `Color`, `Bounds`, `Ray`, `Pose`, `LayerMask` and more |
| Collections | Arrays, `List`, `Dictionary`, `HashSet`, `Queue` and `Stack` |
| Networked objects | `NetworkIdentity` and scripts that inherit from it, and `PlayerID` |
| Assets | Any asset that is in your [Network Assets](../network-manager/network-assets.md) |
| Your own | [Structs and classes](networking-custom-classes-structs-and-types.md) made of these |

## Send less

These types hold the same kind of value in fewer bits. They convert by themselves, so you only change the type of the parameter or the field:

| Instead of | Use | Good for |
|---|---|---|
| `int` | `PackedInt` | Numbers that are usually small. There is one for each number type |
| `float` | `CompressedFloat` | Values in steps of 0.001 |
| `float` | `Half` | Values that don't have to be exact. Always 16 bits |
| `float` from -1 to 1 | `NormalizedFloat` | Directions and joystick input |
| `Vector3` | `HalfVector3` | Speeds and offsets. Positions far from the center get too coarse |
| `Quaternion` | `PackedQuaternion` | Rotations |

```csharp
[ServerRpc]
private void Aim(HalfVector3 direction, PackedInt weapon)
{
    transform.forward = direction;
}
```

## Next

* [Send your own types](networking-custom-classes-structs-and-types.md): structs, classes and types from other packages.
* [Delta packing](delta-packers.md): send only what changed.
* [Async serialization](async-serialization-packing.md): load something before a method runs.
