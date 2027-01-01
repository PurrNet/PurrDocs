---
description: >-
  Simulate gameplay that gives the exact same result on every machine, so its
  state never has to be sent.
---

# Deterministic Identity

A Deterministic Identity simulates with numbers that give the exact same result on every machine. Its state isn't sent each tick, because everyone works it out from the same inputs. Use it for large numbers of units, a strategy game, or logic such as spawners and rounds.

For a player character or physics, the normal [Predicted Identity](predicted-identities.md) is easier. Unity's physics isn't deterministic.

## Write one

Use `sfloat` instead of `float` in your state and in `Simulate`:

```csharp
public struct PlatformState : IPredictedData<PlatformState>
{
    public sfloat time;
    public sfloat height;
    public void Dispose() { }
}

public class Platform : DeterministicIdentity<PlatformState>
{
    [SerializeField] private Transform _visual;

    protected override void Simulate(ref PlatformState state, sfloat delta)
    {
        state.time += delta;
        state.height = MathS.Sin(state.time) * 2f;
    }

    // float is fine here, it's only for drawing
    protected override void UpdateView(
        PlatformState viewState, PlatformState? verified)
    {
        var height = viewState.height.ToFloat();
        _visual.localPosition = new Vector3(0f, height, 0f);
    }
}
```

`sfloat` has the usual operators, and `MathS` has functions such as `Sin`, `Sqrt` and `Lerp`. You can also use integers, or `FP` with `MathFP` for fixed-point numbers. Everything else, such as `GetInitialState` and `Interpolate`, works as in a Predicted Identity.

For something a player controls, derive from `DeterministicIdentity<INPUT, STATE>`. [Input](input-handling.md) works the same way.

## Detect a difference

When two machines do get a different result, nothing corrects it, because the state isn't sent. Set **Desync Policy** on the Prediction Manager to find out:

| Desync Policy | What happens when a client differs |
| --- | --- |
| `Ignore` (default) | Nothing. Nothing is compared, so it costs nothing. |
| `Report` | `onDesyncDetected` is raised on the server and `onLocalDesync` on that client. Good while you develop. |
| `Correct` | The server sends that client the state of the object that differs. |
| `Resync` | The server sends that client everything. |

With any policy but `Ignore`, clients send a short checksum of their state every 0.25 seconds. Change that with **Desync Check Interval**. A Deterministic Identity can also have its own **Desync Policy**.

```csharp
public class DesyncLog : MonoBehaviour
{
    [SerializeField] private PredictionManager _prediction;

    private void OnEnable()
        => _prediction.onDesyncDetected += Log;

    private void OnDisable()
        => _prediction.onDesyncDetected -= Log;

    private void Log(PredictedIdentity identity, PlayerID player,
        ulong tick, DesyncPolicy policy)
    {
        Debug.LogWarning($"{identity.name} differs for {player}");
    }
}
```

## Good to know

* **Change state only in `SimulationStart`, in `Simulate`, or in methods called from there.** `Awake` and `LateAwake` run at a different time on each machine.
* **Get time and random numbers from PurrDiction.** Use `predictionManager.time` and `predictionManager.random` with `NextSFloat`, not `Time` and `Random`.
* **Don't read values that aren't deterministic,** such as the position of a rigidbody.
* **`SoftCorrection` doesn't work here.** The object acts as [`ServerRelay`](prediction-policies.md) instead. The other policies work.

## Next

* [State handling](state-handling.md): what belongs in state.
* [Best practices](best-practices.md): keep a simulation safe to replay.
