---
description: The common errors of simulated scripts, and how to fix them.
---

# Fix common errors

If you write something the match can't run, you get an error at that line before the game starts. The error also says what to write instead. These are the common ones.

{% tabs %}
{% tab title="Unity" %}
| What you wrote | What to do |
|---|---|
| A plain script, `Update` or `OnDestroy` changes a shared field (PCS0506) | Send a [command](../commands.md), or make the field `[Local]` |
| A plain script calls a `[Simulate]`, `[On<T>]` or `[View]` method (PCS0507) | Call a `[Command]` instead |
| Simulated code plays a sound or uses an `Animator` (PCS0548) | Put that line in a view: `View(() => Flash());` |
| Simulated code reads `isOwner` (PCS0587) | Compare `owner` with a player. `isOwner` is for views and plain scripts |
| `[Simulate]` or `[On<T>]` on `Update`, `Awake` or `Start` (PCS0584) | Give the method its own name. Your IDE's quick fix does it for you |
| A constructor (PCS0503) | Set starting values on the fields, or in `[On<Events.EarlySpawned>]` |
| A generic class (PCS0500) | Write one class per type, and share code in a [base class](../inheritance.md) |
| Two script classes in one file (PCS0526) | Move each to its own file, named after it |

## `Match` or `Math` is ambiguous (CS0104)

Some of Cheetah's names also exist in .NET. In a plain script, say which one you mean at the top of the file:

```csharp
using Match = PurrNet.Cheetah.Match;
using Math = System.Math;
```

The same works for `using Button = UnityEngine.UI.Button;`.
{% endtab %}
{% tab title="Godot" %}
| What you wrote | What to do |
|---|---|
| `_process`, `_exit_tree` or a plain script changes the match (PGD0099) | Send a [command](../commands.md) |
| Simulated code calls a function that shows something, or one that starts with `_` (PGD0021) | Put the call in a view: `Simulated.view(func(): _flash())`. If the function is part of the match, remove the `_` from its name |
| Simulated code uses a field that starts with `_` (PGD0074) | That field is local. Remove the `_` to share it |
| `_tick` or `_on_<signal>` has no mark (PGD0097) | Write `#@simulate` or `#@on(<signal>)` on the line above it |
| An untyped `Array` or `Dictionary` (PGD0005, PGD0008) | Give it an element type: `Array[int]` |
| Simulated code changes a constant array or dictionary (PGD0031) | Change a copy (`COSTS.duplicate()`), or make it a typed field |

## A node field is empty in a scene you wrote by hand

If you write the `.tscn` yourself, an exported node needs its path, and its name in `node_paths`:

```
[node name="Bell" type="Node3D" parent="." node_paths=PackedStringArray("tower")]
script = ExtResource("1")
tower = NodePath("../Tower")
```

If you drag the node in the Inspector, Godot writes both for you.
{% endtab %}
{% tab title="Godot C#" %}
| What you wrote | What to do |
|---|---|
| `_Process`, `_ExitTree` or a plain script changes a shared field (PCS0506) | Send a [command](../commands.md), or make the field `[Local]` |
| Simulated code plays an animation or a sound (PCS0548) | Put that line in a view: `View(() => Flash());` |
| Simulated code reads `IsOwner` (PCS0587) | Compare `OwnerId` with a player. `IsOwner` is for views and plain scripts |
| `[Simulate]` or `[On<T>]` on one of Godot's own methods (PGC0001) | Give the method its own name |
| `RotateY()` in simulated code | Add radians to the rotation: `Rotation += new Vector3(0f, TurnSpeed * Match.DeltaTime, 0f);` |

## A node jumps back after you move it

A plain script that sets a simulated node's `Position` only moves it on this machine's screen. Send a [command](../commands.md), and change the position there.

## GDScript reads `OwnerId` as null

Godot can't pass a `PlayerID` to GDScript. Copy its number to a local field, and read `player.get("Seat")`:

```csharp
[Local] public long Seat;

[View]
void ShowSeat() => Seat = unchecked((long)OwnerId.Id);
```

`player.get("IsOwner")` works as it is.

## A node field is empty in a scene you wrote by hand

If you write the `.tscn` yourself, an exported node needs its path, and its name in `node_paths`:

```
[node name="Bell" type="Node3D" parent="." node_paths=PackedStringArray("Tower")]
script = ExtResource("1")
Tower = NodePath("../Tower")
```

If you drag the node in the Inspector, Godot writes both for you.
{% endtab %}
{% tab title="Three.js" %}
| What you wrote | What to do |
|---|---|
| `new Enemy()` | Write `Enemy.spawn({ ... })` ([Spawning](../spawning.md)) |
| The page or a view changes the match (PTS0007) | Send a [command](../commands.md) |
| Simulated code calls a method that shows something (PTS0007) | Put the call in a view: `View(() => this.flash())` |
| Simulated code uses the page or a sound (PTS0003) | Put the line in a [View](../views.md) |

## It faces or steers the wrong way

* **Forward is +Z**, up is +Y and right is +X. If your model's nose points along -Z, turn the mesh half a turn inside the model.
* **`Quat.euler(x, y, z)` takes radians.** A positive turn around Y turns forward toward +X.
* **To face a direction,** use `Quat.lookRotation(direction)`.
* **A chase camera that looks along +Z** shows +X on the left. Subtract from the Y angle to steer right.
{% endtab %}
{% tab title="Unreal" %}
| What you wrote | What to do |
|---|---|
| `Tick`, `BeginPlay` or a local handler changes the match (PUE0006) | Send a [command](../commands.md) |
| `EndPlay` changes the match (PUE0006) | Do it in an `ON(Destroyed)` method |
| Simulated code calls a method that shows something (PUE0006) | Mark that method `VIEW_CALL()` ([Views](../views.md)) |
| Simulated code reads a field without `UPROPERTY` (PUE0006) | That field is local. Add `UPROPERTY` to share it |
| `ON(Spawned, Local)` or `ON(Destroyed, Local)` | Override `BeginPlay` or `EndPlay` instead |
| Simulated code reads `IsOwner()` (PUE0002) | Use `SIMULATE(WithOwner)`, or compare `OwnerId` with a player |

## Use the match's version in simulated code

| Instead of | Write |
|---|---|
| `SpawnActor`, `new` | `Match::Spawn<AClass>(Location)` ([Spawning](../spawning.md)) |
| `GetWorld()->GetTimeSeconds()` | `Match::Time()` |
| `GetWorld()->GetDeltaSeconds()` | `Match::DeltaTime()` |
| `FMath::RandRange`, `FMath::FRand` | `Match::RandRange`, `Match::FRand` ([Random numbers](../random.md)) |
| `UGameplayStatics::SetGamePaused` | `Match::SetTimeScale(0)` ([Time scale](../time-scale.md)) |
| `HasAuthority()`, `GetNetMode()` | Nothing. Every machine runs this code, so remove the check |
| A `static` variable | A `UPROPERTY`, or a `constexpr` outside the class |

`GetWorldTimerManager()` works as it is. In simulated code, its timers count the match's time.
{% endtab %}
{% endtabs %}

## Next

* [Simulated scripts](../simulated-scripts.md): shared and local fields.
* [What a field can hold](field-types.md): the types you can store.
