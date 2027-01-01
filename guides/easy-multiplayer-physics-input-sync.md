---
description: Build a player that pushes others around with Unity physics. Clients send input with SyncInput, and the server runs the physics.
---

# Easy Multiplayer Physics (input sync)

Players send their input, and the server runs the physics for everyone. Players can push each other and always agree on the result. The price is a short delay, because your input travels to the server first. To compare it with other ways, see [Physics in Multiplayer](physics-in-multiplayer.md).

{% embed url="https://youtu.be/Nvc8CaAEJis" %}

The video sends the input with an RPC. The code below does the same with [SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md), which sends only what changed.

## Set up the prefab

Your player needs a Rigidbody, a collider, and a [Network Transform](../plug-n-play-components/network-transform.md) with **Owner Auth** off. The server then moves the player, and everyone sees the result.

## The player script

```csharp
using PurrNet;
using UnityEngine;

public class PlayerPhysicsMovement : NetworkBehaviour
{
    [SerializeField] private Rigidbody _rigidbody;
    [SerializeField] private float _moveForce = 10f;
    [SerializeField] private float _jumpForce = 10f;
    [SerializeField] private float _bounceForce = 10f;

    private SyncInput<Vector2> _move = new();
    private SyncInput<bool> _jump = new();
    private bool _willJump;

    private void Awake()
    {
        _jump.onChanged += OnJump;                // Runs on the server
        _jump.onSentData += () => _willJump = false;
    }

    protected override void OnSpawned()
    {
        // Only the server runs physics
        _rigidbody.isKinematic = !isServer;
    }

    private void Update()
    {
        if (!isOwner)
            return;

        var x = Input.GetAxis("Horizontal");
        var z = Input.GetAxis("Vertical");
        _move.value = new Vector2(x, z);

        // Stays true until it has been sent, so no jump gets lost
        _willJump |= Input.GetKeyDown(KeyCode.Space);
        _jump.value = _willJump;
    }

    private void FixedUpdate()
    {
        if (!isServer)
            return;

        // Never trust the size of the input a player sends
        var move = Vector2.ClampMagnitude(_move.value, 1f);
        _rigidbody.AddForce(new Vector3(move.x, 0f, move.y) * _moveForce);
    }

    private void OnJump(bool pressed)
    {
        // Check here that the player stands on the ground
        if (pressed)
            _rigidbody.AddForce(Vector3.up * _jumpForce, ForceMode.Impulse);
    }

    private void OnCollisionEnter(Collision other)
    {
        if (!isServer)
            return;

        if (!other.gameObject.TryGetComponent(out PlayerPhysicsMovement _))
            return;

        var away = transform.position - other.transform.position;
        away = away.normalized * _bounceForce;
        _rigidbody.AddForce(away, ForceMode.Impulse);
    }
}
```

Code that runs only on the server is ordinary single-player code: `OnCollisionEnter` pushes the player as it would offline.

## Good to know

* **Hide the delay.** Play a local animation or sound as soon as the player presses a key, while the server does the real move.
* **The host has no delay.** To make it fair, set [`simulatedHostPing`](../systems-and-modules/network-modules/sync-types/syncinput.md) on your inputs.
* **If players never touch each other,** you don't need this. Let each player run their own physics, as in [Setting up a player](setting-up-a-player.md).

## Next

* [SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md): everything it can do.
* [PurrDiction](../client-side-prediction/README.md): the same with no input delay.
