---
icon: cube
description: PurrNet Lion rewinds colliders so the server can check a shot against the positions the shooter saw.
---

# Collider Rollback

When a player shoots at someone, the shot reaches the server a moment later, and the target has moved on. Collider rollback checks the shot against where everyone was when the player fired, so a hit on their screen is a hit on the server.

Use it when the server decides where players are and who gets hit. If players move their own characters without a check, you gain little from it.

{% hint style="info" %}
With PurrDiction, you don't need this page. Use its [lag compensation](../client-side-prediction/lag-compensation.md) instead.
{% endhint %}

## Record the colliders

Add a **Collider Rollback** component to the object that can be hit. By default it records all colliders on it and its children:

<figure><img src="../.gitbook/assets/image (27).png" alt="The Collider Rollback component with its default settings"><figcaption></figcaption></figure>

Or turn that off and pick them yourself, for example only the hitboxes:

<figure><img src="../.gitbook/assets/image (28).png" alt="The Collider Rollback component with a list of colliders"><figcaption></figcaption></figure>

## Check a shot on the server

The player sends the ray and `rollbackTick`, the moment they saw. The server casts the same ray at that moment with `rollbackModule`:

```csharp
public class Gun : NetworkBehaviour
{
    [SerializeField] private Camera cam;

    private void Update()
    {
        if (!isOwner || !Input.GetMouseButtonDown(0)) return;

        var ray = cam.ScreenPointToRay(Input.mousePosition);
        Shoot(rollbackTick, ray);

        // Show the hit right away, without damage
        if (Physics.Raycast(ray, out var hit))
            ShowSparks(hit.point);
    }

    [ServerRpc]
    private void Shoot(double tick, Ray ray)
    {
        if (!rollbackModule.Raycast(tick, ray, out var hit)) return;

        if (hit.collider.TryGetComponent(out Health health))
            health.TakeDamage(10);
    }
}
```

## Other casts

They all take the tick first, and work like the ones in `Physics` and `Physics2D`:

| | 3D | 2D |
|---|---|---|
| Cast | `Raycast`, `SphereCast`, `BoxCast`, `CapsuleCast` | `Raycast`, `CircleCast`, `BoxCast`, `CapsuleCast` |
| Overlap | `SphereOverlap`, `BoxOverlap`, `CapsuleOverlap` | `CircleOverlap`, `BoxOverlap`, `CapsuleOverlap` |
| Check | `CheckSphere`, `CheckBox`, `CheckCapsule` | `CheckCircle`, `CheckBox`, `CheckCapsule` |

`TryGetColliderState` tells you where one collider was.

## Good to know

* **Your colliders don't move.** Lion calculates the hit without moving them, so no physics events fire.
* **Check the shot itself too.** The tick and the ray come from the player. Look at the fire rate, the ammo and where the ray starts.
* **It remembers the last five seconds.** You can change that on the component.
* **Outside a NetworkBehaviour**, you find the tick at `networkManager.tickModule.rollbackTick`.

## Next

* [Remote Procedure Calls](remote-procedure-call-rpc/README.md): send the shot to the server.
* [Network Transform](../plug-n-play-components/network-transform.md): sync where the players are.
