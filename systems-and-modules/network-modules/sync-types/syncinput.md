---
description: Send a player's input to the server with a SyncInput and let the server move the characters, for physics games without prediction.
---

# SyncInput

A SyncInput sends a player's input to the server, and the server moves their character. Everything happens in one place, so players can push and bump into each other with ordinary physics. Players see their own movement after their ping. Games such as Gang Beasts, Human: Fall Flat and Stick Fight work this way.

If that delay is too long for your game, use [client-side prediction](../../../client-side-prediction/README.md).

## Move a character

The object needs a `Rigidbody`, a collider and a `NetworkTransform` with **Owner Auth** off:

```csharp
public class PlayerMovement : NetworkBehaviour
{
    [SerializeField] private Rigidbody body;
    [SerializeField] private float moveForce = 20f;
    [SerializeField] private float jumpForce = 5f;

    private SyncInput<Vector2> move = new();
    private SyncInput<bool> jump = new();

    protected override void OnSpawned()
    {
        jump.onChanged += OnJump;
    }

    // The owner reads the keys
    private void Update()
    {
        if (!isOwner) return;

        move.value = new Vector2(
            Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical"));
        jump.value = Input.GetKey(KeyCode.Space);
    }

    // The server moves the character
    private void FixedUpdate()
    {
        if (!isServer) return;

        var direction = new Vector3(move.value.x, 0, move.value.y);
        body.AddForce(direction.normalized * moveForce);
    }

    // Runs on the server when the key goes down or up
    private void OnJump(bool pressed)
    {
        if (pressed)
            body.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
    }
}
```

You can set `value` every frame. It's only sent when it changes.

## Give the host the same delay

A host has no ping, which can be an advantage. `hostPing` delays the host's input by that many milliseconds:

```csharp
private SyncInput<bool> fire = new(hostPing: 60f);
```

You can change it later on the server with `fire.simulatedHostPing`, for example to the average ping of the other players.

## Good to know

* **Only the server can use the value.** Other players don't get it, and `onChanged` runs only on the server.
* **The type** has to be a struct without references that implements `IEquatable<T>`. `bool`, `float`, `Vector2` and your own structs work, `string` and classes don't.
* **Very short key presses can get lost** if the key is up again before the next network tick. Keep the value `true` until `onSentData` runs, which happens on the owner after each send.

## Next

* [Client-side prediction](../../../client-side-prediction/README.md): the player sees their own movement right away.
* [Ownership](../../network-identity/ownership.md): who controls an object.
* [Sync Types](README.md): all of them, and what they share.
