---
icon: maximize
---

# Network Transform

Network Transform synchronizes a GameObject's position, rotation, scale, and optional parent. Add it to the object that should move over the network, then choose which peer has authority and which transform properties should be synchronized.

## Settings

| Setting | Effect |
| --- | --- |
| Sync Position | `No`, `Local`, or `World`. Local positions are relative to the active parent; world positions use world space. |
| Sync Rotation | `No`, `Local`, or `World`, with the same space rules as position. |
| Sync Scale | Synchronizes `localScale`. |
| Sync Parent | Synchronizes `SetParent` changes when the new parent has a Network Identity. |
| Force Sleep Rigidbody | Forces an attached non-controller Rigidbody to sleep so physics does not fight received transform updates. |
| Interpolate Settings | Chooses whether received position, rotation, and scale values are smoothed. |
| Min Buffer Size | Minimum number of ticks retained for interpolation. |
| Max Buffer Size | Maximum number of ticks retained for interpolation. A larger range absorbs more jitter but can add visual delay. |
| Character Controller Patch | Coordinates a 3D Character Controller while applying received transforms. On the current `dev` branch it preserves trigger contacts; older versions toggle the controller and can repeat callbacks. |
| Owner Auth | When enabled, the owning client controls the transform. When disabled, the server controls it. |
| Interpolation Timing | Applies interpolation during the selected Unity update phase. Match this to the system that reads or moves the transform. |
| Adaptive Sync | Reduces the send rate while motion can be reconstructed accurately. See [Adaptive sync](network-transform/adaptive-sync.md). |

<figure><img src="../.gitbook/assets/image (4) (1) (1).png" alt="Network Transform inspector"><figcaption><p>The Network Transform component</p></figcaption></figure>

## Character Controller observers

Run your movement/input script on the controlling peer. Other peers should display the received pose through Network Transform; a second script calling `CharacterController.Move` there can fight those updates. Choose authority using your game's ownership/controller rules, including server-controlled characters.

On the current PurrNet `dev` branch, the Character Controller Patch applies movement through the active controller without disabling and re-enabling it. An unchanged pose does not rebuild contacts, so staying inside one trigger does not repeatedly produce `OnTriggerEnter`. The received pose remains authoritative when local geometry or `Min Move Distance` prevents the controller from reaching it. The patch preserves the controller's enabled state and its movement/collision settings.

Movement applied to an observer can still produce local Unity collision/trigger callbacks. Gate gameplay effects to the peer responsible for them. Shape changes, removal, and actual exits/re-entries can legitimately change contacts.

For versions where the patch toggles the controller, repeated trigger entry is a known limitation of that patch. A workaround is to disable the Character Controller on observers and use an ordinary collider for the interactions those observers need. Follow Unity's collider/Rigidbody requirements for that setup; do not add a Rigidbody to an active Character Controller. Keep Network Transform and its interpolation enabled, and check that no observer movement script still writes the transform. The controller/collider choice does not require removing network interpolation.

## Position transforms (floating origin / large worlds)

By default, an unparented Network Transform sends its raw Unity position. If each peer shifts its own world origin, that position means something different on every peer: a player who is far away but close to their own origin shows up near `0, 0, 0` for everyone else.

A **position transform** fixes this. It converts this peer's Unity position to a shared absolute position (a `double3`) before sending, and back to the receiving peer's Unity position when applying it. Only positions are converted. With Sync Position set to `Local`, a parented object keeps sending its parent-relative position, which doesn't depend on the origin.

Implement `INetworkTransformPositionTransform`. This example goes on the same GameObject as the Network Transform and registers itself in `Awake`:

```csharp
using PurrNet;
using Unity.Mathematics;
using UnityEngine;

[RequireComponent(typeof(NetworkTransform))]
public class NetworkTransformOriginShift : MonoBehaviour, INetworkTransformPositionTransform
{
    private void Awake()
    {
        GetComponent<NetworkTransform>().SetPositionTransform(this);
    }

    // This peer's Unity position -> shared absolute position.
    public double3 ToAbsolute(NetworkTransform self, Vector3 localWorldPos)
    {
        var origin = WorldOrigin.Current; // your peer's double3 origin offset
        return new double3(localWorldPos.x, localWorldPos.y, localWorldPos.z) + origin;
    }

    // Shared absolute position -> this peer's Unity position.
    // Must be the exact inverse of ToAbsolute for the current origin.
    public Vector3 ToLocal(NetworkTransform self, double3 absolutePosition)
    {
        var local = absolutePosition - WorldOrigin.Current;
        return new Vector3((float)local.x, (float)local.y, (float)local.z);
    }
}
```

The position transform is chosen when the object spawns, first match wins:

1. The one set with `networkTransform.SetPositionTransform(transform)`. Call it before the object spawns, like the example does.
2. A component implementing `INetworkTransformPositionTransform` on the same GameObject, even if it doesn't register itself. Not in every version, see below.
3. The static `NetworkTransform.defaultPositionTransform`, used by every Network Transform without one of the above. Set it once at startup.

{% hint style="info" %}
Position transforms need PurrNet 1.20.0 or newer (the first beta with them is 1.20.0-beta.171).

PurrNet 1.27.0-beta.2 and older don't look for a component on the same GameObject (step 2). On 1.27.0-beta.2 and older, a component that doesn't register itself is ignored: the object uses `defaultPositionTransform`, or sends its raw Unity position if that isn't set. The example above registers itself, so it works there too.
{% endhint %}

{% hint style="warning" %}
Every peer needs a position transform for the same objects, and they must all agree on the absolute position. When you shift the origin, update the offset and move your objects in the same frame.

Keep `Position` enabled in **Interpolate Settings** on these objects. Without it, an observer that shifts its origin puts the object back at its old Unity position until the next position update arrives.

Network Rigidbody uses its own interface, see [its position transforms](network-rigidbody.md#position-transforms-origin-shifted-large-worlds).
{% endhint %}

## Delivery and packet loss

Regular transform updates are batched and sent over an unreliable channel to avoid reliable-channel backlog during continuous movement. Current state is delta-compressed against receiver-acknowledged baselines. If a packet is lost, a later update can recover from an acknowledged state instead of permanently applying a delta to the wrong baseline.

PurrNet sends authoritative full-state updates when needed, such as when an observer is added, control changes, or you call `ForceSync`. In normal use, you do not need to manually resend transforms after packet loss.

`ForceSync` sends the latest complete state and bypasses the normal compression optimizations:

```csharp
// Send a full state to every observer.
networkTransform.ForceSync();

// Send a full state to one player.
networkTransform.ForceSync(targetPlayer);
```

Use it for exceptional state changes or recovery logic, not every frame.

{% hint style="info" %}
Network Transform keeps its regular updates below the transport MTU. The Network Manager's unreliable fragmentation setting mainly matters to other oversized PurrNet messages; transform batching is already MTU-aware.
{% endhint %}
