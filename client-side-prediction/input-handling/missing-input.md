---
description: >-
  What PurrDiction does for a tick without input, and how to stop remote
  players from overshooting or repeating a jump.
---

# When input is missing

Your own client always has its own input. Others may not: a packet can arrive late, and another player's newest input is always about a round trip old. PurrDiction then uses the last input it knows for a short time.

## Don't repeat a jump

Repeating a direction is a good guess. Repeating a jump or a shot is not. Clear those in `ModifyExtrapolatedInput`, which runs whenever an old input is used:

```csharp
public struct CharacterInput : IPredictedData
{
    public Vector2 move;
    public bool jump;
    public void Dispose() { }
}

public struct CharacterState : IPredictedData<CharacterState>
{
    public void Dispose() { }
}

public abstract class Character
    : PredictedIdentity<CharacterInput, CharacterState>
{
    protected override void ModifyExtrapolatedInput(
        ref CharacterInput input)
    {
        input.jump = false;
    }
}
```

## Remote players overshoot or stop

With `FullPrediction`, your client guesses what other players do between their newest input and now. **Repeat Input Factor** on the script sets for how long:

| Repeat Input Factor | Last input is used for |
| --- | --- |
| 0.8 (default) | about 0.13 seconds |
| 1.5 | about 0.25 seconds |
| 3 | about 0.5 seconds |
| 6 | about 1 second |

After that, the player gets no input and stops, until the server's result corrects it.

* **Remote players stop and jump ahead:** the time is shorter than the round trip. Raise the factor a little.
* **Remote players run too far and snap back:** the time is too long. Lower it.
* **Both, at a high ping:** don't predict other players. Use the policy [`PredictedIfOwned`](../prediction-policies.md) and they follow the server instead.

To never use an old input for a script, turn off **Extrapolate Input** on it.

## On the server

When a player's input doesn't arrive in time, the server keeps using their last one, until a new one comes in. To use no input instead, turn off **Extrapolate Missing Inputs** on the Prediction Manager.

## Tell "released" from "missing"

Without input, every field has its default value. A held key is then `false`, as if the player had let go. If that matters, make the field nullable and keep the last known value in state:

```csharp
public struct SlideInput : IPredictedData
{
    public bool? slide;
    public void Dispose() { }
}

public struct SlideState : IPredictedData<SlideState>
{
    public bool sliding;
    public void Dispose() { }
}

public class PlayerSlide : PredictedIdentity<SlideInput, SlideState>
{
    // Always set it, so null can only mean "missing"
    protected override void GetFinalInput(ref SlideInput input)
        => input.slide = Input.GetKey(KeyCode.LeftControl);

    protected override void Simulate(
        SlideInput input, ref SlideState state, float delta)
    {
        if (input.slide.HasValue)
            state.sliding = input.slide.Value;

        // Use state.sliding from here on
    }
}
```

The player then keeps sliding until new input arrives. Do this only where going on is the better guess. A jump stays a plain `bool`.
