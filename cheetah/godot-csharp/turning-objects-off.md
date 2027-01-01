---
description: Turn a node off for every player with ProcessMode, hide one on screen, and make a pool.
---

# Turn nodes on and off

Set `ProcessMode` in simulated code to turn a node off for every player. It stays in the match with all its values, and its simulated code doesn't run until it's on again.

To only hide a node, set `Visible` in a [`[View]` method](../simulated-code/views.md) and leave `ProcessMode` alone.

## Turn a node off

```csharp
public partial class Lamp : SimulatedIdentity
{
    [Export] public Lamp Partner;
    public int Ticks;

    [Simulate]
    void Blink()
    {
        Ticks++;
        if (Ticks == 30) ProcessMode = ProcessModeEnum.Disabled;
        if (Ticks == 60 && !Partner.CanProcess())
            Partner.ProcessMode = ProcessModeEnum.Inherit;
    }
}
```

A node that turned itself off can't turn itself on, as its code no longer runs. Another node has to do it.

While a node is off:

* Its simulated code doesn't run, and neither does that of the nodes under it, except those set to Always.
* Events and commands still reach it, and other nodes can use its fields and methods.
* `FindAll` still finds it.
* It's still drawn, as in Godot. Hide it with `Visible`.

{% hint style="info" %}
**The change happens at the end of the tick.** `ProcessMode` reads the new value right away, and `CanProcess()` changes in the next tick.
{% endhint %}

## Make a pool

Turn a node off before you add it, and it waits until you need it:

{% code title="Shot.cs" %}
```csharp
public partial class Shot : SimulatedIdentity
{
    public float Left;

    [Simulate]
    void Fly()
    {
        Position -= Basis.Z * 20f * Match.DeltaTime;
        Left -= Match.DeltaTime;
        if (Left <= 0f)
            ProcessMode = ProcessModeEnum.Disabled;     // back in the pool
    }
}
```
{% endcode %}

{% code title="Gun.cs" %}
```csharp
public partial class Gun : SimulatedIdentity
{
    [Export] public PackedScene ShotScene;

    [On<Events.Spawned>]
    void Fill()
    {
        for (int i = 0; i < 10; i++)
        {
            var shot = ShotScene.Instantiate<Shot>();
            shot.ProcessMode = ProcessModeEnum.Disabled;
            AddSibling(shot);
        }
    }

    [Simulate]
    void Fire()
    {
        if (!Input.IsActionJustPressed("fire")) return;
        foreach (var shot in Match.FindAll<Shot>())
        {
            if (shot.ProcessMode != ProcessModeEnum.Disabled) continue;
            shot.Position = Position;
            shot.Left = 2f;
            shot.ProcessMode = ProcessModeEnum.Inherit;
            break;
        }
    }
}
```
{% endcode %}

## Physics

* **A body that is off leaves the physics.** Nothing touches it, and it doesn't fall. To keep it solid, set its **Disable Mode** in the Inspector to anything but Remove.
* **On again, it's where it was.** A 3D body keeps the speed it had, and a 2D body starts still.
* **A `RayCast3D` or `RayCast2D` that is off** keeps what it last hit.
* **A body you add under a node that is off** isn't turned off with it. Set the body's own `ProcessMode`.

## Good to know

* **A node saved with Process > Mode on Disabled starts off**, with everything under it.
* **`ProcessMode` in local code** turns the node off on that machine only.
* **`ProcessModeEnum.WhenPaused` gives an error** (`PGC0014`). To pause the match, see [Pause and slow motion](../simulated-code/time-scale.md).
* **A `SimulatedComponent` has no `ProcessMode`.** Set it on the node it's under.

## Next

* [Spawn objects](../simulated-code/spawning.md): give each player an object of their own.
* [Show the match on screen](../simulated-code/views.md): play sounds, sparks and the score for each player.
* [Pause and slow motion](../simulated-code/time-scale.md): stop or slow down every wait.
