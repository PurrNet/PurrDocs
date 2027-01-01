---
description: Sync a Rigidbody2D with PurrNet Lion, so players can push and throw the same 2D physics objects.
icon: circle-dot
---

# Network Rigidbody 2D

Network Rigidbody 2D syncs a `Rigidbody2D`. It works like [Network Rigidbody](network-rigidbody.md) and has the same settings, so this page only has the code and what is different.

## Move it from code

Add a **Network Rigidbody 2D** next to the Rigidbody2D, and use it like a Rigidbody2D:

```csharp
using PurrNet;
using UnityEngine;

public class Platformer : NetworkBehaviour
{
    [SerializeField] private NetworkRigidbody2D _rb;
    [SerializeField] private float _moveForce = 20f;
    [SerializeField] private float _jumpForce = 8f;
    private bool _jump;

    private void Update()
    {
        if (_rb.isController && Input.GetButtonDown("Jump"))
            _jump = true;
    }

    private void FixedUpdate()
    {
        if (!_rb.isController)
            return;

        var move = Input.GetAxisRaw("Horizontal");
        _rb.AddForce(Vector2.right * (move * _moveForce));

        if (_jump)
            _rb.AddForce(Vector2.up * _jumpForce, ForceMode2D.Impulse);
        _jump = false;
    }
}
```

`mass`, `gravityScale`, `bodyType`, `linearDamping` and `angularDamping` are synced when you change them on the Network Rigidbody 2D. Changes on the Rigidbody2D itself aren't:

```csharp
_rb.gravityScale = 0f;
_rb.bodyType = RigidbodyType2D.Kinematic;
```

## Teleport it

The rotation is one angle, in degrees:

```csharp
_rb.TeleportTo(spawnPoint.position, spawnPoint.eulerAngles.z);
```

## Good to know

* **Static bodies.** A body you set to `Static` is `Kinematic` on the other machines.
* **Characters.** With **Freeze Rotation** on the Rigidbody2D, the rotation follows exactly instead of with forces. That is what **Rotation Correction** set to **Auto** does.

## Next

* [Network Rigidbody](network-rigidbody.md): how it follows, moving platforms, and what to tune first.
* [Network Rigidbody settings](network-rigidbody/settings.md): every setting, and your own rules for corrections.
* [Physics in multiplayer](../guides/physics-in-multiplayer.md): choose between this, Input Sync and PurrDiction.
