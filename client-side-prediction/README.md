---
description: >-
  Add client-side prediction to a PurrNet Lion game: your player moves the
  moment you press a key, and the server still decides the result.
icon: crystal-ball
---

# PurrDiction for PurrNet Lion

PurrDiction adds client-side prediction to PurrNet Lion. Your player moves the moment you press a key, and the server still decides where they end up. Use it for movement, vehicles, projectiles and physics that can't wait for an answer from the server.

{% embed url="https://youtu.be/GcDFfpGypZM" %}

## Do you need it?

Lion also has a simpler way to make movement instant: [owner auth](../terminology/owner-auth.md). The difference is who decides.

| | Owner auth | PurrDiction |
| --- | --- | --- |
| Who decides | The player's own client. The server passes the result on. | The server. The client predicts the result and is corrected when it was wrong. |
| Cheating | A modified client can move anywhere. | A client only sends its input. |
| Two players push each other | Each client works out its own result. | There is one result, from the server. |
| Your work | Add a [Network Transform](../plug-n-play-components/network-transform.md) and move the object as usual. | Write gameplay in predicted scripts, without RPCs, SyncVars or `Instantiate`. |

Owner auth is enough for a co-op or casual game. Choose PurrDiction when players compete, or when they push objects and each other around.

## Move a player

You need [PurrDiction installed](installation.md) and a scene with a [Network Manager](../getting-started/getting-started.md).

### 1. Write the script

```csharp
using PurrNet.Prediction;
using UnityEngine;

// What the player wants to do this tick
public struct MoveInput : IPredictedData
{
    public Vector2 move;
    public void Dispose() { }
}

// What the next tick needs to know
public struct MoveState : IPredictedData<MoveState>
{
    public Vector3 velocity;
    public void Dispose() { }
}

public class PlayerMovement : PredictedIdentity<MoveInput, MoveState>
{
    [SerializeField] private float _speed = 5f;
    [SerializeField] private float _acceleration = 40f;

    // Runs only for your own player
    protected override void GetFinalInput(ref MoveInput input)
    {
        input.move.x = Input.GetAxisRaw("Horizontal");
        input.move.y = Input.GetAxisRaw("Vertical");
    }

    // Runs on the server too, so a modified client can't run faster
    protected override void SanitizeInput(ref MoveInput input)
    {
        input.move = Vector2.ClampMagnitude(input.move, 1f);
    }

    // Runs on the server and on the clients, once per tick
    protected override void Simulate(
        MoveInput input, ref MoveState state, float delta)
    {
        var target = new Vector3(input.move.x, 0f, input.move.y) * _speed;
        state.velocity = Vector3.MoveTowards(
            state.velocity, target, _acceleration * delta);
        transform.position += state.velocity * delta;
    }
}
```

There is no `isOwner` check and no RPC. PurrDiction sends the input to the server and sends the result back to everyone.

### 2. Make the prefab

1. Add `PlayerMovement` and a **[Predicted Transform](built-in-components/predicted-transform.md)** to the root of your player.
2. Put the mesh on a child object and drag that child into **Graphics** on the Predicted Transform. The child follows the root smoothly, also when the server corrects it.
3. Save the player as a prefab and delete it from the scene.

### 3. Set up the scene

1. Add an empty object with a **Prediction Manager**.
2. Next to **Predicted Prefabs**, press **New**. Open the new asset and set its **Folder / Scene** to your prefabs folder. Your player is now in its list.
3. Add another empty object with a **Predicted Player Spawner** and drag your prefab into **Player Prefab**.

Press Play, then join with a [second editor](../guides/test-with-friends/README.md). In each editor, your own player moves without delay. To try it with a slower connection, [simulate some latency](../systems-and-modules/transports/simulating-latency.md).

## Good to know

* **`Simulate` can run again for the same tick.** After a correction, the client simulates the last ticks a second time. Change only state and predicted objects in there. For [effects and sounds](effects-and-sounds.md), use a Predicted Event.
* **RPCs and SyncVars stay outside of predicted scripts.** You can still use them for chat, menus and everything else. Read [what to use instead](best-practices.md#dont-mix-regular-networking-into-predicted-gameplay) before you convert an existing game.

## Next

* [How PurrDiction works](overview.md): what happens between the key press and the correction.
* [Input handling](input-handling.md): key presses, the camera, and Unity's Input System.
* [Built-in components](built-in-components/README.md): rigidbodies, projectiles and collisions.
* [Prediction policies](prediction-policies.md): predict only your own player, or everything.
