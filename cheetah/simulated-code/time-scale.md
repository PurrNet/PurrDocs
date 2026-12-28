---
description: Read the match's time, and pause, slow down or finish the match on every machine at once.
---

# Pause, slow motion and the match clock

The match has its own clock, on `Match`. Use it to move things at the same speed on every machine, and to pause the match or play it in slow motion for everyone.

## Pause and slow down the match

Set the match's time scale:

- `0` pauses the match.
- `1` is full speed.
- Anything between plays it in slow motion.

Change it in a [command](commands.md), which is how a button changes the match. The command runs on the same *tick* (a fixed step of the match's time) on every machine, so everyone pauses at the same moment.

This object has three commands: pause, half speed and resume. It also copies every clock value into a field each tick, so you can watch them change:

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
    public float ClockScale = 1f;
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
        ClockScale = Match.TimeScale;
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
{% tab title="Unreal" %}
{% code title="MatchClock.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "MatchClock.generated.h"

UCLASS()
class AMatchClock : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() float Step = 0;
	UPROPERTY() float FixedStep = 0;
	UPROPERTY() float Now = 0;
	UPROPERTY() float FixedNow = 0;
	UPROPERTY() float UnscaledStep = 0;
	UPROPERTY() float UnscaledNow = 0;
	UPROPERTY() float RawDt = 0;
	UPROPERTY() float RawT = 0;
	UPROPERTY() float Scale = 1;
	UPROPERTY() int32 Ticks = 0;

	COMMAND(WithSender) void Pause(FPlayerID Sender) { Match::SetTimeScale(0); }
	COMMAND(WithSender) void Slow(FPlayerID Sender) { Match::SetTimeScale(0.5f); }
	COMMAND(WithSender) void Resume(FPlayerID Sender) { Match::SetTimeScale(1); }

	SIMULATE() void Sample()
	{
		Step = Match::DeltaTime();
		FixedStep = Match::FixedDeltaTime();
		Now = Match::Time();
		FixedNow = Match::FixedTime();
		UnscaledStep = Match::UnscaledDeltaTime();
		UnscaledNow = Match::UnscaledTime();
		Scale = Match::TimeScale();
		Ticks = Match::Tick();
		RawDt = Match::Dt();
		RawT = Match::T();
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Make a pause menu

With this menu, any player can press Escape. The match stops on every machine, and every machine shows the panel. It takes two scripts.

1. Save this simulated script, and put it on an object in your scene:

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

2. Save this plain script for the menu. It asks the match to pause, and shows the panel while the match is paused:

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

3. Put `PauseMenu` on an object outside the panel, so it still runs while the panel is hidden.
4. Drag the `MatchPause` object into **Match** and your panel into **Panel**.
5. Have the panel's Resume button call `PauseMenu.Resume`.

Anything that moves by `Match.deltaTime` now stops, and so does physics. Key presses still arrive, so skip what a player shouldn't do while paused:

```csharp
[Simulate]
void OnTick()
{
    if (Match.timeScale == 0f) return;                  // paused
    if (jump.WasPressedThisFrame()) Jump();
}
```

Start the handlers of input callbacks (`jump.performed += OnJump`) with the same check.

{% hint style="info" %}
Any player can pause and resume here. To allow only some of them, check `sender` in `SetPaused` before you change anything.
{% endhint %}

### Open a menu for one player only

A settings menu shouldn't stop the match for the others. Leave the match alone, and turn off this player's game controls while the menu is open. Do it in a plain script:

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

The match goes on, so the player can still be hit while the menu is open. `InputManager` here is your own script. It holds the [class Unity generates from your input actions](../world/input/keys-and-buttons.md#the-input-systems-actions).
{% endtab %}
{% tab title="Unreal" %}
## Make a pause menu

With this menu, any player can press Escape. The match stops on every machine, and every machine shows the panel.

1. Put this simulated Actor in the level:

{% code title="MatchPause.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "MatchPause.generated.h"

UCLASS()
class AMatchPause : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(BlueprintReadOnly) bool bPaused = false;

	COMMAND(WithSender) void SetPaused(FPlayerID Sender, bool bPause)
	{
		bPaused = bPause;
		Match::SetTimeScale(bPause ? 0 : 1);
	}
};
```
{% endcode %}

2. Use this class as the level's Player Controller, and set its **Panel Class**:

{% code title="PausePlayer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "EngineUtils.h"
#include "GameFramework/PlayerController.h"
#include "MatchPause.h"
#include "PausePlayer.generated.h"

UCLASS()
class APausePlayer : public APlayerController
{
	GENERATED_BODY()

	UPROPERTY(EditDefaultsOnly) TSubclassOf<UUserWidget> PanelClass;
	UPROPERTY() TObjectPtr<UUserWidget> Panel;
	UPROPERTY() TObjectPtr<AMatchPause> Held;

public:
	virtual void BeginPlay() override
	{
		Super::BeginPlay();
		for (TActorIterator<AMatchPause> It(GetWorld()); It; ++It) Held = *It;
		Panel = CreateWidget(this, PanelClass);
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		if (!Held || !Panel) return;
		if (WasInputKeyJustPressed(EKeys::Escape)) Held->SendCommand<&AMatchPause::SetPaused>(!Held->bPaused);
		if (Held->bPaused == Panel->IsInViewport()) return;
		if (Held->bPaused) Panel->AddToViewport();
		else Panel->RemoveFromParent();
		SetShowMouseCursor(Held->bPaused);
	}

	UFUNCTION(BlueprintCallable) void Resume() { Held->SendCommand<&AMatchPause::SetPaused>(false); }    // the panel's Resume button
};
```
{% endcode %}

3. Have the panel's Resume button call `Resume`.

Anything that moves by `Match::DeltaTime()` now stops, and so does physics. Key presses still arrive. To skip what a player shouldn't do while paused, start the `SIMULATE()` method with `if (Match::TimeScale() == 0) return;`.

To let only some players pause, check `Sender` in the command.

{% hint style="info" %}
Escape ends Play in the editor. Choose another key there, or change the editor's in **Editor Preferences > Keyboard Shortcuts > Stop**.
{% endhint %}
{% endtab %}
{% endtabs %}

## What a pause does

While the scale is `0`:

- Tick methods still run, but the scaled delta is `0`.
- Physics doesn't step.
- Timed waits stop until the match resumes. See [Timers and waiting](waiting-and-timers.md).
- Commands and events still arrive, so a command can resume the match.

An integer countdown that subtracts one each tick keeps counting, because it doesn't use the delta. Check for a pause yourself before you count down.

For example, take a lift that carries two crates. Handle resume and reset first. Then return if the scale is zero, before you count down the lift timer or move either crate. Do the same check in any crate that moves in its own tick method.

## Clock members

{% tabs %}
{% tab title="Unity" %}
Move things by `Match.deltaTime`, and read the time from `Match.time`. You rarely need the others.

| Member | Type | Meaning |
|---|---|---|
| `Match.deltaTime` | `float` | Length of a tick in seconds, times `Match.timeScale`. `0` while paused. In physics touch handlers and Unity's `FixedUpdate`, the whole step length. |
| `Match.time` | `float` | Match time in seconds, scaled by `Match.timeScale` (`fixedTime` on the fixed side) |
| `Match.tick` | `int` | Current tick number, counting from `0` |
| `Match.timeScale` | `float` | The time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.fixedDeltaTime` | `float` | Length of a tick (and of a fixed step) in seconds, whatever `Match.timeScale` is |
| `Match.fixedTime` | `float` | Match time at the last fixed step, in seconds |
| `Match.unscaledDeltaTime` | `float` | Unscaled tick length in seconds (only in a game that sets `Match.timeScale`) |
| `Match.unscaledTime` | `float` | Unscaled match time in seconds (only in a game that sets `Match.timeScale`) |
| `Match.dt` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match.t` | `float` | Raw seconds since the match started (unscaled) |

`Match.timeSinceLevelLoad` is the match's time since its scene last changed. See [Restarting, the next level, and scenes side by side](../world/scene-loads.md).
{% endtab %}

{% tab title="Godot" %}
Your tick function receives `delta` (`func _move(delta: float)`). It is `Match.delta_time`. Move things by it as you would by Godot's `delta`, and they follow slow motion and pauses. You rarely need the others.

| Member | Type | Meaning |
|---|---|---|
| `Match.delta_time` | `float` | Length of a tick in seconds, times `Match.time_scale`. `0` while paused. In physics touch handlers, the whole step length. |
| `Match.time` | `float` | Match time in seconds, scaled by `Match.time_scale` (`fixed_time` in physics touch handlers) |
| `Match.tick` | `int` | Current tick number, counting from `0` |
| `Match.time_scale` | `float` | The time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.fixed_delta_time` | `float` | Length of a tick (and of a fixed step) in seconds, whatever `Match.time_scale` is |
| `Match.fixed_time` | `float` | Match time at the last fixed step, in seconds |
| `Match.unscaled_delta_time` | `float` | Unscaled tick length in seconds (only in a game that sets `Match.time_scale`) |
| `Match.unscaled_time` | `float` | Unscaled match time in seconds (only in a game that sets `Match.time_scale`) |
| `Match.dt` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match.t` | `float` | Raw seconds since the match started (unscaled) |

`Match.time_since_level_load` is the match's time since its scene last changed. See [Restarting, the next level, and scenes side by side](../world/scene-loads.md).
{% endtab %}

{% tab title="Godot C#" %}
Move things by `Match.DeltaTime`, and read the time from `Match.Time`. You rarely need the others.

| Member | Type | Meaning |
|---|---|---|
| `Match.DeltaTime` | `float` | Length of a tick in seconds, times `Match.TimeScale`. `0` while paused. In physics touch handlers and `FixedUpdate`, the whole step length. |
| `Match.Time` | `float` | Match time in seconds, scaled by `Match.TimeScale` (`FixedTime` on the fixed side) |
| `Match.Tick` | `int` | Current tick number, counting from `0` |
| `Match.TimeScale` | `float` | The time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.FixedDeltaTime` | `float` | Length of a tick (and of a fixed step) in seconds, whatever `Match.TimeScale` is |
| `Match.FixedTime` | `float` | Match time at the last fixed step, in seconds |
| `Match.UnscaledDeltaTime` | `float` | Unscaled tick length in seconds (only in a game that sets `Match.TimeScale`) |
| `Match.UnscaledTime` | `float` | Unscaled match time in seconds (only in a game that sets `Match.TimeScale`) |
| `Match.Dt` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match.T` | `float` | Raw seconds since the match started (unscaled) |

`Match.TimeSinceLevelLoad` is the match's time since its scene last changed. See [Restarting, the next level, and scenes side by side](../world/scene-loads.md).
{% endtab %}

{% tab title="Three.js" %}
Move things by `Match.deltaTime`, and read the time from `Match.time`. You rarely need the others.

| Member | Type | Meaning |
|---|---|---|
| `Match.deltaTime` | `f32` | Length of a tick in seconds, times `Match.timeScale`. `0` while paused. In physics touch handlers, the whole step length. |
| `Match.time` | `f32` | Match time in seconds, scaled by `Match.timeScale` (`fixedTime` on the fixed side) |
| `Match.tick` | `i32` | Current tick number, counting from `0` |
| `Match.timeScale` | `f32` | The time scale, get and set. `0` pauses, `1` is full speed, between `0` and `1` slows. `1` when never set. |
| `Match.fixedDeltaTime` | `f32` | Length of a tick (and of a fixed step) in seconds, whatever `Match.timeScale` is |
| `Match.fixedTime` | `f32` | Match time at the last fixed step, in seconds |
| `Match.unscaledDeltaTime` | `f32` | Unscaled tick length in seconds (only in a game that sets `Match.timeScale`) |
| `Match.unscaledTime` | `f32` | Unscaled match time in seconds (only in a game that sets `Match.timeScale`) |
| `Match.dt` | `f32` | Raw length of a tick in seconds (unscaled) |
| `Match.t` | `f32` | Raw seconds since the match started (unscaled) |
{% endtab %}

{% tab title="Unreal" %}
Move things by `Match::DeltaTime()` where you would use `DeltaSeconds`, as the Arena sample's bullet does:

```cpp
void ABullet::Fly()
{
	AddActorWorldOffset(GetActorForwardVector() * Speed * Match::DeltaTime());
	Life--;
	if (Life <= 0) Destroy();
}
```

These are all of them, for simulated code (code that is part of the match):

| Member | Type | Meaning |
|---|---|---|
| `Match::DeltaTime()` | `float` | Tick length times the time scale (0 while paused; whole step length in physics touch handlers) |
| `Match::FixedDeltaTime()` | `float` | Length of a tick (and fixed step) in seconds, whatever the time scale is |
| `Match::Time()` | `float` | Match time in seconds, scaled by the time scale (`FixedTime()` in physics touch handlers) |
| `Match::FixedTime()` | `float` | Match time at the last fixed step in seconds |
| `Match::UnscaledDeltaTime()` | `float` | Unscaled tick length in seconds |
| `Match::UnscaledTime()` | `float` | Unscaled match time in seconds |
| `Match::TimeScale()`, `Match::SetTimeScale(Scale)` | `float` | The match's time scale (`0` pauses, `1` is full speed, `0..1` slows; `1` when never set) |
| `Match::Tick()` | `int32` | Current tick number, counting from `0` |
| `Match::Dt()` | `float` | Raw length of a tick in seconds (unscaled) |
| `Match::T()` | `float` | Raw seconds since the match started (unscaled) |

`Match::TimeSinceLevelLoad()` is the match's time since its level last changed. See [Restarting, the next level, and scenes side by side](../world/scene-loads.md).

In a simulated Blueprint graph, use the nodes under **Cheetah > Match**, such as **Match Delta Time** and **Match Set Time Scale**. `Dt` and `T` are only in C++.

Local code runs only on this machine, such as `Tick` or a constructor. There, these functions give their default value and an error in the Output Log. In `Tick`, use Unreal's own `DeltaSeconds`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Three.js" %}
## Time real seconds in slow motion

Scaled time stretches in slow motion. Some things shouldn't stretch, such as slow motion that lasts three real seconds. For those, add up `Match.unscaledDeltaTime` or compare against `Match.unscaledTime`.

You can only read these in a game whose simulated code sets the time scale. In any other game they give an error: use the regular delta and time, which are the same there.
{% endtab %}

{% tab title="Godot" %}
## Time real seconds in slow motion

Scaled time stretches in slow motion. Some things shouldn't stretch, such as slow motion that lasts three real seconds. For those, add up `Match.unscaled_delta_time` or compare against `Match.unscaled_time`.

You can only read these in a game whose simulated code sets the time scale. In any other game they give an error: use the regular delta and time, which are the same there.
{% endtab %}

{% tab title="Godot C#" %}
## Time real seconds in slow motion

Scaled time stretches in slow motion. Some things shouldn't stretch, such as slow motion that lasts three real seconds. For those, add up `Match.UnscaledDeltaTime` or compare against `Match.UnscaledTime`.

You can only read these in a game whose simulated code sets the time scale. In any other game they give an error: use the regular delta and time, which are the same there.
{% endtab %}
{% tab title="Unreal" %}
## Time real seconds in slow motion

Scaled time stretches in slow motion. Some things shouldn't stretch, such as slow motion that lasts three real seconds. For those, add up `Match::UnscaledDeltaTime()` or compare against `Match::UnscaledTime()`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
## Finish a match

When someone wins, store the result in simulated fields and call `Match.Finish()`. This tick is then the match's last one. To let your server read who won, put it in [the match's result](match-result.md).
{% endtab %}
{% tab title="Unreal" %}
## Finish a match

When someone wins, store the result and call `Match::Finish()`. This tick is then the match's last one.

Put the result in a `USTRUCT` that derives from `FMatchResult`. This race ends when someone has done three laps:

{% code title="Racer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Racer.generated.h"

USTRUCT(BlueprintType)
struct FRaceResult : public FMatchResult
{
	GENERATED_BODY()
	UPROPERTY(BlueprintReadWrite) FPlayerID Winner;
	UPROPERTY(BlueprintReadWrite) TMap<FPlayerID, int32> Laps;
};

USTRUCT() struct FLapDone : public FMatchEvent { GENERATED_BODY() };  // Your finish line sends it to the racer

UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Lap = 0;

	ON(LapDone) void CountLap()
	{
		Lap++;
		Match::Result<FRaceResult>().Laps.Add(OwnerId, Lap);     // The standings, as the match goes on
		if (Lap < 3 || Match::Result<FRaceResult>().Winner != FPlayerID()) return;
		Match::Result<FRaceResult>().Winner = OwnerId;
		Match::Finish();                                         // This tick is the match's last
	}
};
```
{% endcode %}

* **Read the result anywhere.** A widget calls `Match::Result<FRaceResult>()` too, during the match and after it, until this machine's next match starts.
* **The rest of the tick still runs.** Later code can still count a score or change the winner.
* **The match ends for everyone**, the host too, with the disconnect reason `Ended`. The host first waits until every player has the last tick, a second at the most.
* **For a rematch**, don't finish right away. Set a round-over flag, stop taking gameplay input, and finish when you're ready to close the session.
* **Before you grant rewards**, check the result yourself. A player who hosts runs the match on their own machine. [Your server can find out](../multiplayer/check-match.md) who won a Consensus match.

In a Blueprint, use **Set Match Result** in a simulated graph, and **Get Match Result** in any graph.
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
**The rest of the tick still runs.** The score above still goes up, and later methods still run. Your game decides ties, and can still change the winner during that tick. Calling `Finish()` again in the same tick does nothing more.

**Finishing closes the session.** In a hosted game, the server ends the session with the disconnect reason `Ended`, for the hosting player too. A guest may never receive the last tick, and a disconnect handler may no longer be able to read the match.

For a scoreboard or a rematch, don't finish right away:

1. Set a round-over flag and stop accepting gameplay input.
2. Keep the match running while players look at the result.
3. Call `Finish()` when you're ready to close the session.

**A predicted finish can be undone.** Keep the rule that finishes the match in simulated code, and show the result from [view code](views.md). Validate a competitive result before you grant rewards: [your server can find out](../multiplayer/check-match.md) who won a Consensus match.

A game split across shards can't use `Match.Finish()`.
{% endtab %}
{% endtabs %}

## Details

{% tabs %}
{% tab title="Unity" %}
- **Unity's own time scale is separate.** The match never reads or writes `Time.timeScale`. Animations, particles, audio and plain `Update` scripts follow Unity's scale, not the match's. To make plain Unity code follow the match, copy `Match.timeScale` into a `[Local]` field in a `[View, Native]` method.
- **`UnityEngine.Time.*` in simulated code gives an error** (`PCS0588`). A quick fix rewrites it to `Match.*`.
- **Keep it in one assembly.** Put the code that sets `Match.timeScale` in the same assembly as the simulated code that reads the scaled clock.
- **`WaitForSecondsRealtime`** works only in a game that sets `Match.timeScale`. Otherwise write `WaitForSeconds`. See [Coroutines](waiting-and-timers.md#coroutines).
{% endtab %}

{% tab title="Godot C#" %}
- **`Godot.Time.*` in simulated code gives an error** (`PCS0588`). It is the machine's own clock. Read `Match.*` instead.
{% endtab %}
{% tab title="Unreal" %}
- **Unreal's own time dilation is separate.** The match never reads `SetGlobalTimeDilation` or `SetGamePaused`. In simulated code they give an error, and so does `GetWorldDeltaSeconds` (PUE0002). It says which `Match::` call to write.
- **What only shows goes on.** Animations, particles, sound and `Tick` keep running while the match is paused. To make them follow it, keep `Match::TimeScale()` in a field from a `SIMULATE()` method.
- **At half speed, physics steps every other tick**, a full step long.
{% endtab %}
{% endtabs %}

- **The time scale is part of the match.** It is rolled back and replayed like any simulated field, and kept in snapshots.
- **It costs nothing until you use it.** The match tracks scaled and unscaled time only if some simulated code in your game sets the scale.
- **A guest may overshoot a pause.** A guest may have predicted movement past the tick of the pause. What it shows can then ease back over several frames. To test that motion stopped, check the simulated position at verified ticks. To test smoothing, measure the displayed position separately.

- **A stalled host can lose match time.** The server runs at most eight ticks per update, in solo play too. At 60 ticks per second, a 600 ms stall makes about 36 ticks due. The host runs eight and can discard the other 28. If only a guest stalls, the host keeps running and the guest can catch up. When you test a stall, measure movement against match ticks, not real time.

### Limits on the scale

The scale goes from `0` to `1`:

- **Written in the code as a constant**, a negative value, `NaN` or a value above `1` gives an error when you build.
- **While the game runs**, a value below `0`, `NaN` or a value above `100` is ignored, and the scale stays as it was.
- **While the game runs**, a value between `1` and `100` becomes `1` for now. Going faster would need more than one fixed physics step per tick.

## Next

- [Timers and waiting](waiting-and-timers.md): waits that follow the match clock.
- [Commands: changing the match from UI](commands.md): how a button reaches the match.
- [Showing the match on screen](views.md): show a paused screen or a result.
