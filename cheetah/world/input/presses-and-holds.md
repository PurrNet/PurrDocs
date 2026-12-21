---
description: What can happen to a tap or a held button on its way to the server, and how to count presses and holds reliably.
---

# Taps, holds and late input

Input travels over the network, so it can arrive late. Most of the time prediction and rollback hide this completely.
At the edges, though, a very short tap or the exact moment a button is released can behave in ways that surprise you.
This page goes through those cases one by one, with what to write so your game counts presses and holds the way you
mean.

The short version:

- Count actions from match state or [verified events](../../simulated-code/events.md), not from predicted effects.
- Detect a press as a change from up to down in the match, and enforce maximum durations in match ticks.
- Use an absolute field for values that should keep their last state, and a command for actions that must always
  count.

## A short tap can disappear from the match

A long frame on the guest can delay sampling even after you submit the press, and network delay can hold up the
sample too. If the server has already run every tick of a kick with the button up, the guest may show a kick that the
server never confirms. A late sample can't change ticks the server already ran.

A predicted effect can also play more than once during a rollback. So count kicks from match state or from
[verified events](../../simulated-code/events.md), never from effects.

## A held button can stay down on the server

If the release arrives late, the server can keep using the last sample it received, which says the button is held.
The 0.15 second timeout and the rules for absolute and unpredicted fields
([how a guest guesses](your-own-input.md#how-a-guest-guesses-other-players-input)) only apply when a guest predicts
another player's input. They don't expire input on the server.

So:

- For one action per press, check in the match for a change from up to down.
- For an action with a maximum duration, enforce that limit in match ticks, even if the player keeps holding the
  button.

## A remote hold can flicker or disappear

When a guest predicts more than 0.15 seconds ahead, the latest predicted tick can show another player releasing a
button even while the samples coming in still say it is held. If every frame stays that far ahead, the guest may never
see the hold in its predicted view at all.

Mark a field absolute when keeping the last value suits the game, such as a selected tool or an aim direction. Count
actual releases from verified events.

For example, a raft can stop predicting forward motion but keep showing the paddle stroke. Copy the same button into
an ordinary field for movement and an absolute field for the animation, and drive movement only from the ordinary
field. The animation then holds the last known pose until the release arrives. If the animation can wait for
confirmation, use verified start and stop events instead of sending a second field.

{% tabs %}
{% tab title="Unity" %}
## Hold to charge, release to launch

Use `[Absolute]` when you compare a held button with a value saved in the simulation and only a real release should
launch. Other machines keep charging until they hear that the player let go.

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

    [Simulate, With(typeof(Owner))]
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

Don't use `[DontPredict]` here. With it, the first guess after a held sample is `false`, which looks like a release to
this code. Each new held sample can undo the launch and move it to the next guessed tick. In one two-player test, the
guest heard 350 predicted launches for two confirmed shots. An ordinary field can do the same after 0.15 seconds. Keep
`[DontPredict]` for a one-tick action such as a jump request.

For a sound that should play only once the shot is confirmed, use a
[verified event handler](../../simulated-code/events.md) (`[On<Launched>, Local, Verified]`). A predicted sound can
still be heard after a rollback undoes the shot.
{% endtab %}
{% endtabs %}

## A guest's first tick can read false while the button is held

The server can run the player's object before it has input for that tick. Until it has a sample, the button reads
false. If the next tick reads true, a counter that starts with `previous = false` and a counter that waits for a false
tick both count a press. They only differ when the very first tick reads true.

To ignore a button that was already held when the player spawned, start with the action disabled in your local
controls. Send false until your own player object is ready and you see the button up on that device, then send the
button normally. Reset this rule on each spawn. A tap before you enable the action is ignored too.

## Testing two presses

When you test two presses in a row, check that the match read a released tick between them. Submitting a release and
pressing again before the next sample can look like one continuous hold, even in solo play.

## When an action must always count

Keep an action in input when it only makes sense at one instant, such as a kick at the moment of contact. For an action
that can wait, send one reliable [command](../../simulated-code/commands.md) per press from your local controls, and
check ownership, range and cooldown when the command runs. See [Input or a command](README.md#input-or-a-command).
