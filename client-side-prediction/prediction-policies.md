---
description: >-
  Choose for each object whether clients predict it, follow the server, or
  predict only their own.
---

# Prediction policies

A prediction policy decides what clients do with an object: predict it, or show what the server sent. Predicting responds instantly but costs CPU time, and other players' objects are sometimes guessed wrong. The policy never changes the server, which always simulates everything.

## Choose a policy

| Policy | What clients do | Good for |
| --- | --- | --- |
| `FullPrediction` (default) | Predict it, and correct it when the server disagrees. | Physics that players push, projectiles, anything your player touches |
| `PredictedIfOwned` | Predict your own object. Show other players' objects a little in the past, as the server sent them. | Players and vehicles |
| `PredictedIfOwnedWithSoftFallback` | Predict your own object. Use soft correction for the others. | Players and vehicles that should keep moving between updates |
| `ServerRelay` | Never predict it. Show it a little in the past, as the server sent it. | Enemies, moving platforms and other things the server controls |
| `SoftCorrection` | Keep simulating it, and pull it towards the server's result without a rollback. | Debris, props and ragdolls |

Under `ServerRelay`, an object is behind your own player by about a round trip plus a small buffer. A rigidbody is kinematic on clients, so when your player pushes it, it only moves once the server's update arrives.

Don't use `SoftCorrection` for hits and collisions that matter. It gets close to the server's result but doesn't reproduce it.

## Set it on one object

Select the object's predicted script and choose its **Prediction Policy**. If the object is below a scope (see the next section), also set **Prediction Policy Source** to **Override Scope**.

A Predicted Transform next to a predicted rigidbody or projectile takes over that component's policy, so that position and velocity stay together.

## Set it for a group

Add a **Prediction Policy Scope** to a parent object and choose the policy there. Every predicted script on it and below it uses that policy, unless its source is **Override Scope**.

When scopes are inside each other, the nearest one counts. With **Inherit From Parent** turned on, a scope uses the policy of the scope above it.

## Change it during the game

```csharp
public class Turret : StatelessPredictedIdentity
{
    // A player takes control
    public void Mount()
    {
        SetPredictionPolicyOverride(PredictionPolicy.PredictedIfOwned);
    }

    // Follow the nearest scope again
    public void Dismount()
    {
        UsePredictionPolicyScope();
    }
}
```

For a whole group, call `SetPredictionPolicy` on the scope.

## Good to know

* **Soft correction needs support from the script.** Predicted Transform, Predicted Rigidbody (2D and 3D) and Predicted Projectile 3D have it. Other scripts act as `ServerRelay` instead, without an error.
* **A policy doesn't make a client trusted.** The server's result counts under every policy.

## Next

* [More about policies](prediction-policies/details.md): tune soft correction, choose a policy per object in code, and react to changes.
* [Predicted Rigidbody](built-in-components/predicted-rigidbody-2d-and-3d.md): what each policy does to physics.
* [Lag compensation](lag-compensation.md): hit players who are shown in the past.
