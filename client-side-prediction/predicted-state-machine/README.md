---
description: Split a character, an enemy or a game mode into states, with one of them active at a time.
---

# Predicted State Machine

With a predicted state machine, you write each state of a character or a game mode as its own script. One of them is active at a time, and the switch between them is predicted and corrected like everything else.

## Write the states

A state inherits from `PredictedStateNode`. This guard walks for a while, rests, and walks again:

```csharp
using PurrNet.Prediction.StateMachine;

public struct WaitState : IPredictedData<WaitState>
{
    public float time;
    public void Dispose() { }
}

public class PatrolNode : PredictedStateNode<WaitState>
{
    [SerializeField] private RestNode rest;

    public override void Enter()
    {
        currentState.time = 0;
    }

    protected override void StateSimulate(ref WaitState state, float delta)
    {
        transform.position += transform.forward * 2f * delta;

        state.time += delta;
        if (state.time > 3f)
            machine.SetState(rest);
    }
}

public class RestNode : PredictedStateNode<WaitState>
{
    [SerializeField] private PatrolNode patrol;

    public override void Enter()
    {
        currentState.time = 0;
        transform.Rotate(0, 180, 0);
    }

    protected override void StateSimulate(ref WaitState state, float delta)
    {
        state.time += delta;
        if (state.time > 1f)
            machine.SetState(patrol);
    }
}
```

`Enter` runs when the state begins, and `StateSimulate` every tick while it is active.

## Set it up

1. Add **PurrDiction > Predicted State machine** to your object, with a [Predicted Transform](../built-in-components/predicted-transform.md) if the object moves.
2. Add your states to the same object or to its children.
3. Drag them into the list of states on the machine.

The first state in the list starts. Set **Default State Index** to start with another one, or to `-1` to start with none.

## Switch the state

| Call | What it does |
| --- | --- |
| `SetState(node)` or `SetState(index)` | Switches to that state. It must be in the list. |
| `Next()`, `Previous()` | Switches to the next or previous one in the list, and wraps around at the end. |

Inside a state, call them on `machine`. From another predicted script, call them on the `PredictedStateMachine` component, in `Simulate`.

## Good to know

* **The switch waits for the machine.** It happens the next time the machine simulates, so the rest of your method still runs.
* **A state remembers its values.** When you come back to it, they are as you left them. Reset what you need in `Enter`.
* **States don't share their values.** Two states that both have a `velocity` have two of them. Put it in [one place](share-data.md) instead.
* **React from outside** with `onStateChanged` on the machine. It passes the previous and the new state, and runs again when a tick is replayed.

## Next

* [Predicted State Node](predicted-state-node.md): states with input, and every method you can override.
* [Share data between states](share-data.md): a character that keeps its speed from walking to jumping.
