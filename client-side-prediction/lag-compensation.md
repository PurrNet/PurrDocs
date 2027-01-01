---
version: ">=1.4.0"
description: Check a shot against what the shooter saw on their screen, so aiming at a moving player works.
---

# Lag compensation

What a player sees is a little behind the simulation, because movement is smoothed. When they aim right at a running player, that player has already moved on. Lag compensation checks the shot against the positions the shooter saw. Use it for weapons that hit instantly.

## Set it up

Add **PurrNet > Collider Rollback** to every object that can be hit. The shooter needs nothing.

## Fire a shot

Use `predictionManager.lagCompensation` instead of `Physics`, and pass `lagCompensationTick` first:

```csharp
public class Rifle : PredictedIdentity<RifleInput, RifleState>
{
    [SerializeField] private LayerMask hitMask = ~0;

    protected override void Simulate(
        RifleInput input, ref RifleState state, float delta)
    {
        state.cooldown -= delta;
        if (!input.fire || state.cooldown > 0)
            return;

        state.cooldown = 0.1f;

        var ray = new Ray(transform.position, transform.forward);
        if (predictionManager.lagCompensation.Raycast(
                lagCompensationTick, ray, out var hit, 100f, hitMask) &&
            hit.collider.TryGetComponent(out Health health))
            health.TakeDamage(20);
    }
}

public struct RifleInput : IPredictedData
{
    public bool fire;
    public void Dispose() { }
}

public struct RifleState : IPredictedData<RifleState>
{
    public float cooldown;
    public void Dispose() { }
}
```

You don't need an RPC. The shooter sees the hit right away, and the server checks the same shot with what the shooter saw at that moment.

There are sphere, box and capsule casts, overlaps and checks too, in 3D and 2D. See [all the queries](lag-compensation/details.md#queries).

## Limit how far it looks back

The player who is hit can already be behind a wall on their own screen. **Max Lag Compensation Seconds** on the Prediction Manager limits by how much. The default of 0.15 seconds is enough for normal players, because the smoothing is never more than 0.1 seconds behind. Lower it to protect the player who takes cover.

## Good to know

* **Use `lagCompensationTick` only in `Simulate`.** It belongs to the tick that is being simulated.
* **It isn't `rollbackTick`.** That one is for an RPC in ordinary PurrNet code. See [the difference](lag-compensation/details.md#lagcompensationtick-and-rollbacktick).
* **It works for bots.** They have no screen, so their shots hit where things are now.
* **You often don't need it for melee.** Up close, an [overlap](scenes/physics-queries.md) in `Simulate` is usually good enough.
* **Nothing really moves.** The shot is calculated against saved positions, so no collision events fire.

## Next

* [More about lag compensation](lag-compensation/details.md): settings, every query, and values that help you debug.
* [Collider Rollback](../systems-and-modules/collider-rollback.md): the same without PurrDiction.
* [Predicted Projectile 3D](built-in-components/predicted-projectile-3d.md): for shots that take time to arrive.
