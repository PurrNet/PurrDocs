---
description: Every method of a state in the predicted state machine, and how to write a state that reads input.
---

# Predicted State Node

The base class of a state in the [Predicted State Machine](README.md). `PredictedStateNode<STATE>` has a state, and `PredictedStateNode<INPUT, STATE>` also has input.

## Methods to override

| Method | When it runs |
| --- | --- |
| `Enter()` | When the state begins, before its first `StateSimulate`. |
| `StateSimulate(ref state, delta)` | Every tick while the state is active. |
| `StateSimulate(in input, ref state, delta)` | The same, for a state with input. |
| `Exit()` | When the state ends. |
| `ViewEnter(isVerified)` | On screen, when the state begins. |
| `StateUpdateView(viewState, verified)` | Every frame while the state is active. |
| `ViewExit(isVerified)` | On screen, when the state ends. |

`ViewEnter` and `ViewExit` run twice for a switch: with `false` when it becomes visible on this screen, and with `true` when the server has confirmed it.

## Write a state with input

```csharp
using PurrNet.Prediction.StateMachine;

public class AttackNode : PredictedStateNode<AttackInput, AttackState>
{
    [SerializeField] private AudioSource swing;

    protected override void GetFinalInput(ref AttackInput input)
    {
        input.block = Input.GetMouseButton(1);
    }

    public override void Enter()
    {
        currentState.time = 0;
    }

    protected override void StateSimulate(
        in AttackInput input, ref AttackState state, float delta)
    {
        state.time += delta;
        if (input.block || state.time > 0.6f)
            machine.Next();
    }

    public override void ViewEnter(bool isVerified)
    {
        if (!isVerified)
            swing.Play();
    }

    // You have to write it, but it can stay empty
    protected override void Simulate(
        AttackInput input, ref AttackState state, float delta) { }
}

public struct AttackInput : IPredictedData
{
    public bool block;
    public void Dispose() { }
}

public struct AttackState : IPredictedData<AttackState>
{
    public float time;
    public void Dispose() { }
}
```

## Good to know

* **A state is a predicted identity too.** Its ordinary `Simulate` and `UpdateView` run all the time, also while it isn't active. Put what belongs to the state in the `State…` methods.
* **Input is read all the time.** `GetFinalInput` runs for every state of a player, and each one sends its input. If several states need the same input, [read it in one place](share-data.md).
* **Change the `state` you get, not `currentState`,** inside `StateSimulate`. A change to `currentState` is overwritten there.
* **`machine` and `stateId`** give you the machine, and the state's place in its list.

## Next

* [Share data between states](share-data.md): one script for input and speed.
* [Views and interpolation](../views-and-interpolation.md): more about the methods that run on screen.
