---
description: Count taps and held buttons reliably, even when a player's input reaches the server late.
---

# Taps, holds and late input

Count presses and holds the way you mean, even when a player's input reaches the server late.

Most of the time, prediction and rollback hide the delay and you do nothing. A very short tap, or the moment a button is released, needs more care.

## What to do

| You want | Do this |
|---|---|
| One action per press | In the match, check that the button went from up to down |
| To count what really happened | Count from the match's fields or [verified events](../../simulated-code/events.md), not from effects |
| A hold with a longest time | Stop it in the match after a number of *ticks* (fixed steps of the match's time) |
| An action that must never be lost | Send a [command](../../simulated-code/commands.md) |
| Other players' aim or selected tool to keep its last value | Mark the field [absolute](your-own-input.md#how-a-guest-guesses-other-players-input) |

{% tabs %}
{% tab title="Unity" %}
## Hold to charge, release to launch

This launcher charges while the button is held and fires when the player lets go:

{% code title="Launcher.cs" %}
```csharp
public struct ChargeInput : IInput
{
    [Absolute] public bool hold;

    void Sample(in Devices devices)
    {
        hold = devices.keyboard.space.pressed;
    }
}

public class Launcher : SimulatedIdentity
{
    public int chargeTicks, launches;

    [Simulate]
    void Charge(in ChargeInput input)
    {
        if (input.hold) chargeTicks++;
        else if (chargeTicks > 0)
        {
            launches++;
            chargeTicks = 0;
        }
    }
}
```
{% endcode %}

`[Absolute]` tells other machines to keep the button held until they hear that the player let go. Without it, they guess a release after 0.15 seconds and can show a launch that didn't happen.

Don't use `[DontExtrapolate]` here. It makes other machines guess `false` right after each held value, which looks like a release. Each new held value can undo the launch and move it to the next guessed tick. In one two-player test, the guest (the player who joined) heard 350 predicted launches for two confirmed shots. Keep `[DontExtrapolate]` for a one-tick action, such as a jump.

**For a sound that plays only for a confirmed shot**, use a [verified event handler](../../simulated-code/events.md): `[On<Launched>, Local, Verified]`. A predicted sound can still be heard after a rollback undoes the shot.
{% endtab %}
{% endtabs %}

## When an action must always count

Ask whether the action only makes sense at one instant:

* **Yes**, such as a kick at the moment of contact. Keep it in input.
* **No, it can wait.** Send one [command](../../simulated-code/commands.md) per press from your local controls. Check the owner, range and cooldown when the command runs. See [Input or a command](README.md#input-or-a-command).

## Why a short tap can be lost

A tap can reach the server too late, because of network delay or a long frame on the player's machine. If the server has already run those ticks with the button up, the tap can't change them. The player may see a kick that the server never confirms.

A predicted effect can also play more than once during a rollback. That's why you count kicks from the match's fields or verified events, never from effects.

## Why a button can stay held on the server

If the release arrives late, the server keeps using the last input it has. That input says the button is held. Input doesn't time out on the server.

So limit a hold yourself: count ticks in the match and stop at your maximum, even if the button is still held.

## Why another player's hold can flicker

Your machine predicts what other players hold. For an ordinary field, it guesses a release after 0.15 seconds without news. If your machine predicts further ahead than that, you may see a button released while the player still holds it. You may even never see the hold in the predicted view.

To fix it, mark the field absolute when keeping the last value suits the game. Count real releases from verified events.

**To stop the movement but keep the animation**, send the same button in two fields. For example, for a player who paddles a raft:

1. Use an ordinary field for the movement. The raft stops moving forward when the guess runs out.
2. Use an absolute field for the animation. It holds the last pose until the release arrives.

If the animation can wait for the server, use verified start and stop events instead of a second field.

## Details

### A button held when the player spawns

The server can run a player's object before it has input for that tick. Until input arrives, the button reads false. If the next tick reads true, it counts as a press.

To ignore a button that was already held:

1. In your local controls, send false until your own player object is ready and you see the button up on the device.
2. Then send the button normally.
3. Do this again on each spawn.

This also ignores a tap made before that moment.

A counter that starts with `previous = false` and one that waits for a false tick differ only when the very first tick reads true.

### Test two presses

When you test two presses in a row, check that the match read a released tick between them. If you release and press again before the next tick, it can look like one long hold. This happens in solo play too.

## Next

* [Your own input type](your-own-input.md): send your own values, and choose how each field is guessed.
* [Events](../../simulated-code/events.md): hear what the server confirmed.
* [Commands](../../simulated-code/commands.md): send one reliable request.
