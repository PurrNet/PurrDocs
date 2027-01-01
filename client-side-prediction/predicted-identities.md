---
description: >-
  Write a predicted script: choose its base class, simulate it, run setup code
  in the right place and check who owns it.
---

# Predicted Identities

A Predicted Identity is a script that PurrDiction simulates in ticks, on the server and on the clients. You write it like single-player code: it changes its own state, and PurrDiction sends, compares and corrects that state.

## Choose a base class

| Base class | Use it for |
| --- | --- |
| `PredictedIdentity<INPUT, STATE>` | Something a player controls. See [Input handling](input-handling.md). |
| `PredictedIdentity<STATE>` | Everything else that remembers something, such as health, a door or an enemy |
| `StatelessPredictedIdentity` | A script that only acts on other objects, such as a jump pad |
| [`DeterministicIdentity<STATE>`](deterministic-identity.md) | Gameplay that must give the exact same result on every machine |

## Write one

Health that comes back over time:

```csharp
public struct HealthState : IPredictedData<HealthState>
{
    public int health;
    public float regenTimer;
    public void Dispose() { }
}

public class Health : PredictedIdentity<HealthState>
{
    [SerializeField] private int _max = 100;
    [SerializeField] private Transform _bar;

    protected override HealthState GetInitialState()
        => new HealthState { health = _max };

    // Runs once per tick
    protected override void Simulate(ref HealthState state, float delta)
    {
        if (state.health >= _max) return;

        state.regenTimer += delta;
        if (state.regenTimer < 1f) return;

        state.regenTimer = 0f;
        state.health++;
    }

    // Call this from Simulate in another predicted script
    public void TakeDamage(int amount) => currentState.health -= amount;

    // Runs once per frame
    protected override void UpdateView(
        HealthState viewState, HealthState? verified)
    {
        var part = viewState.health / (float)_max;
        _bar.localScale = new Vector3(part, 1f, 1f);
    }
}
```

Put the script on an object in the scene or on a prefab. Spawn the prefab with [`hierarchy.Create`](predicted-hierarchy.md), because an object made with `Instantiate` is never simulated.

## Put setup code in the right place

| What you set up | Where |
| --- | --- |
| References to other components | `Awake` or `LateAwake` |
| Settings that aren't in your state, such as a rigidbody's mass | `Awake` or `LateAwake` |
| The first values of your state | `GetInitialState` |
| State that depends on other predicted objects, such as a projectile's speed from its shooter | `SimulationStart` |
| The local player's camera, input or UI | `ViewStart` and `OnViewOwnerChanged` |

`SimulationStart` runs before the first `Simulate`, but not on every machine. A client that joins later gets the state it produced instead. That is why references belong in `LateAwake`, which runs everywhere on every spawn.

For the local player, use both view methods and let them call the same code. `ViewStart` runs on every spawn, and `OnViewOwnerChanged` runs when the owner changes later:

```csharp
public class LocalPlayer : PredictedIdentity<HealthState>
{
    [SerializeField] private Camera _camera;

    protected override void ViewStart(
        HealthState viewState, HealthState? verified) => Refresh();

    public override void OnViewOwnerChanged(
        PlayerID? oldOwner, PlayerID? newOwner) => Refresh();

    private void Refresh() => _camera.enabled = isOwner;
}
```

## Check who owns it

| Property | Meaning |
| --- | --- |
| `owner` | The player who owns the object, or `null` |
| `isOwner` | `true` on that player's machine |
| `isController` | Like `isOwner`, and also `true` on the server for objects without an owner, such as bots |
| `isServer` | `true` on the server |

Use `isOwner` in view code. In `Simulate`, code behind `isOwner` runs on one machine only, so the others get a different result.

## Good to know

* **Don't set state in `LateAwake`.** `GetInitialState` runs right after it and overwrites it.
* **A stateless script has fewer methods.** It has `Simulate(float delta)`, `LateSimulate(float delta)`, `UpdateView()`, `LateUpdateView()` and `LateAwake()`, but no `SimulationStart` or `ViewStart`.
* **`Update` belongs to PurrDiction in scripts with input.** If you need it, override it and call `base.Update()`.

## Next

* [State handling](state-handling.md): what belongs in state, and state that lives in Unity components.
* [Execution order](flow.md): every method you can override.
* [Predicted Modules](predicted-modules/README.md): share a part between scripts.
* [Work with several identities](multi-identity-interactions.md): damage, pickups and knockback.
