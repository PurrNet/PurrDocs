---
description: Write a whole Godot C# game as plain data and static methods, and draw it with ordinary nodes.
---

# Make a game that is all data

A whole match can be plain data, with no simulated node. Structs hold the state, static methods change it, and ordinary nodes draw it.

## Write the match

Name the first scene in code, and spawn a `PlayerState` for each player who joins:

{% code title="Arena.cs" %}
```csharp
[assembly: Settings(startScene = typeof(MainScene), title = "MyArena",
    tickRate = 60, maxPlayers = 4)]

public struct MainScene : IScene { }

public struct PlayerState : IComponent
{
    public Vector3 Position;
    public int Health;
}

// Each entity that has a PlayerState, and who owns it
[With(typeof(PlayerState))]
public struct PlayerRow : IRow
{
    public Entity entity;   // This one has to be named `entity`
    public Owner Owner;
}

public static class ArenaSystems
{
    [On<Events.PlayerJoined>]
    public static void OnJoined(
        Events.PlayerJoined e, Query<PlayerRow> players)
    {
        // A player who comes back still has theirs
        foreach (var row in players)
            if (row.Owner.player == e.Player) return;
        Match.Spawn(new PlayerState { Health = 3 },
            new Owner { player = e.Player });
    }

    [On<Events.PlayerLeft>]
    public static void OnLeft(
        Events.PlayerLeft e, Query<PlayerRow> players)
    {
        foreach (var row in players)
            if (row.Owner.player == e.Player) row.entity.Destroy();
    }

    // Runs for each player
    [Simulate]
    public static void Move(
        ref PlayerState p, in Owner owner, Devices devices)
    {
        float step = 8f * Match.DeltaTime;
        if (devices.keyboard.d.pressed) p.Position += Vector3.Right * step;
        if (devices.keyboard.a.pressed) p.Position += Vector3.Left * step;
    }
}
```
{% endcode %}

## Draw it

Connect an ordinary node to `frame_shown` of `/root/Purr`. It gives you each frame's entities, with their components by name:

{% code title="ArenaView.cs" %}
```csharp
public partial class ArenaView : Node3D
{
    public override void _Ready() => GetNode("/root/Purr").Connect(
        "frame_shown", Callable.From<GodotObject>(OnFrameShown));

    void OnFrameShown(GodotObject packet)
    {
        foreach (var item in packet.Get("entities").AsGodotArray())
        {
            var parts = item.AsGodotDictionary()["components"]
                .AsGodotDictionary();
            if (!parts.ContainsKey("PlayerState")) continue;
            var player = parts["PlayerState"].AsGodotDictionary();
            var position = player["Position"].AsVector3();
            // Move this player's model to `position`
        }
    }
}
```
{% endcode %}

The frame also has the match's events. The `flags` of an event have two bits: `1` when it is shown, for effects, and `2` when the server has confirmed it.

## Next

* [Many objects](../simulated-code/many-objects.md): plain data beside ordinary simulated nodes.
* [Draw thousands of objects](../simulated-code/many-objects/draw.md): copy one value of every object.
