---
description: Spawn a player prefab for everyone who joins your Unity game, and let only its owner move it.
---

# Setting up a player

Give every player who joins a character that only they control. You need a scene with a working [Network Manager](../getting-started/getting-started.md).

## 1. Write the movement script

Every machine has a copy of every player, so your script must check whose copy it is. Inherit from `NetworkBehaviour` and use `isOwner`:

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

        var x = Input.GetAxisRaw("Horizontal");
        var z = Input.GetAxisRaw("Vertical");
        var input = new Vector3(x, 0f, z).normalized;
        transform.position += input * (_speed * Time.deltaTime);
    }
}
```

If your project uses the Input System package, read your own input actions instead of `Input`.

## 2. Set up the prefab

Add these to the root of your player prefab:

1. Your movement script.
2. A [Network Transform](../plug-n-play-components/network-transform.md) with **Owner Auth** on, which is the default. The owner moves the object, and everyone else sees it move.

Then check that the prefab is in your Network Manager's [Network Prefabs](../systems-and-modules/network-manager/network-prefabs.md) list.

## 3. Spawn one for each player

1. Add an empty object to your scene and give it a **Player Spawner** (**Add Component > PurrNet > Player Spawner**).
2. Drag your prefab into **Player Prefab**.
3. If you want, drag some empty objects into **Spawn Points**. The spawner uses them in turn.

Press Play. Your player appears, and you can move it. When someone else joins and has loaded the scene, they get their own.

## Give only the owner a camera

If your prefab has a camera, every copy brings one. A [Network Ownership Toggle](../plug-n-play-components/network-ownership-toggle.md) keeps only yours on:

1. Add it to the prefab.
2. Put the camera's object in its **Game Objects** list, and turn on the toggle beside it.
3. Remove the **Main Camera** from your scene.

Use its **Components** list the same way for scripts that only the owner needs.

## Good to know

* **With Owner Auth, a cheater can move their player anywhere,** because each player's own machine decides where they are. That is fine for a co-op game with friends. If players compete, let the server move them with [SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md) or [PurrDiction](../client-side-prediction/README.md).

## Next

* [Test with friends](test-with-friends/README.md): join with a second player.
* [SyncVar](../systems-and-modules/network-modules/sync-types/syncvar.md): give your player health that everyone sees.
* [Spawning and despawning](../systems-and-modules/network-identity/spawning-and-despawning/README.md): spawn bullets, enemies and other objects.
