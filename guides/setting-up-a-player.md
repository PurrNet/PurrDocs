---
description: Spawn a Unity player prefab for each connection and enable input only for its owner.
---

# Setting up a player

This guide gives every player who joins a character of their own, which only they control. You need a scene with a working [Network Manager](../getting-started/getting-started.md).

## Make the player prefab

1. Make your player object in the scene, for example a capsule.
2. On its root, add a **[Network Transform](../plug-n-play-components/network-transform.md)** and check that **Owner Auth** is on. The player who owns the object then moves it, and everyone else sees it move.
3. Add your movement script to the root (see below).
4. Drag the object into your project to make it a prefab, then delete it from the scene.
5. Check that the prefab is in the [Network Prefabs](../systems-and-modules/network-manager/network-prefabs.md) list your Network Manager uses.

## Move only your own player

Every machine has a copy of every player, so your script has to check whose copy it is. Derive it from `NetworkBehaviour` and use `isOwner`:

```csharp
using PurrNet;
using UnityEngine;

public class PlayerMovement : NetworkBehaviour
{
    [SerializeField] private float _speed = 5f;

    private void Update()
    {
        // Another player's copy: Network Transform moves it
        if (!isOwner)
            return;

        var input = new Vector3(Input.GetAxisRaw("Horizontal"), 0f, Input.GetAxisRaw("Vertical"));
        transform.position += input.normalized * (_speed * Time.deltaTime);
    }
}
```

The example reads Unity's `Input` class. If your project uses only the Input System package, read your own input actions there instead.

## Turn on the camera for its owner

If the prefab has a camera, every copy brings one. Add a **[Network Ownership Toggle](../plug-n-play-components/network-ownership-toggle.md)** to the prefab and put the camera's GameObject in its **Game Objects** list, with the toggle on the right turned on. The camera is then active only for the player who owns it. Add other objects the same way, and scripts to its **Components** list. Then remove the scene's own **Main Camera**, or two cameras draw at once.

## Spawn one for each player

1. In your scene, add an empty object and give it the **Player Spawner** component (**Add Component > PurrNet > Player Spawner**).
2. Drag your prefab into **Player Prefab**.
3. Optional: add empty objects where players should appear and drag them into **Spawn Points**. The spawner uses them in turn.

When a player has loaded the scene, the server spawns the prefab and makes that player its owner.

Press Play. Your player appears, and you can move it. Next, [test with a second player](test-with-friends/README.md).

## Before you release

With **Owner Auth**, each player's own machine decides where they are, so a modified game can move its player anywhere. That is fine for a co-op game with friends. If players compete, let the server move them: send input with [SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md), or use [PurrDiction](../client-side-prediction/README.md) for movement that also responds at once.
