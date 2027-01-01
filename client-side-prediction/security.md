---
description: >-
  What a modified client can and can't do in a predicted game, and the checks
  you still have to write.
---

# Security

With PurrDiction, the server simulates everything itself. A client sends only input, so a modified client can't set its position, its health or a hit. It can send any input it likes, though, and that is what you have to check.

## Limit the values

Override `SanitizeInput`. It runs on the server for every input it receives:

```csharp
public struct AimInput : IPredictedData
{
    public Vector2 move;
    public float aimAngle;
    public bool fire;
    public void Dispose() { }
}

public struct AimState : IPredictedData<AimState>
{
    public float cooldown;
    public int ammo;
    public void Dispose() { }
}

public class Shooter : PredictedIdentity<AimInput, AimState>
{
    protected override void SanitizeInput(ref AimInput input)
    {
        input.move = Vector2.ClampMagnitude(input.move, 1f);
        if (!float.IsFinite(input.aimAngle)) input.aimAngle = 0f;
    }

    protected override void Simulate(
        AimInput input, ref AimState state, float delta)
    {
        state.cooldown -= delta;

        // The client can ask to fire. The state decides if it may
        if (!input.fire || state.cooldown > 0f || state.ammo <= 0) return;

        state.cooldown = 0.2f;
        state.ammo--;
        // Create the bullet here
    }
}
```

## Check what is allowed

Values can be valid and still not allowed. Check these in `Simulate`, against state:

* Cooldowns, ammo, stamina and money.
* Whether the player is alive, near enough, or in the right mode.
* Hits and damage. Work them out from the simulation, never from something the client sends.

## Good to know

* **The server ignores input for objects a player doesn't own.**
* **A [prediction policy](prediction-policies.md) changes nothing here.** It only decides what the client shows.
* **Lag compensation has a limit.** A client can't look back further than **Max Lag Compensation Seconds** on the Prediction Manager. See [lag compensation](lag-compensation.md).
* **Predicting never spawns a Network Identity.** Only the server spawns one that is [in a predicted prefab](built-in-components/predicted-identity-spawner.md). RPCs on it keep their usual checks.
* **A client knows everything it receives.** To hide enemies behind a wall, don't send them. See [predicted visibility](predicted-visibility.md).
* **Give rewards and save progress on the server,** and only once per event. See [best practices](best-practices.md#keep-simulation-replay-safe).
