---
description: Turn the C# scripts of your Godot game into simulated scripts.
---

# Convert scripts you already have

You can keep most of your code. Convert your player's script first, then the others one by one.

## Convert a script

1. Change the class it extends to the simulated one, such as `SimulatedCharacterBody3D`. Here are [all of them](../simulated-code/simulated-scripts.md#pick-the-class-to-extend).
2. Move the code of `_PhysicsProcess` to a method with `[Simulate]`.
3. Put lines that only show something inside `View(() => ...)`.
4. Build. Each error says what to write instead, and your IDE offers a fix for many of them.

For example, this script:

{% code title="Runner.cs" %}
```csharp
public partial class Runner : CharacterBody3D
{
    [Export] public float Speed = 5f;
    public int Coins;
    [Export] public Label3D Label;

    public override void _PhysicsProcess(double delta)
    {
        var x = Input.GetAxis("ui_left", "ui_right");
        Velocity = new Vector3(x * Speed, Velocity.Y, 0);
        MoveAndSlide();
    }

    public void Collect()
    {
        Coins++;
        Label.Text = Coins.ToString();
    }
}
```
{% endcode %}

becomes this one:

{% code title="Runner.cs" %}
```csharp
public partial class Runner : SimulatedCharacterBody3D
{
    [Export] public float Speed = 5f;
    public int Coins;
    [Export] public Label3D Label;

    [Simulate]
    void Move()
    {
        var x = Input.GetAxis("ui_left", "ui_right");
        Velocity = new Vector3(x * Speed, Velocity.Y, 0);
        MoveAndSlide();
    }

    public void Collect()
    {
        Coins++;
        View(() => Label.Text = Coins.ToString());
    }
}
```
{% endcode %}

## What to convert

* **Convert what belongs to the match:** players, enemies, shots, doors, pickups, the score and the round's clock.
* **Leave what only shows things:** the HUD, menus, cameras, sounds and particles. Their scripts can read the match.
* **Convert scripts together when they change each other,** such as a coin and the player who collects it.
* **Remove the networking you had.** Every field of a simulated script is already the same for all players.

## Next

* [What each part of Godot becomes](making-scripts-simulated/details.md): timers, tweens, groups, RPCs and more.
* [Spawning](../simulated-code/spawning.md): give each player an object of their own.
* [Player input](../world/input/README.md): see whose keys your script reads.
