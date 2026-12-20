# Predicted Identities

Predicted identities are regular Unity components that PurrDiction simulates on its tick timeline. The system snapshots and reconciles their `STATE` against server authority, while your code focuses on clean, single-player-style logic.

**Variants**

* `PredictedIdentity<STATE>`
  * For stateful systems without direct player input (AI, timers, pooled objects).
  * Implement: `GetInitialState`, `GetUnityState`, `SetUnityState`, `Simulate`, `LateSimulate` (optional), `UpdateView` (optional).
* `PredictedIdentity<INPUT, STATE>`
  * Adds an `INPUT` pipe for local/remote control. Implement: `GetFinalInput`, `UpdateInput` (optional), `SanitizeInput`, `Simulate(INPUT, ref STATE, float)`, `ModifyExtrapolatedInput` (optional).
* `StatelessPredictedIdentity`
  * For pure event/logic systems that don’t carry custom state. Override `Simulate(float delta)`.

Both `INPUT` and `STATE` must be structs that implement the appropriate prediction interfaces (`IPredictedData`, `IPredictedData<T>`).

{% version range=">=1.4.0" %}

On `StatelessPredictedIdentity` the view hooks are parameterless as well: override `UpdateView()` and `LateUpdateView()`. The old `UpdateView(StatelessHeSaid, StatelessHeSaid?)` overload still compiles but is marked obsolete.

{% endversion %}

***

**Lifecycle Hooks**

* `LateAwake()`: Runs on every machine each time the object is freshly spawned. Use it for per-machine setup: component references, predicted events, view setup. Don't set predicted state here.
* `SimulationStart()`: Runs right before the identity's first `Simulate`. Use it only to set initial predicted state. A client that starts from a server snapshot where it has already run skips it. Not available on `StatelessPredictedIdentity`.
* `Simulate(...)` — Replayable simulation each tick. Use only `STATE`, `INPUT`, and predicted or deterministic data sources.
* `LateSimulate(...)` — Optional late pass after `Simulate` each tick (e.g., composing derived values).
* `Destroyed()` — Called when despawning/cleanup occurs (pool or destroy).
* `ResetState()` — Clears ownership/IDs and resets interpolation and internal caches for pooling.

**Where setup code goes**

On stateful identities, whether `SimulationStart` has run is part of the synced state. A client that starts from a snapshot where it has already run gets the resulting state and skips the call. This is not limited to late joiners: it can also happen after a scene change. A rollback to before the first tick can run it again. Anything each machine needs for itself belongs elsewhere:

| Setup | Where |
| --- | --- |
| Component references on the same object | `Awake` or `LateAwake` |
| Settings that aren't in predicted state, like a Rigidbody's mass set from an inspector field | `Awake` or `LateAwake` |
| Starting values of your own `STATE`, like health | `GetInitialState` |
| Starting state that reads or changes other identities, like a projectile's launch velocity | `SimulationStart` |
| Setup for the local player, like pairing a controller or enabling a camera | `ViewStart` and `OnViewOwnerChanged`, checking `isOwner` |

Local player setup needs both view hooks. `OnViewOwnerChanged` only runs when the owner differs from the last one that instance showed, so a pooled player that respawns with the same owner doesn't get it. `ViewStart` runs again on every fresh spawn, but not when ownership changes later. Both can run in the same frame, so call one method that is safe to repeat:

```csharp
protected override void ViewStart(MyState viewState, MyState? verified) => RefreshLocalPlayer();

public override void OnViewOwnerChanged(PlayerID? oldOwner, PlayerID? newOwner) => RefreshLocalPlayer();

private void RefreshLocalPlayer()
{
    playerCamera.enabled = isOwner;
}
```

`StatelessPredictedIdentity` has no `GetInitialState`, `SimulationStart` or `ViewStart`. Use `Awake` or `LateAwake` for per-machine setup there too, and check `isOwner` in `UpdateView()` for local player visuals.

