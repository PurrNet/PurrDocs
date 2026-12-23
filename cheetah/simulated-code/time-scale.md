---
description: Read the match's own clock, and pause, slow down or finish the match the same way on every machine.
---

# The match clock, pausing and slow motion

Simulated code doesn't read this machine's clock. It reads the match's own clock, on `Match`. Every machine sees the same tick number, the same tick length and the same match time, so code that moves things by the clock moves them the same way everywhere.

The match clock also has a time scale. Set it to `0` and the match pauses on every machine, set it back to `1` and it resumes, and anything between `0` and `1` plays it in slow motion. The time scale is part of the match like any simulated field: it is rolled back and replayed with the match, kept in snapshots, and checked every tick.

{% tabs %}
{% tab title="Unity" %}
Unity's own `Time.timeScale` is a separate value. In plain scripts and `[View]` methods it stays this machine's alone, and the match never reads or writes it. Using `UnityEngine.Time.*` in simulated code is refused (`PCS0588`), with a quick fix that rewrites it to `Match.*`.
{% endtab %}

{% tab title="Godot C#" %}
`Godot.Time` is this machine's wall clock. Using `Godot.Time.*` in simulated code is refused (`PCS0588`): read `Match.*` instead.
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: the time scale. Unreal's simulated code can't pause the match or play it in slow motion, and it has no fixed-step or unscaled clocks. It reads three clock values, listed under [Clock members](#clock-members) below. The rest of this page is about the time scale the other engines have.
{% endhint %}
{% endtab %}
{% endtabs %}

## Pausing, slow motion and reading the clock

A pause or slow-motion button should send a [command](commands.md). The command runs on the same tick on every machine, so every machine changes the scale at the same moment.

This clock object has three commands (pause, half speed, resume) and copies every clock value into a field each tick, so you can watch them change:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class MatchClock : SimulatedIdentity
{
    public float step, fixedStep, now, fixedNow, unscaledStep, unscaledNow, rawDt, rawT;
    public float scale = 1f;
    public int ticks;

    [Command]
    public void Pause([Sender] PlayerID sender = default) => Match.timeScale = 0f;

    [Command]
    public void Slow([Sender] PlayerID sender = default) => Match.timeScale = 0.5f;

    [Command]
    public void Resume([Sender] PlayerID sender = default) => Match.timeScale = 1f;

    [Simulate]
    void Sample()
    {
        step = Match.deltaTime;
        fixedStep = Match.fixedDeltaTime;
        now = Match.time;
        fixedNow = Match.fixedTime;
        unscaledStep = Match.unscaledDeltaTime;
        unscaledNow = Match.unscaledTime;
        scale = Match.timeScale;
        ticks = Match.tick;
        rawDt = Match.dt;
        rawT = Match.t;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="match_clock.gd" %}
```gdscript
class_name MatchClock
extends SimulatedIdentity

var step := 0.0
var fixed_step := 0.0
var now := 0.0
var fixed_now := 0.0
var unscaled_step := 0.0
var unscaled_now := 0.0
var clock_scale := 1.0
var ticks := 0
var raw_dt := 0.0
var raw_t := 0.0


func _ready() -> void:
	Simulated.on(tick, _sample)
	Simulated.command(pause).with_sender()
	Simulated.command(slow).with_sender()
	Simulated.command(resume).with_sender()


func pause(_sender: int) -> void:
	Match.time_scale = 0.0


func slow(_sender: int) -> void:
	Match.time_scale = 0.5


func resume(_sender: int) -> void:
	Match.time_scale = 1.0


func _sample(_delta: float) -> void:
	step = Match.delta_time
	fixed_step = Match.fixed_delta_time
	now = Match.time
	fixed_now = Match.fixed_time
	unscaled_step = Match.unscaled_delta_time
	unscaled_now = Match.unscaled_time
	clock_scale = Match.time_scale
	ticks = Match.tick
	raw_dt = Match.dt
	raw_t = Match.t
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="MatchClock.cs" %}
```csharp
public partial class MatchClock : SimulatedIdentity
{
    public float Step, FixedStep, Now, FixedNow, UnscaledStep, UnscaledNow, RawDt, RawT;
    public float Scale = 1f;
    public int Ticks;

    [Command]
    public void Pause([Sender] PlayerID sender = default) => Match.TimeScale = 0f;

    [Command]
    public void Slow([Sender] PlayerID sender = default) => Match.TimeScale = 0.5f;

    [Command]
    public void Resume([Sender] PlayerID sender = default) => Match.TimeScale = 1f;

    [Simulate]
    void Sample()
    {
        Step = Match.DeltaTime;
        FixedStep = Match.FixedDeltaTime;
        Now = Match.Time;
        FixedNow = Match.FixedTime;
        UnscaledStep = Match.UnscaledDeltaTime;
        UnscaledNow = Match.UnscaledTime;
        Scale = Match.TimeScale;
        Ticks = Match.Tick;
        RawDt = Match.Dt;
        RawT = Match.T;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
```ts
import { command, Match, simulate, Simulated, type i32, type Sender } from "@purrnet/cheetah";

export class MatchClock extends Simulated {
    step = 0;
    fixedStep = 0;
    now = 0;
    fixedNow = 0;
    unscaledStep = 0;
    unscaledNow = 0;
    scale = 1;
    ticks: i32 = 0;
    rawDt = 0;
    rawT = 0;

    @command pause(_sender: Sender) { Match.timeScale = 0; }
    @command slow(_sender: Sender) { Match.timeScale = 0.5; }
    @command resume(_sender: Sender) { Match.timeScale = 1; }

    @simulate sample() {
        this.step = Match.deltaTime;
        this.fixedStep = Match.fixedDeltaTime;
        this.now = Match.time;
        this.fixedNow = Match.fixedTime;
        this.unscaledStep = Match.unscaledDeltaTime;
        this.unscaledNow = Match.unscaledTime;
        this.scale = Match.timeScale;
        this.ticks = Match.tick;
        this.rawDt = Match.dt;
        this.rawT = Match.t;
    }
}
```
{% endtab %}
{% endtabs %}

The time scale costs nothing until you use it. Once any simulated code in your game writes the scale, the match starts tracking scaled time, scaled delta, fixed-step time and the unscaled clocks. A game that never writes the scale pays nothing for any of that.

## Clock members

Every engine has the same ten members on `Match`, each in its own casing:

{% tabs %}
{% tab title="Unity" %}
| Member | Type | Meaning |
|---|---|---|
| `Match.deltaTime` | `float` | Tick length times `Match.timeScale`. `0` while paused. The whole step length in physics touch handlers and Unity's `FixedUpdate`. |
| `Match.fixedDeltaTime` | `float` | Length of a tick (and of a fixed step) in seconds, whatever `Match.timeScale` is |
| `Match.time` | `float` | Match time in seconds, scaled by `Match.timeScale` (`fixedTime` on the fixed side) |
| `Match.fixedTime` | `float` | Match time at the last fixed step, in seconds |
| `Match.unscaledDeltaTime` | `float` | Unscaled tick length in seconds (only in a match that sets `Match.timeScale`) |
| `Match.unscaledTime` | `float` | Unscaled match time in seconds (only in a match that sets `Match.timeScale`) |
| `Match.timeScale` | `float` | The match's time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.tick` | `int` | Current tick number, counting from `0` |
| `Match.dt` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match.t` | `float` | Raw seconds since the match started (unscaled) |

`Match.timeSinceLevelLoad`, the match's time since its scene last changed, is covered in [Restarting, the next level, and scenes side by side](../world/scene-loads.md).
{% endtab %}

{% tab title="Godot" %}
| Member | Type | Meaning |
|---|---|---|
| `Match.delta_time` | `float` | Tick length times `Match.time_scale`. `0` while paused. The whole step length in physics touch handlers. |
| `Match.fixed_delta_time` | `float` | Length of a tick (and of a fixed step) in seconds, whatever `Match.time_scale` is |
| `Match.time` | `float` | Match time in seconds, scaled by `Match.time_scale` (`fixed_time` in physics touch handlers) |
| `Match.fixed_time` | `float` | Match time at the last fixed step, in seconds |
| `Match.unscaled_delta_time` | `float` | Unscaled tick length in seconds (only in a match that sets `Match.time_scale`) |
| `Match.unscaled_time` | `float` | Unscaled match time in seconds (only in a match that sets `Match.time_scale`) |
| `Match.time_scale` | `float` | The match's time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.tick` | `int` | Current tick number, counting from `0` |
| `Match.dt` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match.t` | `float` | Raw seconds since the match started (unscaled) |

`Match.time_since_level_load`, the match's time since its scene last changed, is covered in [Restarting, the next level, and scenes side by side](../world/scene-loads.md).

The `delta` your tick function receives (`func _move(delta: float)`) is `Match.delta_time`: the tick's length times the scale, and `0` while paused. Move by it as you would by Godot's `delta`, and the movement follows slow motion and pausing.
{% endtab %}

{% tab title="Godot C#" %}
| Member | Type | Meaning |
|---|---|---|
| `Match.DeltaTime` | `float` | Tick length times `Match.TimeScale`. `0` while paused. The whole step length in physics touch handlers and `FixedUpdate`. |
| `Match.FixedDeltaTime` | `float` | Length of a tick (and of a fixed step) in seconds, whatever `Match.TimeScale` is |
| `Match.Time` | `float` | Match time in seconds, scaled by `Match.TimeScale` (`FixedTime` on the fixed side) |
| `Match.FixedTime` | `float` | Match time at the last fixed step, in seconds |
| `Match.UnscaledDeltaTime` | `float` | Unscaled tick length in seconds (only in a match that sets `Match.TimeScale`) |
| `Match.UnscaledTime` | `float` | Unscaled match time in seconds (only in a match that sets `Match.TimeScale`) |
| `Match.TimeScale` | `float` | The match's time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.Tick` | `int` | Current tick number, counting from `0` |
| `Match.Dt` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match.T` | `float` | Raw seconds since the match started (unscaled) |

`Match.TimeSinceLevelLoad`, the match's time since its scene last changed, is covered in [Restarting, the next level, and scenes side by side](../world/scene-loads.md).
{% endtab %}

{% tab title="Three.js" %}
| Member | Type | Meaning |
|---|---|---|
| `Match.deltaTime` | `f32` | Tick length times `Match.timeScale`. `0` while paused. The whole step length in physics touch handlers. |
| `Match.fixedDeltaTime` | `f32` | Length of a tick (and of a fixed step) in seconds, whatever `Match.timeScale` is |
| `Match.time` | `f32` | Match time in seconds, scaled by `Match.timeScale` (`fixedTime` on the fixed side) |
| `Match.fixedTime` | `f32` | Match time at the last fixed step, in seconds |
| `Match.unscaledDeltaTime` | `f32` | Unscaled tick length in seconds (only in a match that sets `Match.timeScale`) |
| `Match.unscaledTime` | `f32` | Unscaled match time in seconds (only in a match that sets `Match.timeScale`) |
| `Match.timeScale` | `f32` | The match's time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.tick` | `i32` | Current tick number, counting from `0` |
| `Match.dt` | `f32` | Raw length of a tick in seconds (unscaled) |
| `Match.t` | `f32` | Raw seconds since the match started (unscaled) |
{% endtab %}

{% tab title="Unreal" %}
Unreal has three of them, as functions of the `Match` namespace, for simulated code:

| Member | Type | Meaning |
|---|---|---|
| `Match::DeltaTime()` | `float` | A tick's length, in seconds |
| `Match::Time()` | `float` | Seconds since the match began |
| `Match::Tick()` | `int32` | Ticks since the match began |

In a simulated Blueprint graph they are the **Match Delta Time**, **Match Time** and **Match Tick** nodes, under **Cheetah > Match**.

Move by `Match::DeltaTime()` where Unreal code would use `DeltaSeconds`, as the Arena sample's bullet does:

```cpp
void ABullet::Fly()
{
	AddActorWorldOffset(GetActorForwardVector() * Speed * Match::DeltaTime());
	Life--;
	if (Life <= 0) Destroy();
}
```

Called from this machine's own code (`Tick`, a constructor), each gives its default and an error in the Output Log saying it is for simulated code. In `Tick`, use Unreal's own `DeltaSeconds`.
{% endtab %}
{% endtabs %}

## What a pause does

While the scale is `0`:

- Per-tick methods still run, with a scaled delta of `0`.
- Commands and events still arrive, so a command can resume the match.
- The physics step is held.
- Timed waits pause until the match resumes ([Waiting in the match's time](waiting-and-timers.md)).

An integer countdown that subtracts one each tick keeps counting through a pause, because it doesn't use the delta. Guard it yourself. For example, for a lift carrying two crates, handle resume and reset first, then return if the scale is zero before you decrement the lift timer or move either crate. Apply the same guard to any crate that moves in its own tick method.

{% tabs %}
{% tab title="Unity" %}
## A pause menu

This pause menu works for everyone: any player presses Escape, the match stops on every machine, and every machine shows
the panel. It takes two scripts.

The first is simulated. Put it on an object in your scene:

{% code title="MatchPause.cs" %}
```csharp
using PurrNet;
using PurrNet.Cheetah;

public class MatchPause : SimulatedIdentity
{
    public bool paused;

    [Command]
    public void SetPaused(bool pause, [Sender] PlayerID sender = default)
    {
        paused = pause;
        Match.timeScale = pause ? 0f : 1f;
    }
}
```
{% endcode %}

The second is a plain script for the menu itself. It asks the match to pause, and shows what the match says:

{% code title="PauseMenu.cs" %}
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PauseMenu : MonoBehaviour
{
    public MatchPause match;
    public GameObject panel;

    void Update()
    {
        if (Keyboard.current.escapeKey.wasPressedThisFrame) match.SetPaused(!match.paused);
        if (panel.activeSelf != match.paused) panel.SetActive(match.paused);
    }

    public void Resume() => match.SetPaused(false);     // the panel's Resume button
}
```
{% endcode %}

Drag the `MatchPause` object into **Match** and your panel into **Panel**, and have the panel's Resume button call
`PauseMenu.Resume`. Keep the `PauseMenu` script outside the panel, so it still runs while the panel is hidden.

Anything that moves by `Match.deltaTime` now stops, and so does physics. Key presses still arrive, so leave out what a
player shouldn't do while paused:

```csharp
[Simulate, With<Owner>]
void OnTick()
{
    if (Match.timeScale == 0f) return;                  // paused
    if (jump.WasPressedThisFrame()) Jump();
}
```

Start the handlers of input callbacks (`jump.performed += OnJump`) with the same check.

{% hint style="info" %}
Any player can pause and resume here. To allow only some of them, compare `sender` in `SetPaused` before you change
anything.
{% endhint %}

### A menu for one player only

A settings menu shouldn't stop the match for the others. Leave the match alone and turn off this player's game controls
while the menu is open, in a plain script:

```csharp
public void Open()
{
    panel.SetActive(true);
    InputManager.Instance.Controls.Player.Disable();    // this player's keys read as let go
}

public void Close()
{
    panel.SetActive(false);
    InputManager.Instance.Controls.Player.Enable();
}
```

The rest of the match goes on, so the player can still be hit while the menu is open. `InputManager` here is your own
script that holds the [class Unity generates from your input actions](../world/input/keys-and-buttons.md#the-input-systems-actions).
{% endtab %}
{% endtabs %}

## Timing real seconds in slow motion

Scaled time stretches with slow motion. To time something the scale shouldn't stretch, such as slow motion that lasts three real seconds, add up the unscaled delta or compare against the unscaled time:

{% tabs %}
{% tab title="Unity / Three.js" %}
`Match.unscaledDeltaTime` and `Match.unscaledTime`.
{% endtab %}

{% tab title="Godot" %}
`Match.unscaled_delta_time` and `Match.unscaled_time`.
{% endtab %}

{% tab title="Godot C#" %}
`Match.UnscaledDeltaTime` and `Match.UnscaledTime`.
{% endtab %}
{% endtabs %}

The unscaled clocks only exist in a game whose simulated code sets the time scale. Reading them in a game that never does is refused, with an error telling you to use the regular delta and time instead, since there's nothing for them to differ from.

## Limits on the scale

The scale goes from `0` to `1`:

- Negative values, `NaN` and values above `1` written as constants are refused when the game is built.
- At runtime, a value below `0`, `NaN` or above `100` is ignored, and the previous scale is kept.
- A runtime value between `1` and `100` is clamped to `1` for now. Faster than `1` would mean running more than one fixed physics step per tick.

{% tabs %}
{% tab title="Unity / Godot C#" %}
## Finishing a match

When the game reaches its win condition, store the outcome in simulated fields and call `Match.Finish()`. This marks the current tick as the last one.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class Race : SimulatedIdentity
{
    public PlayerID lastPlayer, winner;
    public int remaining, score;

    [Simulate]
    void OnTick()
    {
        if (remaining != 1) return;
        winner = lastPlayer;
        Match.Finish();
        score++;
    }
}
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
public partial class Race : SimulatedIdentity
{
    public PlayerID LastPlayer, Winner;
    public int Remaining, Score;

    [Simulate]
    void OnTick()
    {
        if (Remaining != 1) return;
        Winner = LastPlayer;
        Match.Finish();
        Score++;
    }
}
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
`Finish()` doesn't stop the tick where it is. The score above still increases, and later systems still run. Calling `Finish()` again in the same tick has no further effect. Your game decides ties, and can still change the winner during that tick.

In a hosted game, the server ends the session with the disconnect reason `Ended`, and that includes the hosting player. A guest may never receive the last tick, and a disconnect handler can't rely on the match still being readable. So for a scoreboard or a rematch, don't finish right away: set a round-over flag, stop accepting gameplay input, and keep the match running while players look at the result. Call `Finish()` only when you're ready to close the session.

A correction can undo a predicted finish. Keep the finish rule in the simulation, show the result from [view code](views.md), and validate a competitive result before you grant rewards.

Games split across shards can't use `Match.Finish()`.
{% endtab %}
{% endtabs %}

## Good to know

- **A stalled host can lose match time.** The server runs at most eight ticks per update, in solo play too. At 60 ticks per second, a 600 ms stall makes about 36 ticks due. The host runs eight and can discard the remaining 28 ticks of elapsed time. If only a guest stalls, the host keeps running and the guest can catch up. When you test a stall, measure movement against match ticks, not wall-clock time.
- **A guest may overshoot a pause.** A guest may have predicted movement past the tick where the pause happened, so its displayed position can ease back toward the paused position over several frames. To test whether motion stopped, check the simulated position at verified ticks. Measure the displayed position separately when you want to test smoothing.

{% tabs %}
{% tab title="Unity" %}
- **`WaitForSecondsRealtime`** is accepted only in a game that sets `Match.timeScale`. Otherwise write `WaitForSeconds` (see [Waiting in the match's time](waiting-and-timers.md#coroutines)).
- **Keep it in one assembly.** Put the code that sets `Match.timeScale` and the simulated code that reads the scaled clock in the same assembly.
- **Unity's own scale is separate.** Animations, particles, audio and plain `Update` scripts follow Unity's `Time.timeScale`, not the match's. If you want plain Unity code to follow the match, copy `Match.timeScale` into a `[Local]` field in a `[View, Native]` method.
{% endtab %}
{% endtabs %}

## Next

- [Waiting in the match's time](waiting-and-timers.md): waits and timers that follow the match clock.
- [Commands and ownership](commands.md): how a button reaches the match.
- [What only this machine shows](views.md): showing the match's state, including a paused screen.
