---
description: Draw a curve in the Inspector, such as how a door eases open, and read it in simulated code.
---

# Curves

Draw an `AnimationCurve` in the Inspector, and read it in simulated code with `Evaluate`. Every machine gets the same number. Use one for how hard an engine pulls at each speed, how a door eases open, or how a gun's recoil dies away.

## Read a curve

This turbine gives more power as it heats up, and almost none once it overheats:

```csharp
public class Turbine : SimulatedIdentity
{
    public AnimationCurve powerByHeat =
        AnimationCurve.EaseInOut(0, 0, 100, 1);
    public AnimationCurve whenOverheated =
        AnimationCurve.Constant(0, 100, 0.2f);
    public float heat;
    public float power;

    [Simulate]
    void Run()
    {
        heat = Mathf.Min(heat + 10 * Match.deltaTime, 100);
        var curve = heat >= 100 ? whenOverheated : powerByHeat;
        power = curve.Evaluate(heat);
    }
}
```

A `Gradient` works the same way, for colors.

## Good to know

* **You can't change a curve during the match.** Draw a second one and choose between them, as above.
* **You can create one in code** with `AnimationCurve.Linear`, `EaseInOut`, `Constant`, or `new AnimationCurve(new Keyframe(0, 0), new Keyframe(1, 1))`.
* **A curve can also be in** a `[Serializable]` struct, an array or a [`ScriptableObject`](scriptable-objects.md).

## Next

* [ScriptableObjects](scriptable-objects.md): share one curve between many objects.
* [Timers and waiting](../simulated-code/waiting-and-timers.md): run something over a few seconds.