`LateAwake` runs while the object is still being set up. Anything you write to `currentState` there is replaced by `GetInitialState` right after, and other predicted components on the object may not be ready yet, so calling them can throw errors.

Unity bridging:

* `GetUnityState(ref STATE state)` — Read Unity components into `STATE`.
* `SetUnityState(STATE state)` — Apply `STATE` back to Unity components after rollback.

View & interpolation:

* `ViewStart(STATE viewState, STATE? verified)`: Runs once per fresh spawn, right before the first `UpdateView`, for view setup that needs a real state.
* `UpdateView(STATE viewState, STATE? verified)` — Render using the current interpolated `viewState`. `verified` holds the last server snapshot, when present.
* `LateUpdateView(STATE viewState, STATE? verified)`: Runs after every identity has finished `UpdateView` for the frame. Use it for cameras, IK, or anything that reads another identity's freshly rendered pose.
* `ResetInterpolation()` — Clear internal smoothing/error.

***

**Ownership and Control**

* `owner` — Optional `PlayerID` who owns this identity.
* `isOwner` — True if `owner == PredictionManager.localPlayer` on this client.
* `isController` — True for the owner on clients; on server, also true for bots/AI cases.
* `OnViewOwnerChanged(oldOwner, newOwner)` — View‑only callback when ownership changes; do not mutate simulation here. A pooled instance that respawns with the same owner doesn't get it, so pair it with `ViewStart` for local player setup.

Use these flags for visuals (camera, highlights, UI). Keep simulation deterministic and independent of local presentation.

{% version range=">=1.4.0" %}

* `lagCompensationTick`: Inside `Simulate`, the precise prediction tick the controlling player was looking at when they produced this tick's input. Pass it to `predictionManager.lagCompensation` queries to hit-test the world as the player saw it. See [Lag Compensation](lag-compensation.md).

{% endversion %}

***

**Prediction Policy**

Every identity resolves a client timeline from its local setting or the nearest `PredictionPolicyScope`. The default is `FullPrediction`. Use `PredictedIfOwned` for the common local-player/remote-player split, `ServerRelay` for verified-only client copies, and `SoftCorrection` only on identities that explicitly support it.

```csharp
// Persistent local override, including after a scope refresh.
SetPredictionPolicyOverride(PredictionPolicy.PredictedIfOwned);

// Return to the nearest active scope.
UsePredictionPolicyScope();
```

See [Prediction Policies](prediction-policies.md) for the behavior, scope rules, and runtime APIs.

***

**Example Skeleton (Stateful with Input)**

```csharp
public struct MyInput : IPredictedData {
    public Vector2? input; public void Dispose() {}
}

public struct MyState : IPredictedData<MyState> {
    public Vector3 pos; public Quaternion rot; public void Dispose() {}
}

public class MyPredicted : PredictedIdentity<MyInput, MyState>
{
    protected override MyState GetInitialState() => new MyState {
        pos = transform.position, rot = transform.rotation
    };

    protected override void GetUnityState(ref MyState s)
    { s.pos = transform.position; s.rot = transform.rotation; }

    protected override void SetUnityState(MyState s)
    { transform.SetPositionAndRotation(s.pos, s.rot); }

    protected override void GetFinalInput(ref MyInput i)
    { i.input = new Vector2(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical")); }

    protected override void SanitizeInput(ref MyInput i)
    {
        if (!i.input.HasValue) return;
        var v = Vector2.ClampMagnitude(new Vector2(i.input.Value.x, i.input.Value.y), 1f);
        i.input = v;
    }

    protected override void Simulate(MyInput i, ref MyState s, float dt)
    {
        if (!i.input.HasValue) return;
        transform.position += new Vector3(i.input.Value.x, 0, i.input.Value.y) * dt * 5f;
    }

    protected override void UpdateView(MyState view, MyState? verified)
    { transform.SetPositionAndRotation(view.pos, view.rot); }
}
```
