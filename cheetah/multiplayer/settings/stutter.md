---
description: Keep players in the match while a level loads, and keep the game drawing while the match works.
---

# When the game stutters

A game freezes for a moment when it loads something, or when a tick takes longer than a frame.

## Loading takes long

While your game loads a level or compiles shaders, it can freeze for seconds. It sends nothing in that time. If it takes longer than the [timeout](../settings.md), the others can lose this player:

| Who freezes | In a [Consensus](../consensus.md) room | When a player hosts |
|---|---|---|
| A player who joined | Stays in the match and catches up | Is dropped |
| The host | There is no host | Everyone loses the match, or gets [a new host](../where-a-match-is-played/when-the-host-leaves.md) |

**Do the slow work before you open or join a room,** behind a loading screen.

{% tabs %}
{% tab title="Three.js" %}
In Three.js:

```ts
await renderer.compileAsync(scene, camera);
renderer.render(scene, camera);   // the first draw uploads the textures
await Session.open();             // or Session.join(code)
```
{% endtab %}
{% endtabs %}

If that isn't enough, set a longer timeout:

{% tabs %}
{% tab title="Unity" %}
Change **Timeout** in the [match settings](../settings.md), or from a script:

```csharp
PurrRunner.current.timeout = 30;   // seconds. 0: as in the settings
```

**Do you use Lion's `NetworkManager`?** Then the transport's **Timeout In Seconds** counts.
{% endtab %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
Change the timeout in the [match settings](../settings.md).
{% endtab %}
{% endtabs %}

**Did a player lose the match, and you don't know why?** Look at the logs of both machines. A machine that froze for longer than the timeout has a warning that says how long it took.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
## Run the match on its own thread

When a tick takes long, the frame waits for it. The *separate thread* lets your game keep drawing while the match works. Turn it on if the profiler shows that the match holds up your frames.

It has a price: everything you see is one frame later, your own moves too. If your ticks are short, you gain nothing.

Each player can have their own setting, so you can put it in your options menu:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
```csharp
public class ThreadOption : MonoBehaviour
{
    // Your toggle calls this
    public void Set(bool on) => PurrRunner.current.separateThread = on;
}
```

To turn it on for everyone, use **Separate Thread** on your runner, under **Advanced Settings**. It does nothing in a web build.
{% endtab %}
{% tab title="Godot" %}
{% code title="thread_option.gd" %}
```gdscript
extends CheckButton


func _ready() -> void:
	toggled.connect(func(on: bool) -> void: Purr.separate_thread = on)
```
{% endcode %}

To turn it on for everyone, use **Project Settings > Cheetah > Separate Thread**. It does nothing in a web build.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="ThreadOption.cs" %}
```csharp
public partial class ThreadOption : CheckButton
{
    public override void _Ready() => Toggled += on => Session.SeparateThread = on;
}
```
{% endcode %}

To turn it on for everyone, use **Project Settings > Cheetah > Separate Thread**. It does nothing in a web build.
{% endtab %}
{% tab title="Unreal" %}
```cpp
GetGameInstance()->GetSubsystem<UPurrMatch>()->SetSeparateThread(true);
```

It's a Blueprint node too. To turn it on for everyone, use **Project Settings > Plugins > PurrNet Cheetah > Separate Thread**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
Your scripts work as before. A call to `Session` can wait for the tick that is running, so don't make one every frame.
{% endtab %}
{% endtabs %}

## Next

* [Prediction](prediction.md): when other players overshoot or jump.
* [Long work on another thread](../../simulated-code/workers.md): split up slow simulated code.
* [Load, restart and change levels](../../world/scene-loads.md): change the level during a match.
