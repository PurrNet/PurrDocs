---
description: Let one predicted object read and change another, for damage, knockback, pickups and abilities.
---

# Work with several identities

In `Simulate`, a predicted object can read and change any other predicted object. That is how a bullet takes health, a jump pad throws a player in the air, or a door reads its switch.

## Change another object

Find the script on the other object and change its state. This bullet pushes the player it hits:

```csharp
public class PushBullet : StatelessPredictedIdentity
{
    [SerializeField] private PredictedRigidbody body;

    private void OnEnable()
    {
        body.onPredictedCollisionEnter += OnHit;
    }

    private void OnDisable()
    {
        body.onPredictedCollisionEnter -= OnHit;
    }

    private void OnHit(PredictedCollision hit)
    {
        if (hit.other && hit.other.TryGetComponent(out PlayerMover player))
            player.currentState.velocity += transform.forward * 8f;

        predictionManager.hierarchy.Delete(this);
    }
}

public struct MoverState : IPredictedData<MoverState>
{
    public Vector3 velocity;
    public void Dispose() { }
}

public class PlayerMover : PredictedIdentity<MoverState>
{
    protected override void Simulate(ref MoverState state, float delta)
    {
        transform.position += state.velocity * delta;
        state.velocity *= 1f - 4f * delta;
    }
}
```

`currentState` is the state itself, not a copy, so you can write to its fields.

## Remember another object

Objects come and go, so keep an ID in your state and not a GameObject. This turret holds on to its target:

```csharp
public struct TurretState : IPredictedData<TurretState>
{
    public PredictedObjectID? target;
    public float cooldown;
    public void Dispose() { }
}

public class Turret : PredictedIdentity<TurretState>
{
    protected override void Simulate(ref TurretState state, float delta)
    {
        state.cooldown -= delta;
        if (state.cooldown > 0)
            return;

        if (hierarchy.TryGetComponent(state.target, out Health health))
        {
            health.TakeDamage(10);
            state.cooldown = 1f;
        }
    }
}
```

`TryGetComponent` returns `false` when there is no target, or when it was deleted. [Predicted object references](predicted-object-references.md) has the other ways to store and find an object.

## Read another object's input

`currentInput` is what the other object's player pressed in this tick:

```csharp
if (hierarchy.TryGetComponent(state.driver, out Driver driver))
    state.speed += driver.currentInput.throttle * delta;
```

You can only read it. To make the other object do something, change its state.

## Go through all players

`predictionManager.players.players` is the list of everyone in the game:

```csharp
foreach (var player in predictionManager.players.players)
    Debug.Log(player);
```

It also has the events `onPlayerAdded` and `onPlayerRemoved`.

## Good to know

* **Change other objects only while simulating.** A change from `Update`, `UpdateView` or a button is lost on a client. A method you mark with `[SimulationOnly]` does nothing when it is called from there.
* **Objects simulate in the order they were created.** The scripts on one object run one after another. An older object has already moved in this tick when a newer one looks at it, on every machine.
* **When the order matters, let one script do the work.** Two scripts that both change the same value can cancel each other.
* **Sounds and particles** need a [predicted event](effects-and-sounds.md), so they don't play twice.

## Next

* [Effects and sounds](effects-and-sounds.md): play something once when a predicted thing happens.
* [Predicted Rigidbody](built-in-components/predicted-rigidbody-2d-and-3d.md): find out what an object touched.
* [Lag compensation](lag-compensation.md): hit what the player saw on their screen.
