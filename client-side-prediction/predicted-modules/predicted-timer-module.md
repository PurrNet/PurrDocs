---
description: >-
  Count down in a predicted script with TimerModule, show the remaining time
  and act when it runs out.
---

# Timer module

`TimerModule` counts down in ticks and is rolled back with your script. Use it for a fuse, a round clock or a charging weapon.

## Count down

This bomb starts its fuse when it is spawned and removes itself after five seconds:

```csharp
public struct BombState : IPredictedData<BombState>
{
    public void Dispose() { }
}

public class Bomb : PredictedIdentity<BombState>
{
    [SerializeField] private TMP_Text _label;

    private TimerModule _fuse;

    protected override void LateAwake()
    {
        _fuse = new TimerModule(this);
        _fuse.onTimerEnded += Explode;
        _fuse.onPredictedTimerUpdated_View += ShowTime;
    }

    protected override void SimulationStart() => _fuse.StartTimer(5f);

    // Runs in the simulation: change state here
    private void Explode() => hierarchy.Delete(this);

    // Runs in the view: show it here
    private void ShowTime(float left) => _label.text = left.ToString("F1");
}
```

{% hint style="warning" %}
`onTimerEnded` can run again when the client replays that tick. For a sound or an explosion effect, use a [Predicted Event](../effects-and-sounds.md).
{% endhint %}

## Count by hand

With `manualTick`, the timer only moves when you tell it to. This weapon charges while a button is held:

```csharp
public struct ChargeInput : IPredictedData
{
    public bool charge;
    public void Dispose() { }
}

public class ChargedWeapon : PredictedIdentity<ChargeInput, BombState>
{
    private TimerModule _charge;

    protected override void LateAwake()
        => _charge = new TimerModule(this, manualTick: true);

    protected override void SimulationStart() => _charge.StartTimer(2f);

    protected override void Simulate(
        ChargeInput input, ref BombState state, float delta)
    {
        if (input.charge) _charge.TickTimer(-delta);
    }
}
```

## Members

| Member | What it does |
| --- | --- |
| `StartTimer(float time)` | Starts the timer, or starts it over. |
| `StopTimer(bool silent = false)` | Stops it. This also raises `onTimerEnded`, unless `silent` is `true`. |
| `TickTimer(float amount)` | Adds an amount. Use `-delta` to count down and `delta` to count up. |
| `remaining` | The time left, or 0 when it isn't running. |
| `isTimerRunning` | Whether it is running. |
| `predictedViewTimer`, `verifiedViewTimer` | The time to show, as predicted here or as confirmed by the server. |
| `onTimerEnded` | Raised in the simulation when the time reaches 0. |
| `onPredictedTimerUpdated_View`, `onVerifiedTimerUpdated_View` | Raised in the view when the time to show changes. |
