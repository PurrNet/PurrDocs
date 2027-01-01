---
description: Show every player the same countdown with a SyncTimer. Start, pause, resume and stop it on the server.
---

# SyncTimer

A SyncTimer is a countdown that every player sees the same way. Use it for a round, a respawn or a cooldown. Each machine counts down itself, and Lion corrects the time every few seconds.

## Start a countdown

```csharp
[SerializeField] private TMP_Text timerText;

private SyncTimer timer = new();

protected override void OnSpawned()
{
    timer.onTimerSecondTick += ShowTime;
    timer.onTimerEnd += OnTimeUp;

    if (isServer)
        timer.StartTimer(30f);
}

private void ShowTime()
{
    timerText.text = timer.remainingInt.ToString();
}

private void OnTimeUp()
{
    timerText.text = "Time's up!";
}
```

`remainingInt` is the time in whole seconds, rounded up. `remaining` is the exact time.

## Control it

Call these on the server:

| Method | What it does |
|---|---|
| `StartTimer(seconds)` | Starts, or starts again |
| `PauseTimer()`, `ResumeTimer()` | Pauses and continues |
| `StopTimer()` | Ends it |

`PauseTimer(true)` and `StopTimer(true)` also send the exact time that is left, so every player shows the same number.

`isRunning` and `isPaused` tell you its state. The events are `onTimerStart`, `onTimerEnd`, `onTimerSecondTick`, `onTimerPaused` and `onTimerResumed`.

## Count at your own speed

With `manualUpdate: true`, the timer only moves when you call `Advance`. Here it runs at half speed:

```csharp
private SyncTimer slowTimer = new(manualUpdate: true);

private void Update()
{
    slowTimer.Advance(Time.deltaTime * 0.5f);
}
```

Every machine has to call it, the server and the players. A negative number counts up.

## Options

| Option | Default | What it does |
|---|---|---|
| `ownerAuth` | `false` | The owner controls the timer, not the server |
| `reconcileInterval` | `3` | Seconds between corrections. A lower number is more exact and sends a little more |
| `manualUpdate` | `false` | You move the timer with `Advance` |
| `ownerOnly` | `false` | Only the owner [gets the timer](../owner-only.md) |

## Next

* [SyncVar](syncvar.md): keep a value, such as the round number.
* [Sync Types](README.md): all of them, and what they share.
