---
description: Sync a Rigidbody with PurrNet Lion, so players can push, throw and stand on the same physics objects.
icon: basketball
---

# Network Rigidbody

Network Rigidbody syncs a Rigidbody. One machine decides where the body really is. The others keep simulating it and pull it gently to that place, so a crate you walk into reacts right away. In 2D, use [Network Rigidbody 2D](network-rigidbody-2d.md).

{% embed url="https://youtu.be/cCeHzBMch58" %}

## Add it

1. Add a **Network Rigidbody** next to the Rigidbody (**Add Component > PurrNet > Network Rigidbody**). Don't add a Network Transform too.
2. Leave **Owner Auth** on if the owner controls the body, such as a player's car. Turn it off if the server does. A body nobody owns is always the server's.

## Move it from code

Use it like a Rigidbody. `AddForce`, `AddTorque`, `MovePosition`, `MoveRotation`, `position` and the others have the same names:

```csharp
using PurrNet;
using UnityEngine;

public class Ball : NetworkBehaviour
{
    [SerializeField] private NetworkRigidbody _rb;
    [SerializeField] private float _force = 20f;

    private void FixedUpdate()
    {
        if (!_rb.isController)
            return;

        var input = new Vector3(Input.GetAxisRaw("Horizontal"), 0f,
            Input.GetAxisRaw("Vertical"));
        _rb.AddForce(input * _force);
    }

    // Call it on the server: the force is sent to whoever controls the ball
    public void Explode(Vector3 center)
    {
        var away = (_rb.position - center).normalized;
        _rb.AddForce(away * 10f, ForceMode.Impulse);
    }
}
```

`mass`, `useGravity`, `isKinematic`, `linearDamping` and `angularDamping` are synced when you change them on the Network Rigidbody. Changes on the Rigidbody itself aren't.

## Teleport it

For a respawn or a portal, use `TeleportTo`. It stops the body, and every machine puts it there without sliding:

```csharp
_rb.TeleportTo(spawnPoint.position, spawnPoint.rotation);
```

Any machine can call it, also a client that doesn't control the body. `TeleportLocal` moves the body on this machine only.

## Tune how it follows

The defaults work for most bodies. If one doesn't feel right on other machines, try these first:

| Setting | Default | What it does |
| --- | --- | --- |
| Position Strength | 5 | How hard the body is pulled to where it should be. Higher follows more closely, and feels stiffer. |
| Correction Range | 2 | The distance at which the pull reaches full strength. Higher lets local collisions play out more. |
| Hard Snap Distance | 3 | Further away than this, the body jumps to where it should be. |
| Interpolation Delay | 0.05 | How many seconds behind other machines show the body. Higher hides a bad connection better. |
| Prediction Factor | 0 | At 1, the body is moved ahead to make up for the delay above. Higher predicts further. |

The others are on [Network Rigidbody settings](network-rigidbody/settings.md).

## Stand on a moving platform

If a body is the child of a moving platform, turn on **Use Parent Frame Position Error**. The platform's own movement then doesn't count as an error of the body.

If you don't want to change the parent in the hierarchy, tell the body which object it moves with. Do it on the machine that controls the body:

```csharp
_rb.SetSoftParent(platformIdentity);

// When it gets off
_rb.ClearSoftParent();
```

The platform needs a Network Identity, and a Rigidbody if its speed should carry over.

## Good to know

* **It isn't exact.** Two machines never show the same collision at the same moment. If a competitive game depends on it, see [Physics in multiplayer](../guides/physics-in-multiplayer.md).
* **A resting body sends nothing**, until something moves it again.
* **Forces from another machine.** The server can always add a force to a body it doesn't control. A client can only if your [Network Rules](../systems-and-modules/network-manager/network-rules.md) let clients call ObserversRpcs, so call a [ServerRpc](../systems-and-modules/remote-procedure-call-rpc/README.md) and add the force there. A force sent this way can get lost on a bad connection.

## Next

* [Network Rigidbody settings](network-rigidbody/settings.md): every setting, and your own rules for corrections.
* [Physics in multiplayer](../guides/physics-in-multiplayer.md): choose between this, Input Sync and PurrDiction.
* [Large worlds](large-worlds.md): sync positions when each player's world has its own origin.
