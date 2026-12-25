---
description: Run one method over many simulated objects, and hold thousands of bullets or units as plain data without an object for each.
---

# Many objects and plain data

You don't need this page for a normal game. Read it when one method has to work on several simulated scripts together, or when your game has thousands of things, such as bullets, and an object for each would be too slow.

## Code over many objects

Sometimes one piece of logic needs two scripts of the same object, such as a guard and the part that makes it
stunnable. A static tick method that takes several simulated classes runs once for each object that has them all. Use
it in place of looking up another script of the same object.

{% tabs %}
{% tab title="Unity" %}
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
{% endtab %}
{% tab title="Godot" %}
Here a `SimulatedComponent` child (`Stunnable`) adds data to the node above it, and a `SimulatedSystem`, which holds no
state of its own, runs over every node that has the parts its function asks for. Save it as `stun_system.gd`:

```gdscript
class_name StunSystem
extends SimulatedSystem


static func _ready() -> void:
	Simulated.on(Simulated.tick, recover).before(Stages.PHYSICS)


static func recover(guard: Guard, stunnable: Stunnable, delta: float) -> void:   # each node with both
	stunnable.seconds_left = maxf(0.0, stunnable.seconds_left - delta)
```
{% endtab %}
{% tab title="Godot C#" %}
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
{% endtab %}
{% tab title="Three.js" %}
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

`defineEntity` makes an entity of several classes: `StunnedGuard.spawn()` makes one with a `Guard` and a `Stunnable`.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, the parts of one Actor are its simulated components. A component that derives from `USimulatedComponent` is
on the Actor's own entity: a member that holds one is always this Actor's, and reading it costs what the Actor's own
fields do. These come from Cheetah's own tests:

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

The Actor makes them in its constructor, `Armor = CreateDefaultSubobject<UArmor>(TEXT("Armor"));`, and reaches them
through the member: `Armor->Heal(3)`, `Foe->Armor->Hp = 6`. A component reaches its Actor with `GetOwner()` (or
`GetOwner<AKnight>()`, nullptr for another class), and another component of it with
`GetOwner()->FindComponentByClass<UPack>()`. `Match::FindAll<UHealth>()` finds every one in the match.

- An Actor has one component of a class, and of what it derives from: a second is refused.
- The member can't be assigned, and a component isn't spawned alone.
- A Blueprint whose parent is **Simulated Component** works the same way, added to an Actor with **Add**.
- Adding or removing a component while the match runs isn't available yet.
{% endtab %}
{% endtabs %}

## Data with no object

Some things exist in large numbers and need no object of their own in the scene, such as thousands of bullets. The
match can hold them as plain data, and a view draws them all at once.

{% tabs %}
{% tab title="Unity" %}
An entity needs no object. A struct of fields, a component, made with `Match.Spawn` has no GameObject, so a game of
thousands of bullets pays for none. Static tick methods run over the entities that have the components they take, and
plain code reads them each frame to draw them its own way.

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
{% endtab %}
{% tab title="Godot C#" %}
An entity needs no object. A struct of fields, a component, made with `Match.Spawn` has no node, so a game of thousands
of bullets pays for none. Static tick methods run over the entities that have the components they take, and plain code
reads them each frame to draw them its own way.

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
{% endtab %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: an entity with no Actor. Each simulated object in Unreal is an Actor. Plain C++ can read
one field across every entity of a class at once through the game instance's `UPurrMatch` (`CopyTo` and `Read`); these
have no Blueprint nodes.
{% endhint %}
{% endtab %}
{% endtabs %}

### Reading a batch in a view

One view can draw every bullet. Ask for the component each frame to get the same blended values a view would see.
Copy a field into your own buffer for an instanced mesh, or read the batch once to build your own instance data. Rows
can move when entities spawn or disappear, so use the returned count for this frame.

{% tabs %}
{% tab title="Unity" %}
For a position buffer, use `bullets.CopyTo(positions, b => b.position)`. For whole components, use
`bullets.CopyTo(buffer)`. Both accept arrays and spans, including `nativeArray.AsSpan()`. Give the destination room
for `bullets.Count` elements.

The following view converts each row directly into a matrix, then draws in groups small enough for Unity's default
instancing settings:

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

For several fields or a custom layout, read the rows inside one callback. A matching unmanaged struct reads directly
from the frame. Finish before returning, and request any other component batches before entering the callback.

```csharp
bullets.Read(rows =>
{
    int i = 0;
    foreach (ref readonly var b in rows)
        at[i++] = Matrix4x4.Translate(b.position);
});
```
{% endtab %}
{% tab title="Godot" %}
Use the component and field names from the game. The extension packs the field in native code and replaces the
contents of your packed array. For custom packing, `read` hands the callback a packed byte copy of the rows and the
distance in bytes between them. `Simulated.find_all(Enemy)` still finds nodes.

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
{% endtab %}
{% tab title="Godot C#" %}
For a sequential component with numeric or vector fields, `Match.FindAll<Bullet>()` copies just its rows across the
Godot boundary. Reuse that result within the frame. `Read` sees the same snapshot as `CopyTo`. Keep enough space for
`Count` elements in your destination.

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
{% endtab %}
{% tab title="Three.js" %}
Use the component exported by your game. A three-component position needs three consecutive numbers per bullet.
`copyTo` returns the number of bullets. For custom packing, resolve fields once inside `read` and use them before the
callback returns. No model or JavaScript object is created for each bullet.

```ts
import type { Component, Simulation, Vector3 } from "@purrnet/cheetah";

let positions = new Float32Array(0);
export function update(sim: Simulation, Bullet: Component<{ position: Vector3 }>) {
    const bullets = sim.findAll(Bullet);
    if (positions.length < bullets.count * 3) positions = new Float32Array(bullets.count * 6);
    return bullets.copyTo(positions, "position");
}
```

For example, the second axis of each position gives you the heights:

```ts
bullets.read(rows => {
    const position = rows.field("position");
    for (let i = 0; i < rows.count; i++) heights[i] = position(i, 1);
});
```
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
### A game that is all data

A game can be all data: no simulated node in the main scene, its first scene named in code, and its systems static.
Plain nodes draw it from the frames `/root/Purr` shows:

```csharp
[assembly: Settings(startScene = typeof(MainScene), title = "MyArena", tickRate = 60, maxPlayers = 4)]

public struct MainScene : IScene { }

public struct PlayerState : IComponent
{
    public Vector3 Position;
    public int Health;
}

public struct PlayerRow : IRow
{
    public Entity entity;                               // a row's entity field is named `entity`
    public PlayerState Player;
    public Owner Owner;
}

public static class ArenaSystems
{
    [On<Events.PlayerJoined>]
    public static void OnJoined(Events.PlayerJoined e) =>
        Match.Spawn(new PlayerState { Health = 3 }, new Owner { player = e.Player });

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

`frame_shown` hands over each frame's entities, their components by name, and its events, whose `flags` say shown
(`& 1`, for effects at once) and verified by the server (`& 2`):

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
{% endtab %}
{% endtabs %}

## Next

- [Simulated scripts](simulated-scripts.md): classes, fields and ticks.
- [Long work on another thread](workers.md): move slow work away from the tick.
