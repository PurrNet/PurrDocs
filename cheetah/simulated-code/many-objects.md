---
description: Run one method over many simulated objects, and hold thousands of bullets or units without an object for each.
---

# Many objects and plain data

Most games don't need this page. Read it for one of these:

- One method has to work on several simulated scripts of the same object.
- Your game has thousands of things, such as bullets, and an object for each is too slow.

*Simulated* means part of the match, the same on every machine.

## Code over many objects

{% tabs %}
{% tab title="Unity" %}
Sometimes one piece of logic needs two scripts of the same object. Here a guard can be stunned, and the stun time is in a `Stunnable` script of its own.

Write a static `[Simulate]` method that takes both classes. It runs once each *tick* (a fixed step of the match's time) for every object that has both:

```csharp
public class Guard : SimulatedIdentity
{
    public float speed = 3;

    [Simulate, Before(Stages.Physics)]
    static void Recover(Guard guard, Stunnable stunnable)   // each object with both
    {
        stunnable.secondsLeft = Mathf.Max(0, stunnable.secondsLeft - Match.deltaTime);
    }
}
```

Use this instead of looking up another script of the same object.
{% endtab %}

{% tab title="Godot" %}
Sometimes one piece of logic needs two scripts of the same object. Here a guard can be stunned, and the stun time is in a `Stunnable` script of its own.

- `Stunnable` is a `SimulatedComponent`: a child node that adds data to the node above it.
- `StunSystem` is a `SimulatedSystem`: a script with no state of its own. Its function runs once each *tick* (a fixed step of the match's time) for every node that has the parts it asks for.

Save it as `stun_system.gd`:

```gdscript
class_name StunSystem
extends SimulatedSystem


static func _ready() -> void:
	Simulated.on(Simulated.tick, recover).before(Stages.PHYSICS)


static func recover(guard: Guard, stunnable: Stunnable, delta: float) -> void:   # each node with both
	stunnable.seconds_left = maxf(0.0, stunnable.seconds_left - delta)
```

Use this instead of looking up another script of the same object.
{% endtab %}

{% tab title="Godot C#" %}
Sometimes one piece of logic needs two scripts of the same object. Here a guard can be stunned, and the stun time is in a `Stunnable` script of its own.

Write a static `[Simulate]` method that takes both classes. It runs once each *tick* (a fixed step of the match's time) for every node that has both:

{% code title="Guard.cs" %}
```csharp
public partial class Guard : SimulatedIdentity
{
    public float Speed = 3f;

    [Simulate, Before(Stages.Physics)]
    static void Recover(Guard guard, Stunnable stunnable)   // each node with both
    {
        stunnable.SecondsLeft = Mathf.Max(stunnable.SecondsLeft - Match.DeltaTime, 0f);
    }
}
```
{% endcode %}

Use this instead of looking up another script of the same object.
{% endtab %}

{% tab title="Three.js" %}
Sometimes one piece of logic needs two classes of the same entity (one thing in the match). Here a guard can be stunned, and the stun time is in a `Stunnable` class of its own.

Write a static `@simulate` method that takes both classes. It runs once each *tick* (a fixed step of the match's time) for every entity that has both:

{% code title="guard.ts" %}
```ts
import { before, defineEntity, Match, simulate, Simulated, Stages } from "@purrnet/cheetah";

export class Stunnable extends Simulated {
    secondsLeft = 0;
}

export class Guard extends Simulated {
    speed = 3;

    @simulate @before(Stages.Physics)
    static recover(guard: Guard, stunnable: Stunnable) {     // each entity with both
        stunnable.secondsLeft = Math.max(0, stunnable.secondsLeft - Match.deltaTime);
    }
}

export const StunnedGuard = defineEntity({ guard: Guard, stunnable: Stunnable });
```
{% endcode %}

`defineEntity` makes an entity of several classes. `StunnedGuard.spawn()` makes one with a `Guard` and a `Stunnable`.

Use this instead of looking up another class of the same entity.
{% endtab %}

{% tab title="Unreal" %}
In Unreal, split an Actor into simulated components. Derive each one from `USimulatedComponent`, and give it its own fields and code. These come from Cheetah's own tests:

{% code title="Parts.h" %}
```cpp
// What any Actor may have, with its own code
UCLASS(meta = (BlueprintSpawnableComponent))
class UHealth : public USimulatedComponent
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Health") int32 Hp = 10;
	UPROPERTY() int32 Healed = 0;
	UPROPERTY() int32 Woken = 0;

	SIMULATE(Before = AKnight::March) void Regenerate();
	ON(EarlySpawned) void Wake();
	ON(Harm) void Hurt(const FHarm& Harm);
	ON(Harm, Local) UFUNCTION() void Flash(const FHarm& Harm);
	COMMAND(WithSender) void Cheat(FPlayerID Sender, int32 By);

	void Heal(int32 By);
	bool IsFull() const { return Hp >= 10; }
	virtual void BeginPlay() override { Super::BeginPlay(); Began = Woken; }
	int32 Flashes = 0, Began = 0; // This machine's
};

UCLASS()
class AKnight : public ASimulatedActor
{
	GENERATED_BODY()
public:
	AKnight();
	UPROPERTY(VisibleAnywhere) TObjectPtr<UArmor> Armor;
	UPROPERTY(VisibleAnywhere) TObjectPtr<UPack> Pack;
	UPROPERTY() TObjectPtr<AKnight> Foe;
	UPROPERTY() int32 Ticks = 0;

	SIMULATE() void March();
};
```
{% endcode %}

The Actor makes its components in its constructor: `Armor = CreateDefaultSubobject<UArmor>(TEXT("Armor"));`.

| To reach | Write |
|---|---|
| A component of this Actor | `Armor->Heal(3)` |
| A component of another Actor | `Foe->Armor->Hp = 6` |
| The Actor, from its component | `GetOwner()`, or `GetOwner<AKnight>()`, which gives nullptr for another class |
| Another component of the same Actor | `GetOwner()->FindComponentByClass<UPack>()` |
| Every such component in the match | `Match::FindAll<UHealth>()` |

In Blueprints, make a Blueprint whose parent is **Simulated Component**, and add it to an Actor with **Add**. It works the same way.

A few limits:

- An Actor can have only one component of a class, counting the classes it derives from. A second one gives an error.
- You can't assign the member, and you can't spawn a component alone.
- You can't add or remove a component while the match runs yet.

A component is part of the Actor's own entity, so reading it costs the same as reading the Actor's own fields. A member that holds one always holds this Actor's.
{% endtab %}
{% endtabs %}

## Data with no object

{% tabs %}
{% tab title="Unity" %}
A game with thousands of bullets doesn't need a GameObject for each. The match can hold each bullet as plain data:

1. Put its fields in a struct marked `IComponent`.
2. Make one with `Match.Spawn`.
3. Move them all with a static `[Simulate]` method. It runs for each entity (one thing in the match) that has the components it takes.

```csharp
public struct Bullet : IComponent
{
    public Vector3 position;
    public Vector3 velocity;
}

public class Gun : SimulatedIdentity
{
    [Command, WithOwnership]
    public void Fire() => Match.Spawn(new Bullet { position = transform.localPosition, velocity = transform.forward * 20 });

    [Simulate]
    static void Fly(ref Bullet bullet) => bullet.position += bullet.velocity * Match.deltaTime;   // each bullet
}
```

Nothing shows these bullets yet. Draw them all from one plain script, as below.
{% endtab %}

{% tab title="Godot" %}
The match can hold things such as thousands of bullets as plain data, with no node for each. One script then draws them all.
{% endtab %}

{% tab title="Godot C#" %}
A game with thousands of bullets doesn't need a node for each. The match can hold each bullet as plain data:

1. Put its fields in a struct marked `IComponent`.
2. Make one with `Match.Spawn`.
3. Move them all with a static `[Simulate]` method. It runs for each entity (one thing in the match) that has the components it takes.

```csharp
public struct Bullet : IComponent
{
    public Vector3 Position;
    public Vector3 Velocity;
}

public partial class Gun : SimulatedIdentity
{
    [Command, WithOwnership]
    public void Fire() => Match.Spawn(new Bullet { Position = Position, Velocity = -Basis.Z * 20f });

    [Simulate]
    static void Fly(ref Bullet bullet) => bullet.Position += bullet.Velocity * Match.DeltaTime;   // each bullet
}
```

Nothing shows these bullets yet. Draw them all from one plain script, as below.
{% endtab %}

{% tab title="Three.js" %}
The match can hold things such as thousands of bullets as plain data, with no model for each. One function on the page then draws them all.
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: an entity with no Actor. Each simulated object in Unreal is an Actor.
{% endhint %}

Plain C++ can still read one field of every entity of a class at once, through the game instance's `UPurrMatch` (`CopyTo` and `Read`). These have no Blueprint nodes.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Draw them all at once

This plain script turns each bullet into a matrix. It draws them in groups small enough for Unity's default instancing settings:

```csharp
public class BulletDrawer : MonoBehaviour
{
    public Mesh mesh;
    public Material material;
    Matrix4x4[] at = new Matrix4x4[512];

    void LateUpdate()
    {
        var bullets = Match.FindAll<Bullet>();
        if (at.Length < bullets.Count) System.Array.Resize(ref at, bullets.Count * 2);
        int count = bullets.CopyTo(at, b => Matrix4x4.Translate(b.position));
        for (int start = 0; start < count; start += 511)
            Graphics.RenderMeshInstanced(new RenderParams(material), mesh, 0, at, Mathf.Min(511, count - start), start);
    }
}
```

- `Match.FindAll<Bullet>()` gives this frame's bullets, with the same smoothed values a view sees. Ask for it every frame.
- `CopyTo` fills your array and returns how many it wrote. Use that count for this frame only, because bullets can move to other places in the array as they come and go.

`CopyTo` takes arrays and spans, including `nativeArray.AsSpan()`. Make room for `bullets.Count` elements. You can also copy:

- One field: `bullets.CopyTo(positions, b => b.position)`.
- Whole components: `bullets.CopyTo(buffer)`.

For several fields or a layout of your own, use `Read`. It gives you all the rows in one callback:

```csharp
bullets.Read(rows =>
{
    int i = 0;
    foreach (ref readonly var b in rows)
        at[i++] = Matrix4x4.Translate(b.position);
});
```

Finish with the rows before the callback returns. If you need other components too, ask for them before you call `Read`. A matching unmanaged struct reads directly from the frame.
{% endtab %}

{% tab title="Godot" %}
### Draw them all at once

This script copies every bullet's position into one packed array. Use the component and field names from your game:

```gdscript
var positions := PackedVector3Array()

func _process(_delta: float) -> void:
    var bullets := Purr.find_all("Bullet")
    var count := bullets.copy_to(positions, "position")
    # Upload positions for count instances.
    bullets.read(func(bytes: PackedByteArray, stride: int) -> void:
        # A Vector3 at offset 0, for a Bullet whose first field is position.
        for i in count:
            var x := bytes.decode_float(i * stride)
            # Use x in your own layout.
    )
```

- `Purr.find_all("Bullet")` gives this frame's bullets, with the same smoothed values a view sees. Ask for it every frame.
- `copy_to` replaces the contents of your packed array and returns how many bullets there are. Use that count for this frame only, because bullets can move to other places in the array as they come and go.
- `read` is for a layout of your own. The callback gets a packed byte copy of the rows, and the distance in bytes between them.

`Simulated.find_all(Enemy)` still finds nodes.
{% endtab %}

{% tab title="Godot C#" %}
### Draw them all at once

This plain script copies every bullet's position into one array:

```csharp
public partial class BulletView : Node
{
    Vector3[] positions = new Vector3[512];

    public int Fill()
    {
        var bullets = Match.FindAll<Bullet>();
        if (positions.Length < bullets.Count) System.Array.Resize(ref positions, bullets.Count * 2);
        return bullets.CopyTo(positions, b => b.Position);
    }
}
```

- `Match.FindAll<Bullet>()` gives this frame's bullets, with the same smoothed values a view sees. Ask for it every frame, and reuse the result within the frame.
- `CopyTo` fills your array and returns how many it wrote. Use that count for this frame only, because bullets can move to other places in the array as they come and go.
- Make room for `Count` elements.
- `Read` is for a layout of your own. It sees the same values as `CopyTo`.

For a sequential component with numeric or vector fields, Cheetah copies only its rows across the Godot boundary.
{% endtab %}

{% tab title="Three.js" %}
### Draw them all at once

This function copies every bullet's position into one array. Use the component your game exports:

```ts
import type { Component, Simulation, Vector3 } from "@purrnet/cheetah";

let positions = new Float32Array(0);
export function update(sim: Simulation, Bullet: Component<{ position: Vector3 }>) {
    const bullets = sim.findAll(Bullet);
    if (positions.length < bullets.count * 3) positions = new Float32Array(bullets.count * 6);
    return bullets.copyTo(positions, "position");
}
```

- `sim.findAll(Bullet)` gives this frame's bullets, with the same smoothed values a view sees. Ask for it every frame.
- `copyTo` returns how many bullets there are. Use that count for this frame only, because bullets can move to other places in the array as they come and go.
- A position with three parts needs three numbers in a row for each bullet.

For a layout of your own, use `read`. This example takes the second axis of each position, the height:

```ts
bullets.read(rows => {
    const position = rows.field("position");
    for (let i = 0; i < rows.count; i++) heights[i] = position(i, 1);
});
```

Get the fields once inside `read`, and use them before the callback returns. Neither way makes a model or a JavaScript object for each bullet.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
## Make a game that is all data

A whole game can be plain data. There is no simulated node in the main scene, the code names the first scene, and all systems are static:

```csharp
[assembly: Settings(startScene = typeof(MainScene), title = "MyArena", tickRate = 60, maxPlayers = 4)]

public struct MainScene : IScene { }

public struct PlayerState : IComponent
{
    public Vector3 Position;
    public int Health;
}

[With(typeof(PlayerState))]                             // only a player's entity, whose state isn't read
public struct PlayerRow : IRow
{
    public Entity entity;                               // a row's entity field is named `entity`
    public Owner Owner;
}

public static class ArenaSystems
{
    [On<Events.PlayerJoined>]
    public static void OnJoined(Events.PlayerJoined e, Query<PlayerRow> players)
    {
        foreach (var row in players)
            if (row.Owner.player == e.Player) return;   // they came back, and still have theirs
        Match.Spawn(new PlayerState { Health = 3 }, new Owner { player = e.Player });
    }

    [On<Events.PlayerLeft>]
    public static void OnLeft(Events.PlayerLeft e, Query<PlayerRow> players)
    {
        foreach (var row in players)
            if (row.Owner.player == e.Player) row.entity.Destroy();
    }

    [Simulate]
    public static void Move(ref PlayerState p, in Owner owner, Devices devices)
    {
        if (devices.keyboard.d.pressed) p.Position += Vector3.Right * 8f * Match.DeltaTime;
        if (devices.keyboard.a.pressed) p.Position += Vector3.Left * 8f * Match.DeltaTime;
    }
}
```

Plain nodes draw the match from the frames that `/root/Purr` shows. Connect to `frame_shown`:

```csharp
public partial class ArenaView : Node3D
{
    public override void _Ready() =>
        GetNode("/root/Purr").Connect("frame_shown", Callable.From<GodotObject>(OnFrameShown));

    void OnFrameShown(GodotObject packet)
    {
        foreach (var item in packet.Get("entities").AsGodotArray())
        {
            var components = item.AsGodotDictionary()["components"].AsGodotDictionary();
            if (!components.ContainsKey("PlayerState")) continue;
            var player = components["PlayerState"].AsGodotDictionary();
            var at = player["Position"].AsVector3();
            // place this player's model at `at`
        }
    }
}
```

Each frame gives you:

- Its entities, with their components by name.
- Its events. Their `flags` say whether an event is shown (`& 1`, for effects at once) and whether the server has verified it (`& 2`).
{% endtab %}
{% endtabs %}

## Next

- [Simulated scripts](simulated-scripts.md): classes, fields and ticks.
- [Long work on another thread](workers.md): move slow work away from the tick.
