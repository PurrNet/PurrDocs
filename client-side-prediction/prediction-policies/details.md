---
description: >-
  Tune soft correction, choose a prediction policy per object in code, and look
  up the policy members.
---

# More about prediction policies

What the [prediction policies](../prediction-policies.md) page leaves out: soft correction's settings, scopes that decide in code, and every member to read or change a policy.

## Tune soft correction

These settings are on Predicted Transform, Predicted Rigidbody and Predicted Projectile 3D:

| Setting | Default | What it does |
| --- | --- | --- |
| Correction Rate | 8 | How fast the difference to the server shrinks. Higher is closer to a snap, lower is smoother but wrong for longer. |
| Snap Position Threshold | 3 | Above this distance, the object jumps to the server's position. |
| Snap Rotation Threshold | 75 | The same for the rotation, in degrees. |
| Soft Velocity Correction Rate | 8 | The same as Correction Rate, for the velocity of a rigidbody or projectile. |

Test with [simulated latency](../../systems-and-modules/transports/simulating-latency.md) before you change them.

## Choose the policy in a scope

Derive from `PredictionPolicyScope` to choose per object. This scope uses soft correction for loose props and lets everything else follow the server:

```csharp
public class PropScope : PredictionPolicyScope
{
    protected override PredictionPolicy ResolveLocalPolicy(
        PredictedIdentity identity)
    {
        return identity is PredictedRigidbody
            ? PredictionPolicy.SoftCorrection
            : PredictionPolicy.ServerRelay;
    }
}
```

The method runs again when an object below the scope changes its owner. When something else changes that your choice depends on, call `ApplyToIdentities()`.

## React to a change

Override `OnPredictionPolicyChanged` in a predicted script. It also runs when the policy stays the same but its effect changes, for example when a `PredictedIfOwned` object gets a new owner. The arguments are then what it did and what it does now. Read `predictionPolicy` for the policy itself.

```csharp
public class Vehicle : StatelessPredictedIdentity
{
    protected override void OnPredictionPolicyChanged(
        PredictionPolicy oldPolicy, PredictionPolicy newPolicy)
    {
        Debug.Log($"{name}: {oldPolicy} to {newPolicy}");
    }
}
```

## Look up a member

On a predicted script:

| Member | What it does |
| --- | --- |
| `predictionPolicy` | The policy in use now |
| `GetResolvedPredictionPolicy()` | The policy in use, or the one it would get, also before the object is spawned |
| `configuredPredictionPolicy` | The policy from the Inspector, used without a scope |
| `predictionPolicySource` | Whether it uses the nearest scope or its own policy |
| `SetPredictionPolicyOverride(policy)` | Use this policy from now on, whatever the scopes say |
| `UsePredictionPolicyScope()` | Use the nearest scope again |
| `SetPredictionPolicy(policy)` | Use this policy for now. A new owner, a new parent or a change to its scope sets it back. |
| `TryGetPredictionPolicyScope(out scope)` | The scope it uses |

On a scope: `SetPredictionPolicy(policy)`, `configuredPredictionPolicy` and `inheritFromParent`.

Each machine sets policies for itself, so a change on the server doesn't reach the clients. Change it at a clear moment, such as a new owner or a new round. The object moves to its new timeline with the next server update.

## Support soft correction in your own script

Override `supportsSoftCorrection` to return `true`, and `OnVerifiedStateReceived(tick, predicted, verified)` to get the server's state next to what this client predicted for the same tick. Keep the difference between the two, and add it to your state bit by bit in `Simulate`.
