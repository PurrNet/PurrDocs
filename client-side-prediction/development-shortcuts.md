---
description: >-
  Quick ways to build predicted gameplay in a prototype by letting only the
  server act, and what each one looks like for players.
icon: magic-wand
---

# Development shortcuts

In a prototype, you don't have to predict everything. You can let only the server do something, behind `isServer`. The client doesn't expect it and is corrected a moment later. That is easy to write, and the cost is a visible delay or jump.

## What the server can do alone

```csharp
public struct BuffState : IPredictedData<BuffState>
{
    public float speed;
    public void Dispose() { }
}

public class SpeedBuff : PredictedIdentity<BuffState>
{
    public void GiveFromServer()
    {
        // Clients see the new speed when the next update arrives
        if (isServer) currentState.speed = 10f;
    }
}
```

| Shortcut | What players see | Make it less visible |
| --- | --- | --- |
| Change state, such as a buff | A small correction | Nothing needed, or smooth it with the [interpolation settings](built-in-components/predicted-transform.md) |
| Create or delete an object | It appears or disappears late | Add a fade or a puff of smoke |
| Teleport an object | A jump, or a slide to the new place | Call `ResetInterpolation()` so it jumps cleanly |

A [Predicted Event](effects-and-sounds.md) can play a sound or an effect right away, before the server's result is there.

## Before you release

Replace a shortcut when players notice it. That is nearly always the case for movement and combat.

* Let the action start from [input or state](input-handling.md), so that the client can work out the same result.
* Create objects with [`hierarchy.Create`](predicted-hierarchy.md) in `Simulate` on every machine, not only on the server.
* Search your project for `isServer` in predicted scripts to find what is left.

A change that the server makes every tick is worse than a single one, because the client is then corrected all the time.
