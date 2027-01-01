---
description: Keep a character's speed and input in one script, so every state of the state machine can use them.
---

# Share data between states

Each state in a [Predicted State Machine](README.md) has its own values and its own input. Put what several of them need, such as the player's speed, in a separate predicted identity. The states read and change it.

## Write the shared script

This one reads the input, and moves the player after the active state has set the speed:

```csharp
public struct MotorInput : IPredictedData
{
    public Vector2 move;
    public bool jump;
    public void Dispose() { }
}

public struct MotorState : IPredictedData<MotorState>
{
    public Vector3 velocity;
    public bool grounded;
    public void Dispose() { }
}

public class PlayerMotor : PredictedIdentity<MotorInput, MotorState>
{
    [SerializeField] private CharacterController controller;

    protected override void GetFinalInput(ref MotorInput input)
    {
        input.move.x = Input.GetAxisRaw("Horizontal");
        input.move.y = Input.GetAxisRaw("Vertical");
        input.jump = Input.GetKey(KeyCode.Space);
    }

    protected override void Simulate(
        MotorInput input, ref MotorState state, float delta) { }

    // Runs after Simulate of every object
    protected override void LateSimulate(
        MotorInput input, ref MotorState state, float delta)
    {
        controller.Move(state.velocity * delta);
        state.grounded = controller.isGrounded;
    }
}
```

## Use it in the states

```csharp
using PurrNet.Prediction.StateMachine;

public struct NoState : IPredictedData<NoState>
{
    public void Dispose() { }
}

public class WalkNode : PredictedStateNode<NoState>
{
    [SerializeField] private PlayerMotor motor;
    [SerializeField] private JumpNode jump;

    protected override void StateSimulate(ref NoState state, float delta)
    {
        var move = motor.currentInput.move * 5f;
        motor.currentState.velocity = new Vector3(move.x, -2f, move.y);

        if (motor.currentInput.jump && motor.currentState.grounded)
            machine.SetState(jump);
    }
}

public class JumpNode : PredictedStateNode<NoState>
{
    [SerializeField] private PlayerMotor motor;
    [SerializeField] private WalkNode walk;

    public override void Enter()
    {
        motor.currentState.velocity.y = 6f;
        motor.currentState.grounded = false;
    }

    protected override void StateSimulate(ref NoState state, float delta)
    {
        motor.currentState.velocity += Physics.gravity * delta;

        if (motor.currentState.grounded)
            machine.SetState(walk);
    }
}
```

The player keeps the walking speed in the air, because both states change the same `velocity`.

## Good to know

* **Input is there from the start.** PurrDiction reads all input before it simulates anything. A state can use the motor's `currentInput` of the same tick.
* **What only one state needs stays in that state,** such as the time an attack has left.

## Next

* [Input handling](../input-handling.md): key presses, and input that gets lost.
* [Work with several identities](../multi-identity-interactions.md): the same idea between different objects.
