---
description: Play a sound or an effect once when something happens in predicted code, on the owner's screen right away.
---

# Effects and sounds

A client simulates some ticks more than once, so a sound you start in `Simulate` would play several times. A `PredictedEvent` plays it once.

## Play a sound

Create the event in `LateAwake`, and call `Invoke` in `Simulate`:

```csharp
public class Gun : PredictedIdentity<GunInput, GunState>
{
    [SerializeField] private AudioSource shotSound;
    private PredictedEvent onShot;

    protected override void LateAwake()
    {
        onShot = new PredictedEvent(predictionManager, this);
        onShot.AddListener(shotSound.Play);
    }

    protected override void Simulate(
        GunInput input, ref GunState state, float delta)
    {
        state.cooldown -= delta;
        if (!input.fire || state.cooldown > 0)
            return;

        state.cooldown = 0.2f;
        onShot.Invoke();
    }
}
```

It plays right away for the gun's owner. For everyone else it plays when the server has confirmed the shot, so nobody hears one that didn't happen.

{% version range=">=1.4.0" %}

## Pass something along

Give the event the types you want to pass, up to sixteen:

```csharp
private PredictedEvent<Vector3, int> onHit;

protected override void LateAwake()
{
    onHit = new PredictedEvent<Vector3, int>(predictionManager, this);
    onHit.AddListener(ShowHit);
}

private void ShowHit(Vector3 point, int damage)
{
    Instantiate(sparks, point, Quaternion.identity);
}
```

Then call `onHit.Invoke(point, 25)`.

{% endversion %}

{% version range=">=1.4.1" %}

## Play it right away for everyone

Use `PredictedEventMode.View` for an effect that shouldn't wait for the server on any screen, such as an explosion that has to match what you see:

```csharp
onExplode = new PredictedEvent(
    predictionManager, this, PredictedEventMode.View);
```

It plays the first time a client simulates it. If the server then disagrees, the effect has already played.

{% endversion %}

## Show something that lasts

A burning flame or a charging bar isn't an event. Read it from the state in [`UpdateView`](views-and-interpolation.md), and it is right for players who join later too:

```csharp
protected override void UpdateView(BurnState view, BurnState? verified)
{
    flames.SetActive(view.burning);
}
```

## Good to know

* **Only effects belong in the listener.** It is skipped in many ticks, so a state change in it gets lost. Change state next to the `Invoke`.
* **It isn't an RPC.** Every machine raises the event itself, from the same simulated code.
* **The server runs the listeners too,** also without a screen.
* **Without an event,** check `predictionManager.isVerifiedView` in `Simulate`. It is `true` once for each tick, when the server has confirmed it.

## Next

* [Views and interpolation](views-and-interpolation.md): draw your state smoothly in `UpdateView`.
* [Execution order](flow.md): what runs again when the server corrects a client.
