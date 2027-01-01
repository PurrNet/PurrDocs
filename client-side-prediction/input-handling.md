---
description: >-
  Read a player's input for each tick, catch key presses, check it on the
  server and keep it small.
---

# Input handling

A predicted script that a player controls derives from `PredictedIdentity<INPUT, STATE>`. You fill in the input once per tick, and PurrDiction saves it, sends it to the server and gives it to `Simulate` on every machine.

## Read input

Put held keys and sticks in `GetFinalInput`, and single key presses in `UpdateInput`:

```csharp
public struct CharacterInput : IPredictedData
{
    public Vector2 move;
    public bool sprint;
    public bool dash;
    public void Dispose() { }
}

public struct CharacterState : IPredictedData<CharacterState>
{
    public float dashLeft;
    public float cooldown;
    public void Dispose() { }
}

public class Character : PredictedIdentity<CharacterInput, CharacterState>
{
    // Once per tick
    protected override void GetFinalInput(ref CharacterInput input)
    {
        input.move.x = Input.GetAxisRaw("Horizontal");
        input.move.y = Input.GetAxisRaw("Vertical");
        input.sprint = Input.GetKey(KeyCode.LeftShift);
    }

    // Every frame. |= keeps a press until the next tick
    protected override void UpdateInput(ref CharacterInput input)
    {
        input.dash |= Input.GetKeyDown(KeyCode.Space);
    }

    // On your machine and on the server
    protected override void SanitizeInput(ref CharacterInput input)
    {
        input.move = Vector2.ClampMagnitude(input.move, 1f);
    }

    // When this tick's input is missing and an old one is used
    protected override void ModifyExtrapolatedInput(
        ref CharacterInput input)
    {
        input.dash = false;
    }

    protected override void Simulate(
        CharacterInput input, ref CharacterState state, float delta)
    {
        state.dashLeft -= delta;
        state.cooldown -= delta;
        if (input.dash && state.cooldown <= 0f)
        {
            state.dashLeft = 0.2f;
            state.cooldown = 1f;
        }

        var speed = input.sprint ? 8f : 5f;
        if (state.dashLeft > 0f) speed = 20f;

        var move = new Vector3(input.move.x, 0f, input.move.y);
        transform.position += move * (speed * delta);
    }
}
```

There are usually more frames than ticks. A key press read in `GetFinalInput` is missed when it happens in a frame without a tick, so read it in `UpdateInput`.

Both methods run only on the machine that controls the object: the owner's, or the server for objects without an owner, such as bots.

## Read input from another component

Your input doesn't have to come from `Input`. Use Unity's Input System, or a component of your own:

```csharp
public class CharacterWithActions
    : PredictedIdentity<CharacterInput, CharacterState>
{
    [SerializeField] private InputActionReference _move;
    [SerializeField] private InputActionReference _dash;

    protected override void GetFinalInput(ref CharacterInput input)
        => input.move = _move.action.ReadValue<Vector2>();

    protected override void UpdateInput(ref CharacterInput input)
        => input.dash |= _dash.action.WasPressedThisFrame();

    protected override void Simulate(
        CharacterInput input, ref CharacterState state, float delta)
    {
        // Use input here, never _move or _dash
    }
}
```

`Simulate` also runs on machines where nobody presses anything, so it can only use what is in `input`.

## Check it on the server

A modified client can send any value. `SanitizeInput` limits each value, as `ClampMagnitude` does above. Whether an action is allowed right now is decided in `Simulate`, like the dash with its cooldown. See [security](security.md).

## Good to know

* **Keep cooldowns and ammo in state, not in input.** Only state is rolled back.
* **Keep input small.** It is sent several times to make up for lost packets. For a stick, `NormalizedFloat` takes less than half the space of a `float`. See [what PurrDiction sends](overview/network-traffic.md).
* **Read input in one script per player.** Each predicted script with input saves and sends its own. Other scripts on the object can get what they need from the first one's `Simulate`.
* **If you need `Update` in the same script,** override it and call `base.Update()`. PurrDiction reads your input there.

## Next

* [When input is missing](input-handling/missing-input.md): why remote players stop or overshoot, and what to do about it.
* [Send the camera's direction](input-handling/camera.md): players that face where they look.
* [Predicted object references](predicted-object-references.md): send a target in your input.
