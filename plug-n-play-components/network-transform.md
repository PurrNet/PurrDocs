---
description: Sync an object's position, rotation, scale and parent with PurrNet Lion's Network Transform.
icon: maximize
---

# Network Transform

Network Transform syncs an object's position, rotation, scale and parent. Use it for everything that moves, except for bodies that players push around: those need a [Network Rigidbody](network-rigidbody.md).

## Add it

1. Add a **Network Transform** to the object that moves (**Add Component > PurrNet > Network Transform**).
2. Leave **Owner Auth** on if the owner moves the object, such as a player's character. Turn it off if the server moves it.
3. Move the object only on the machine that controls it. Everyone else sees it move.

```csharp
using PurrNet;
using UnityEngine;

public class Mover : NetworkBehaviour
{
    [SerializeField] private float _speed = 5f;

    private void Update()
    {
        // On other machines, Network Transform moves it
        if (!isOwner)
            return;

        var input = new Vector3(Input.GetAxisRaw("Horizontal"), 0f,
            Input.GetAxisRaw("Vertical"));
        transform.position += input.normalized * (_speed * Time.deltaTime);
    }
}
```

## Settings

The defaults are right for most objects.

| Setting | Default | What it does |
| --- | --- | --- |
| Sync Position, Sync Rotation | Local | **Local** is relative to the parent, **World** is in world space, **No** doesn't sync it. |
| Sync Scale | On | Syncs `localScale`. |
| Sync Parent | On | Syncs a new parent, if the parent has a Network Identity. |
| Interpolate Settings | All | Which of the three are smoothed on other machines. |
| Min / Max Buffer Size | 1 / 2 | Only used when Adaptive Sync is off. How many ticks other machines keep to smooth with. More hides a bad connection better, and shows the object later. |
| Character Controller Patch | Off | Turn it on for an object with a Character Controller, see below. |
| Owner Auth | On | The owner moves the object. When off, or when nobody owns it, the server does. |
| Interpolation Timing | Update | When the smoothed position is applied: `Update`, `LateUpdate` or `LateLateUpdate`. Pick the one your camera or other scripts need. |
| Adaptive Sync | Balanced | Sends less while the movement is easy to predict. See [Adaptive sync](network-transform/adaptive-sync.md). |

Character Controller Patch, Interpolation Timing and Adaptive Sync can change while you play. The others are fixed once the object has spawned.

## Characters with a Character Controller

Turn on **Character Controller Patch**. On other machines, Lion then moves the object through its Character Controller, so a player standing in a trigger doesn't enter it again and again.

Call `CharacterController.Move` only on the machine that controls the character, or your script and Network Transform work against each other. Triggers and collisions still run on every machine, so check who controls the character before you give out a pickup or deal damage.

## Good to know

* **Rigidbodies.** On a body with a Network Transform, physics moves it only on the machine that controls it. The others hold it where the network says it is.
* **Lost packets.** You never have to send a position again yourself. The next update puts it right.
* **Send it all now.** `networkTransform.ForceSync()` sends the whole state to everyone, and `ForceSync(player)` to one player. It's for rare cases, not for every frame.
* **Jump without smoothing.** `networkTransform.ClearInterpolation(position, rotation, scale)` puts the object somewhere right away, on this machine only. Pass `null` for what should stay as it is.

## Next

* [Setting up a player](../guides/setting-up-a-player.md): a character for each player who joins.
* [Adaptive sync](network-transform/adaptive-sync.md): choose how much traffic to save.
* [Large worlds](large-worlds.md): sync positions when each player's world has its own origin.
