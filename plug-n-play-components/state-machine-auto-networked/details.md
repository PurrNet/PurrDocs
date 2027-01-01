---
description: Conditions, events, adding states while playing, and the members of PurrNet Lion's State Machine.
---

# More about states

Things to look up about the [Network State Machine](../state-machine-auto-networked.md).

## Allow a change only when it's valid

Override `CanEnter` and `CanExit` to refuse a change of state:

```csharp
public class BossState : StateNode
{
    [SerializeField] private WaveCounter _waves;

    public override bool CanEnter() => _waves.finished >= 3;
}
```

`Next`, `Previous` and `SetState` then return `false`, and the state stays as it is. These calls work around it:

```csharp
// The next state in the list that can be entered
machine.NextValid();

// Enter it anyway, without asking CanEnter and CanExit
machine.SetState(bossState, force: true);
```

A `StateNode<T>` also has `CanEnter(T data)`. Both have to return `true`.

## React to a change

`onStateChanged` runs on every machine, for example to change the music or the UI:

```csharp
[SerializeField] private StateMachine _machine;

private void OnEnable() => _machine.onStateChanged += OnStateChanged;
private void OnDisable() => _machine.onStateChanged -= OnStateChanged;

private void OnStateChanged(StateNode previous, StateNode current)
{
    Debug.Log($"{previous} -> {current}");
}
```

## Run something on the server only

`Enter`, `StateUpdate` and `Exit` also come with an `asServer` parameter. Use it when the server and the clients do different things:

```csharp
public override void Enter(bool asServer)
{
    if (asServer)
        SpawnEnemies();
    else
        ShowWarning();
}
```

On a host, which is both, this runs twice: once with `true` and once with `false`. The methods without the parameter run once.

## Add and remove states while playing

The list is synced, so do this on the machine that controls the State Machine:

```csharp
machine.AddState(state);        // At the end
machine.InsertState(state, 2);  // At this index
machine.RemoveState(state);
machine.RemoveStateAt(2);
```

To add a state from a prefab, instantiate it first, so it spawns for everyone. The current state can't be removed.

## Members

| Member | What it is |
| --- | --- |
| `currentStateNode`, `previousStateNode` | The current state and the one before, or `null` |
| `states` | All states, in order |
| `GetState<T>()` | The first state of this type |
| `IsCurrentState<T>()` | Whether the current state is of this type |
| `Next`, `Previous`, `SetState` | Change the state. `false` if it isn't allowed |
| `NextValid`, `PreviousValid` | The same, but skip states that can't be entered. `false` if there is none |
| `onStateChanged` | Runs after each change, on every machine |
| `onReceivedNewData` | Runs when a change arrives from the network |

In a state:

| Member | What it is |
| --- | --- |
| `machine` | The State Machine it belongs to |
| `isCurrentState` | Whether this is the current state |
