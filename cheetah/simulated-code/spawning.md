---
description: Make an object for each player, remove it when they leave, give objects owners, find other objects, change parents and teleport.
---

# Spawning, owners and finding objects

Your simulated code can make and destroy objects while the game runs: a character for each player, a projectile, a pickup. You spawn an object once in your code, and it appears on every machine. *Simulated* means part of the match, the same on every machine.

## Give each player an object

When a player joins, make their object and give it to them. They become its *owner*: the player whose input moves it.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/1V-UXE8Xg5U" when="available" %}

**Without code**, use the **Player Spawner** component:

1. Put a simulated class on your player prefab.
2. Add the component to an object in the scene: **Add Component > PurrNet Cheetah > Player Spawner**.
3. Set its **Player Prefab**. You can also add **Spawn Points**, which it uses in turn.
4. Turn on **Despawn On Leave** to remove a player's object when they leave.

**With code**, write your own spawner:

```csharp
public class Arena : SimulatedIdentity
{
    public Player playerPrefab;                          // a prefab, set in the Inspector
    public int joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var player = Instantiate(playerPrefab, new Vector3(joined * 4, 1, 0), Quaternion.identity);
        player.number = joined;                          // its values: the lines right after Instantiate
        player.GiveOwnership(e.player);                  // its owner: their input steers it
        joined++;
    }
}
```

- `[On<Events.PlayerJoined>]` runs `Join` each time a player joins.
- `Instantiate` makes the object from a prefab you set in the Inspector.
- The lines directly after `Instantiate` set the new object's fields.
- `GiveOwnership` makes the player its owner.
{% endtab %}
{% tab title="Godot" %}
{% code title="arena.gd" %}
```gdscript
class_name Arena
extends SimulatedIdentity

@export var player_scene: PackedScene
var joined := 0


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _on_player_joined)


func _on_player_joined(player: int) -> void:
	var p := player_scene.instantiate() as Player        # 1. give it its type
	p.position = Vector3(joined * 4.0, 1.0, 0.0)         # 2. set it up: its place, its fields, its owner
	p.number = joined
	p.give_ownership(player)
	add_child(p)                                         # 3. add it
	joined += 1
```
{% endcode %}

- `Simulated.on(Simulated.player_joined, ...)` runs the function each time a player joins.
- Everything is set on the node before `add_child(p)`: its position, its fields and its owner.
- `give_ownership` makes the player its owner.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Arena.cs" %}
```csharp
public partial class Arena : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;
    public int Joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var player = PlayerScene.Instantiate<Player>();  // 1. give it its type
        player.Position = new Vector3(Joined * 4f, 1f, 0f);   // 2. set it up: its place, its fields, its owner
        player.Number = Joined;
        player.GiveOwnership(e.Player);
        AddChild(player);                                // 3. add it
        Joined += 1;
    }
}
```
{% endcode %}

- `[On<Events.PlayerJoined>]` runs `Join` each time a player joins.
- Everything is set on the node before `AddChild(player)`: its position, its fields and its owner.
- `GiveOwnership` makes the player its owner.
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Arena extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        Player.spawn({                                   // its fields, its place and its owner
            number: Arena.joined,
            position: new Vec3(Arena.joined * 4, 1, 0),
            owner: e.player,
        });
        Arena.joined += 1;
    }
}
```

- `@on(Events.PlayerJoined)` runs `join` each time a player joins.
- `spawn` takes the new object's fields, its position and its owner, all in one call.
{% endtab %}
{% tab title="Unreal" %}
This is the arena of the Unreal sample:

{% code title="Arena.cpp" %}
```cpp
void AArena::Join(FPlayerID Player)
{
	const FVector At = Corner(Joined);
	AHero* Hero = Match::Spawn<AHero>(At, FVector(-At.X, -At.Y, 0).Rotation());
	Hero->Number = Joined;
	Hero->Home = At;
	Hero->GiveOwnership(Player);
	Joined++;
}
```
{% endcode %}

- `Join` runs each time a player joins. It is declared `ON(PlayerJoined) void Join(FPlayerID Player);` in `AArena`, with `UPROPERTY() int32 Joined = 0;`.
- `Match::Spawn` makes the Actor. The lines directly after it set its fields.
- `GiveOwnership` makes the player its owner.
{% endtab %}
{% endtabs %}

The new object is in the match from the end of the *tick*, a fixed step of the match's time. Every machine shows it from then on.

### Set the new object's starting values

{% tabs %}
{% tab title="Unity" %}
**Set the fields on the lines directly after `Instantiate`.** You can set the new object's fields, its transform and its owner there. Don't put any other line between them: that gives an error (PCS0524).

If a value takes a calculation of your own, do it before `Instantiate` and keep the result in a local.

The new object's own `[On<Events.EarlySpawned>]` and `[On<Events.Spawned>]` methods run at the end of the tick, so they see the values you set. Unity's `Awake` runs inside `Instantiate`, before you set them.
{% endtab %}
{% tab title="Godot" %}
**Set everything on the node before you add it.** Always use this order:

1. `instantiate()` the scene.
2. Set the node's position, fields and owner.
3. Add it with `add_child` or `add_sibling`.

The values you set replace the ones saved in the scene's Inspector.

The line that adds the node decides its parent, as in Godot:

| Line | The new node's parent | Its `position` is from |
|---|---|---|
| `add_child(p)` | This node | This node |
| `add_sibling(p)` | This node's parent | The parent |
| `course.add_child(p)`, `course` another simulated node | `course` | `course` |

A child moves with its parent. If a node shouldn't move with its spawner, use `add_sibling`.
{% endtab %}
{% tab title="Godot C#" %}
**Set everything on the node before you add it.** Always use this order:

1. `Instantiate<T>()` the scene.
2. Set the node's position, fields and owner.
3. Add it with `AddChild` or `AddSibling`.

The values you set replace the ones saved in the scene's Inspector.

Keep the three steps together in one block. Decide whether to spawn before you call `Instantiate<T>()`. If a value depends on a condition, compute it first.
{% endtab %}
{% tab title="Three.js" %}
**Set the values in the `spawn` call.** It takes the class's fields, `position`, `rotation`, `owner` and `parent`.

Don't set a field on the line after `spawn`. The new object's fields exist from the end of the tick, so a separate `player.number = 1` would come too early.
{% endtab %}
{% tab title="Unreal" %}
**Set the fields on the lines directly after `Match::Spawn`.** You can set the new Actor's fields, place, scale and owner there. They replace the values from its class or its Blueprint's Details.

You can't use the new Actor in any other way before the end of the tick (PUE0010). Do the rest in an `ON(EarlySpawned)` method of its own.

To spawn a class picked in the Details panel, often a Blueprint of yours, keep it in a `TSubclassOf` field:

```cpp
UPROPERTY(EditAnywhere) TSubclassOf<ARunner> Runner;

ARunner* One = Match::Spawn(Runner, GetActorLocation());
One->GiveOwnership(Player); // Part of the spawn: it needs no null check
```

In a Blueprint, the node is **Match Spawn** (see [Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

## Remove it when they leave

When a player leaves, destroy the object they owned:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Player : SimulatedIdentity
{
    public int number;

    [On<Events.PlayerLeft>]
    void Leave(Events.PlayerLeft e)
    {
        if (owner == e.player) Destroy(gameObject);
    }
}
```

Every player object hears that a player left. The one they owned destroys itself.
{% endtab %}
{% tab title="Godot" %}
{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedIdentity

var number := 0


func _ready() -> void:
	Simulated.on(Simulated.player_left, _on_player_left)


func _on_player_left(player: int) -> void:
	if owner_id == player:
		for board: Scoreboard in Simulated.find_all(Scoreboard):
			board.record_exit()
		queue_free()
```
{% endcode %}

Every player node hears that a player left. The one they owned frees itself.

This example also counts departures in a `Scoreboard`. Put one in the main scene, next to `Arena`:

{% code title="scoreboard.gd" %}
```gdscript
class_name Scoreboard
extends SimulatedIdentity

var departures := 0


func record_exit() -> void:
	departures += 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Player.cs" %}
```csharp
public partial class Player : SimulatedIdentity
{
    public int Number;

    [On<Events.PlayerLeft>]
    void Leave(Events.PlayerLeft e)
    {
        if (OwnerId == e.Player) QueueFree();
    }
}
```
{% endcode %}

Every player node hears that a player left. The one they owned frees itself.
{% endtab %}
{% tab title="Three.js" %}
{% code title="player.ts" %}
```ts
import { Events, on, Simulated, type i32 } from "@purrnet/cheetah";

export class Player extends Simulated {
    number: i32 = 0;

    @on(Events.PlayerLeft) static leave(e: Events.PlayerLeft) {
        for (const player of Player.findAll()) {
            if (player.owner === e.player) player.destroy();
        }
    }
}
```
{% endcode %}

The method looks through all the players and destroys the one the leaving player owned.
{% endtab %}
{% tab title="Unreal" %}
In the Unreal sample, the arena that spawned the heroes removes them:

{% code title="Arena.cpp" %}
```cpp
void AArena::Leave(FPlayerID Player)
{
	for (AHero* Hero : Match::FindAll<AHero>())
	{
		if (Hero->OwnerId == Player) Hero->Destroy();
	}
}
```
{% endcode %}

`Leave` is declared `ON(PlayerLeft) void Leave(FPlayerID Player);`.
{% endtab %}
{% endtabs %}

You destroy any other object the same way. It goes at the end of the tick, on every machine.

{% tabs %}
{% tab title="Unity" %}
- This object: `Destroy(gameObject)`
- Another object: `Destroy(other.gameObject)`
- An `Entity` you hold: `entity.Destroy()`
{% endtab %}
{% tab title="Godot" %}
- This node: `queue_free()`
- Another simulated node: `other.queue_free()`
{% endtab %}
{% tab title="Godot C#" %}
- This node: `QueueFree()`, which is the same as its entity's `Destroy()`
- Another simulated node: `other.QueueFree()`
- An `Entity` you hold: `Destroy(entity)` or `entity.Destroy()`
{% endtab %}
{% tab title="Three.js" %}
- This object: `this.destroy()`
- Another object: `other.destroy()`
{% endtab %}
{% tab title="Unreal" %}
- This Actor: `Destroy()`
- Another Actor: `Other->Destroy()`
- The Actor of a simulated component: `GetOwner()->Destroy()`

You can't use `delete`.
{% endtab %}
{% endtabs %}

Only simulated code can destroy a simulated object. From a HUD or a view method, send a [command](commands.md) that does it.

To play an explosion or a sound as the object goes, hear its destroyed event in a [local handler](events.md#play-a-sound-or-an-effect).

## Owners

Every simulated object can have an owner, one of the players in the match. The owner decides two things:

- **Whose input the object reads.** An object with no owner reads the host's input. See [Input](../world/input/README.md).
- **Who may send its owner-only commands.** See [Commands](commands.md).

{% tabs %}
{% tab title="Unity" %}
| To | Write |
|---|---|
| Read the owner | `owner`, a `PlayerID`. It is `default` for nobody |
| Change the owner, in simulated code | `GiveOwnership(player)`, `RemoveOwnership()` |
| Ask "is this mine?", in a `[View]`, an `[On<T>, Local]` or plain C# | `isOwner` |

`PlayerID` needs `using PurrNet;`, with or without Lion.
{% endtab %}
{% tab title="Godot" %}
| To | Write |
|---|---|
| Read the owner | `owner_id`. It is 0 for nobody |
| Change the owner, in simulated code | `give_ownership(player)`, `remove_ownership()` |
| Ask "is this mine?", in a view or `_process` | `is_owner` |
{% endtab %}
{% tab title="Godot C#" %}
| To | Write |
|---|---|
| Read the owner | `OwnerId`, a `PlayerID`. It is `default` for nobody |
| Change the owner, in simulated code | `GiveOwnership(player)`, `RemoveOwnership()` |
| Ask "is this mine?", in a `[View]`, an `[On<T>, Local]` or `_Process` | `IsOwner` |
{% endtab %}
{% tab title="Three.js" %}
| To | Write |
|---|---|
| Read the owner | `owner`, a `PlayerID`. It is `noPlayer` for nobody |
| Change the owner, in simulated code | `giveOwnership(player)`, `removeOwnership()` |
| Ask "is this mine?", on the page or in an `@local` handler | `isOwner` |
{% endtab %}
{% tab title="Unreal" %}
| To | Write |
|---|---|
| Read the owner | `OwnerId`, an `FPlayerID`. It is `FPlayerID()` for nobody |
| Change the owner, in simulated code | `GiveOwnership(Player)`, `RemoveOwnership()` |
| Ask "is this mine?", in `Tick`, a local handler or plain C++ | `IsOwner()` |

`AActor` already has an `Owner` of its own, so Cheetah's is `OwnerId`.
{% endtab %}
{% endtabs %}

"Is this mine?" has a different answer on each machine, so don't ask it in simulated code. Every machine runs that code and must get the same result. Compare the owner with a player there instead.

To let a player take an object or hand it back, use a [command](commands.md).

### Remember a player

You can keep a player in a field and compare it later. Here a round remembers the first player who joined as its seeker:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class Round : SimulatedIdentity
{
    public PlayerID seeker;                              // the player who seeks
    public bool hasSeeker;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        if (hasSeeker) return;
        seeker = e.player;
        hasSeeker = true;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="round.gd" %}
```gdscript
class_name Round
extends SimulatedIdentity

var seeker: int                                          # the player who seeks
var has_seeker := false


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _on_player_joined)


func _on_player_joined(player: int) -> void:
	if not has_seeker:
		seeker = player
		has_seeker = true
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Round.cs" %}
```csharp
public partial class Round : SimulatedIdentity
{
    public PlayerID Seeker;                              // the player who seeks
    public bool HasSeeker;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        if (HasSeeker) return;
        Seeker = e.Player;
        HasSeeker = true;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="round.ts" %}
```ts
import { Events, noPlayer, on, Simulated, type PlayerID } from "@purrnet/cheetah";

export class Round extends Simulated {
    static seeker: PlayerID = noPlayer;                  // the player who seeks
    static hasSeeker = false;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        if (Round.hasSeeker) return;
        Round.seeker = e.player;
        Round.hasSeeker = true;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Round.h" %}
```cpp
UCLASS()
class ARound : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() FPlayerID Seeker;                        // the player who seeks
	UPROPERTY() bool bHasSeeker = false;

	ON(PlayerJoined) void Join(FPlayerID Player);
};
```
{% endcode %}

{% code title="Round.cpp" %}
```cpp
void ARound::Join(FPlayerID Player)
{
	if (bHasSeeker) return;
	Seeker = Player;
	bHasSeeker = true;
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

In simulated code, a player isn't a number to count with. For a seat or a color, keep a number field of your own.

## Find other objects

Simulated code can ask for every object of a class:

{% tabs %}
{% tab title="Unity" %}
`FindAll<T>()` gives every object of a class.
{% endtab %}
{% tab title="Godot" %}
`Simulated.find_all(T)` gives every node of a script.
{% endtab %}
{% tab title="Godot C#" %}
`FindAll<T>()` gives every node of a class.
{% endtab %}
{% tab title="Three.js" %}
`T.findAll()` gives every object of a class.
{% endtab %}
{% tab title="Unreal" %}
`Match::FindAll<T>()` gives every Actor of a class, or every simulated component of one. In a Blueprint, the node is **Match Find All**.
{% endtab %}
{% endtabs %}

This turret finds the nearest target in reach and hurts it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Turret : SimulatedIdentity
{
    public float reach = 8;

    [Simulate]
    void Shoot()
    {
        Target target = null;
        float best = reach;
        foreach (var t in FindAll<Target>())
        {
            float away = Vector3.Distance(t.transform.localPosition, transform.localPosition);
            if (away >= best) continue;
            best = away;
            target = t;
        }
        if (target != null) target.Hurt(1);             // another object's method
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="turret.gd" %}
```gdscript
class_name Turret
extends SimulatedIdentity

var reach := 8.0


func _ready() -> void:
	Simulated.on(tick, _shoot)


func _shoot(_delta: float) -> void:
	var target: Target = null
	var best := reach
	for t: Target in Simulated.find_all(Target):
		var away := t.position.distance_to(position)
		if away >= best:
			continue
		best = away
		target = t
	if target != null:
		target.hurt(1)                                   # another node's function
```
{% endcode %}

Give the loop variable its type, as in `for t: Target in ...`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Turret.cs" %}
```csharp
public partial class Turret : SimulatedIdentity
{
    public float Reach = 8f;

    [Simulate]
    void Shoot()
    {
        Target target = null;
        float best = Reach;
        foreach (var t in FindAll<Target>())
        {
            float away = t.Position.DistanceTo(Position);
            if (away >= best) continue;
            best = away;
            target = t;
        }
        if (target != null) target.Hurt(1);             // another node's method
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="turret.ts" %}
```ts
import { simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class Target extends Simulated {
    hp: i32 = 10;

    hurt(amount: i32) { this.hp -= amount; }
}

export class Turret extends Simulated {
    reach = 8;

    @simulate shoot() {
        let target: Target | null = null;
        let best = this.reach;
        for (const t of Target.findAll()) {
            const away = t.position.distance(this.position);
            if (away >= best) continue;
            best = away;
            target = t;
        }
        if (target !== null) target.hurt(1);             // another object's method
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Turret.cpp" %}
```cpp
void ATurret::Shoot()                                    // SIMULATE() void Shoot();
{
	ATarget* Target = nullptr;
	float Best = Reach;
	for (ATarget* T : Match::FindAll<ATarget>())
	{
		const float Away = FVector::Dist(T->GetActorLocation(), GetActorLocation());
		if (Away >= Best) continue;
		Best = Away;
		Target = T;
	}
	if (Target) Target->Hurt(1);                         // another Actor's method
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

A variable or field of a simulated class's type names another object. You can read its fields and call its methods. Test it first, because it may be empty or its object may be gone.

### From a HUD or other local code

*Local* code runs only on this machine. It can find objects too, to show them:

{% tabs %}
{% tab title="Unity" %}
In plain C#, find active Unity objects by their simulated class:

```csharp
var targets = UnityEngine.Object.FindObjectsByType<Target>(FindObjectsSortMode.None);
```
{% endtab %}
{% tab title="Godot" %}
Use `Simulated.find_all(Target)` in a HUD's `_process`.
{% endtab %}
{% tab title="Godot C#" %}
Use `Match.FindAll<Target>()` in `_Process` or a plain script.
{% endtab %}
{% tab title="Three.js" %}
Use `sim.entities(Target)` on the page. It gives you the same object each frame while it lives.
{% endtab %}
{% tab title="Unreal" %}
Find them as you find any Actor. The Unreal sample's HUD sends a command to its arena this way:

```cpp
for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
```
{% endtab %}
{% endtabs %}

## Put an object under another

{% tabs %}
{% tab title="Unreal" %}
Attach an Actor to another, and it moves with that Actor. Here a rider climbs onto its seat as soon as it is spawned:

{% code title="Rider.h" %}
```cpp
UCLASS()
class ASeat : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Riders = 0;
};

UCLASS()
class ARider : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TObjectPtr<ASeat> Seat;

	ON(Spawned) void Mount()
	{
		if (!Seat) return;
		AttachToActor(Seat, FAttachmentTransformRules::SnapToTargetNotIncludingScale);
		SetActorRelativeLocation(FVector(0, 0, 100));        // on the seat, from now on
	}
};
```
{% endcode %}

- The parent changes at the end of the tick.
- `KeepWorldTransform` keeps the Actor's place in the level. `KeepRelativeTransform` uses its place as one on the parent. The two `SnapToTarget` rules put it at the parent's own place.
- To take it off again, call `DetachFromActor(FDetachmentTransformRules::KeepWorldTransform)`.
- An Actor whose Purr Body simulates physics isn't carried. Call `SetSimulatePhysics(false)` before you attach it.
- The match has no sockets. Attach a mesh to one in `Tick`.

[Scenes and levels](../world/scenes.md) has more about parents.
{% endtab %}
{% tab title="Unity" %}
Change an object's parent, and it moves with that parent. Here a rider climbs onto its seat as soon as it is spawned:

```csharp
public class Rider : SimulatedIdentity
{
    public Seat seat;

    [On<Events.Spawned>]
    void Mount()
    {
        if (seat == null) return;
        transform.SetParent(seat.transform, false);      // false: keep its place under the new parent
        transform.localPosition = Vector3.up;
    }
}
```

- The parent changes at the end of the tick.
- With `false`, you set the object's place under the new parent. Without it, the object keeps its place in the world.
- To take the object out again, make the same call with `null` as the parent.
{% endtab %}
{% tab title="Godot" %}
Change a node's parent, and it moves with that parent. Here a rider climbs onto its seat as soon as it is spawned:

{% code title="rider.gd" %}
```gdscript
class_name Rider
extends SimulatedIdentity

@export var seat: Seat


func _ready() -> void:
	Simulated.on(spawned, _mount)


func _mount() -> void:
	if seat == null:
		return
	reparent(seat, false)                                # false: keep its place under the new parent
	position = Vector3.UP
```
{% endcode %}

- The parent changes at the end of the tick.
- With `false`, you set the node's place under the new parent. Without it, the node keeps its place in the world.
- To take the node out again, call `reparent(null)`.
- Physics bodies can't be reparented.
{% endtab %}
{% tab title="Godot C#" %}
Change a node's parent, and it moves with that parent. Here a rider climbs onto its seat as soon as it is spawned:

{% code title="Rider.cs" %}
```csharp
public partial class Rider : SimulatedIdentity
{
    [Export] public Seat Seat;

    [On<Events.Spawned>]
    void Mount()
    {
        if (Seat == null) return;
        Reparent(Seat, false);                           // false: keep its place under the new parent
        Position = Vector3.Up;
    }
}
```
{% endcode %}

- The parent changes at the end of the tick.
- With `false`, you set the node's place under the new parent. Without it, the node keeps its place in the world.
- To take the node out again, make the same call with `null` as the parent.
- Physics bodies can't be reparented.
{% endtab %}
{% tab title="Three.js" %}
Change an object's parent, and it moves with that parent. Here a rider climbs onto its seat as soon as it is spawned:

```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";

export class Seat extends Simulated {
    riders: i32 = 0;
}

export class Rider extends Simulated {
    seat: Seat | null = null;

    @on(Events.Spawned) mount() {
        if (this.seat === null) return;
        this.setParent(this.seat, false);                // false: keep its place under the new parent
        this.localPosition = Vec3.up;
    }
}
```

- The parent changes at the end of the tick.
- With `false`, you set the object's place under the new parent. Without it, the object keeps its place in the world.
- To take the object out again, make the same call with `null` as the parent.
- A physics body can't be a parent or a child (PTS0012).
{% endtab %}
{% endtabs %}

## Teleporting

On screen, an object glides from one tick's position to the next. That looks right for walking. After a respawn or a portal, it would slide across the whole level.

{% tabs %}
{% tab title="Unreal" %}
Call `TeleportTo(Location, Rotation)`. The Actor appears at its new place at once:

{% code title="Crate.h" %}
```cpp
UCLASS()
class ACrate : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) FVector Home = FVector::ZeroVector;

	SIMULATE() void Fall()
	{
		if (GetActorLocation().Z > -1000) return;
		TeleportTo(Home, GetActorRotation());
	}
};
```
{% endcode %}

- To move another Actor, call `Other->TeleportTo(...)`.
- An Actor with a Purr Body arrives without pushing what is between, and keeps its speed.
{% endtab %}
{% tab title="Unity" %}
Move the object, then snap it in the same tick. It appears at its new place at once:

```csharp
public class Crate : SimulatedIdentity
{
    public Vector3 home;

    [Simulate]
    void Fall()
    {
        if (transform.localPosition.y > -10) return;
        transform.localPosition = home;
        entity.Snap();
    }
}
```

To snap another object, call `other.entity.Snap()`.
{% endtab %}
{% tab title="Godot" %}
Move the node, then snap it in the same tick. It appears at its new place at once:

{% code title="crate.gd" %}
```gdscript
class_name Crate
extends SimulatedIdentity

var home := Vector3.ZERO


func _ready() -> void:
	Simulated.on(tick, _fall)


func _fall(_delta: float) -> void:
	if position.y > -10.0:
		return
	position = home
	Simulated.snap(self)
```
{% endcode %}

To snap another simulated node, call `Simulated.snap(other)`.
{% endtab %}
{% tab title="Godot C#" %}
Move the node, then snap it in the same tick. It appears at its new place at once:

{% code title="Crate.cs" %}
```csharp
public partial class Crate : SimulatedIdentity
{
    public Vector3 Home;

    [Simulate]
    void Fall()
    {
        if (Position.Y > -10f) return;
        Position = Home;
        Entity.Snap();
    }
}
```
{% endcode %}

To snap another node, call `other.Entity.Snap()`.
{% endtab %}
{% tab title="Three.js" %}
Move the object, then snap it in the same tick. It appears at its new place at once:

```ts
import { simulate, Simulated, Vec3 } from "@purrnet/cheetah";

export class Crate extends Simulated {
    home = Vec3.zero;

    @simulate fall() {
        if (this.position.y > -10) return;
        this.position = this.home;
        this.snap();
    }
}
```

To snap another object, call `other.snap()`.
{% endtab %}
{% endtabs %}

## Details

You don't need these for a first game. Come back when you meet one of these cases.

### Setup that runs only once

Don't use a check such as `age == 0` to find the first tick. When the host plays too, their join is handled at the end of the first tick. A scene object that adds 1 to `age` every tick is then already at `1`, so the check would skip the first player.

Keep a flag in a simulated field instead, and set it when you create the objects. A checkpoint keeps the flag together with those objects.

### More about spawning

{% tabs %}
{% tab title="Unity" %}
- **Prefab fields.** The field can have your class's type (`public Player playerPrefab;`) or be a `GameObject`.
- **Copies.** You can't `Instantiate` an object that is already in the match (PCS0523). Instantiate a prefab asset instead.
- **Saved structs.** You can read a saved struct's field while you set values: `island.stock = saved.stock;`.
- **Your own helpers.** A call such as `island.seed = MakeSeed(x, z);` ends the setup lines, so the field lines after it can give PCS0524 too. Compute the value before `Instantiate`.
{% endtab %}
{% tab title="Godot" %}
**Keeping a reference.** In simulated GDScript, the local that `instantiate()` returns is only for setting up and adding the node. You can't save it in a field (`last_player = p`), before or after you add it (PGD0065). To find that player later:

1. Save its number when you spawn it.
2. On a later tick, loop over `Simulated.find_all(Player)` and compare each player's `number` with the saved one.

**Position and rotation.** The build bakes the scene's nodes, colliders and Inspector values. The root keeps the position and rotation saved in the scene, and you can replace either one alone. For example, take a 2D stamp saved at (36, 22) with a rotation of 0.75 radians. If you set only its position, it keeps the rotation. If you set only its rotation, it stays at (36, 22). Both are local to the parent when a simulated child goes under a simulated parent and neither is a physics body.

**Under a physics body.** A node spawned under a physics body doesn't move with it, because a body moves in the world. The new node stays at the top of the scene, where its `position` put it.

**Why the scoreboard is separate.** `Arena` spawns a `Player`. If `Player` also looked up `Arena`, the two scripts would need each other. That cycle can crash Godot 4.7.2 at exit (see [Testing your game](../testing/README.md)). A separate `Scoreboard` avoids it.

**Handlers that wait.** A `player_joined` or `player_left` handler runs once for each node of its script, and can change that node. One that uses `await` and then changes its node gives an error (`PGD0054`, see [Events](events.md#send-an-event-to-the-whole-match)).
{% endtab %}
{% tab title="Godot C#" %}
**The scene field.** Put `[Export] public PackedScene PlayerScene;` on the node that spawns the player, and assign the scene in the Inspector. Call `PlayerScene.Instantiate<Player>()` or `this.PlayerScene.Instantiate<Player>()`. The build can't follow another node's field, such as `arena.PlayerScene` (PGC0003).

**Keeping a reference.** You can save the new node in a field after you add it. For example, a crane with a `public Cargo Hooked;` field can write `AddSibling(crate); Hooked = crate;` and use `Hooked` on later ticks. Keep setup such as `crate.Position = hookPoint;` before `AddSibling(crate);`. Only C# can do this: GDScript can't save the reference.

**Position and rotation.** The build bakes the scene's nodes, colliders and Inspector values. The root keeps the position and rotation saved in the scene, and you can replace either one alone. For example, take a 2D stamp saved at (36, 22) with a rotation of 0.75 radians. If you set only its position, it keeps the rotation. If you set only its rotation, it stays at (36, 22). Both are local to the parent when a simulated child goes under a simulated parent and neither is a physics body.

**Components in the scene.** When a packed scene spawns, a direct `SimulatedComponent` child shares the root's entity. Leave an exported reference from the root to that component empty. If the child needs an entity of its own (for example, a clue with separate visibility), make it a `SimulatedIdentity` on a Node3D and assign the exported field again in the Inspector.
{% endtab %}
{% tab title="Three.js" %}
You can pass the reference that `spawn` returns into another `spawn` right away.
{% endtab %}
{% tab title="Unreal" %}
- **Place.** `Match::Spawn<AHero>(Location)` also takes a rotation (`FRotator` or `FQuat`), or a whole `FTransform`.
- **Starting values.** The new Actor starts with its class's values: its fields' initializers, what its constructor sets, and a Blueprint's Details.
- **Empty class field.** An empty `TSubclassOf` spawns nothing and gives nullptr.
- **`GetWorld()->SpawnActor`** gives an error in simulated code. Use `Match::Spawn`.
{% endtab %}
{% endtabs %}

### More about owners and players

A player is the same player on every machine, whether you get it from a join, a leave, an owner or a command's sender. Simulated code can store and compare players. Only local code may read a player's number, for example to show "Player 2" or pick a color.

{% tabs %}
{% tab title="Unity" %}
- `isOwner` in simulated code gives an error (PCS0587). Compare `owner` with a player instead.
- `sender.id`, a player's number, is only for a view or plain C# (PCS0586).
- Cheetah supplies `PlayerID` in a standalone project. When PurrNet Lion is installed, Cheetah uses Lion's own type.
{% endtab %}
{% tab title="Godot" %}
- Compare players with `==` and `!=`. For a seat or a color, keep a field such as `var slot: int`.
- Plain scripts read `owner_id`, and fields that hold a player, as integers that start at 1. **0 means nobody.**
- A field becomes a player field when you assign it a player, even if you declared it as an `int`. For example, assign the player from `player_joined` to `second`.
- Start such a field at 0 (`var second := 0`), and wait for `board.second != 0` in a test. A negative value such as `-1` also means nobody and reads back as 0. A test for `board.second != -1` can then pass before the guest arrives.
- `give_ownership` and `remove_ownership` are queued. In the same handler, `owner_id` can still be the previous owner.
- To give a player two nodes, call `give_ownership` on each with the same player: `explorer.give_ownership(player)` and `compass.give_ownership(player)`.
{% endtab %}
{% tab title="Godot C#" %}
- `IsOwner` in simulated code gives an error (PCS0587). Compare `OwnerId` with a player instead.
- You can keep a player in a field or as a `Dictionary` key. Test for nobody with `== default`.
- `PlayerID.Id`, a player's number, gives an error in simulated code (PCS0586).
- Local code can read `player.Id`: a HUD, a `[View]`, an `[On<T>, Local]` or `View(() => ...)`. It is 1 for the first player and 0 for nobody. For example, in a `[View]`: `Badge.Text = IsOwner ? "You" : $"Player {OwnerId.Id}";`.
{% endtab %}
{% tab title="Three.js" %}
- You can read `isOwner` in an instance `@local` event handler, with or without `@verified`.
- In simulated code, compare `this.owner` with the command's sender to check who may act.
{% endtab %}
{% tab title="Unreal" %}
- `IsOwner()` in simulated code gives an error. Compare `OwnerId` with a player instead.
- Compare players with `==` and `!=`, and keep them in a `UPROPERTY`.
- Local code can read a player's number, `Player.Number`, to show it.
- `SIMULATE(WithOwner)` runs a method only for Actors that a player owns.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### More about finding objects

`FindObjectsByType` searches the objects on this machine. To search the match, use `FindAll<Target>()` in simulated code. In plain C#, `Match.FindAll<T>()` is for component structs, such as `struct Bullet : IComponent`.
{% endtab %}
{% tab title="Godot" %}
### More about finding objects

- `size()` counts the nodes, and `is_empty()` tells you there are none.
- To keep some of them, put them in a typed array (`var winners: Array[Target] = []`) inside the loop.
- The order can differ from the scene tree. To fill the lowest free seat, compare a seat number on each free object. Don't take the first one you find.
{% endtab %}
{% tab title="Unreal" %}
### More about finding objects

Each entity of the match is shown by an Actor. That's why local code can use `TActorRange`.
{% endtab %}
{% endtabs %}

### Entities and references

Every simulated object is an *entity*: one thing in the match.

{% tabs %}
{% tab title="Unity" %}
An object's own entity is its `entity`, of type `Entity`. With it you can:

- send it events: `target.Send(...)`
- destroy it: `entity.Destroy()`
- snap it: `entity.Snap()` (see [Teleporting](#teleporting))

To name another object, a field of its class (`public Target target;`) reads better than an `Entity` field. Both work the same way: they stay valid after the object is gone, and test as gone.

If you use a reference to an object that is gone, reads give zeros and changes do nothing. Unity would throw.
{% endtab %}
{% tab title="Godot" %}
A node's own entity is its `entity` (see [What every simulated object has](simulated-scripts.md#members-every-simulated-object-has)).
{% endtab %}
{% tab title="Godot C#" %}
A node's own entity is its `Entity`, of type `Entity`. With it you can:

- send it events: `target.Send(...)`
- destroy it: `entity.Destroy()`
- snap it: `entity.Snap()` (see [Teleporting](#teleporting))

To name another node, a field of its class (`public Target target;`) reads better than an `Entity` field. Both work the same way: they stay valid after the node is gone, and test as gone.
{% endtab %}
{% tab title="Three.js" %}
A field of a simulated class's type (`Target | null`) names another entity.
{% endtab %}
{% tab title="Unreal" %}
A pointer to a simulated Actor names another entity: `UPROPERTY() TObjectPtr<AHero> Shooter;`.

- In simulated code, `if (Other)`, `Other != nullptr` and `IsValid(Other)` are false once that Actor is gone. Test it before you use it.
- In local code, the pointer is the Actor that shows the entity. It is null when no Actor does.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### More about parents

Set the object's place under the parent only when you pass `false`. Without it, that place is worked out when the tick ends.

`transform.parent`, `transform.childCount`, `transform.GetChild(i)` and Unity's searches up and down read the result.
{% endtab %}
{% tab title="Godot" %}
### More about parents

Set the node's place under the parent only when you pass `false`. Without it, that place is worked out when the tick ends.

`reparent(null)` takes the node out from under its simulated parent. It goes to the top of the scene, or back under the plain node it started under.

`get_parent()`, `get_child_count()` and `get_child(i)` read the result.
{% endtab %}
{% tab title="Godot C#" %}
### More about parents

Set the node's place under the parent only when you pass `false`. Without it, that place is worked out when the tick ends. Writing `Position` after `Reparent(p)` in the same block gives an error (PCS0589): write `Reparent(p, false)`.

You can't put a node under a physics body (PGC0007).

`GetParent()`, `GetParent<T>()`, `GetChildCount()`, `GetChild(i)` and `GetChild<T>(i)` read the result.
{% endtab %}
{% tab title="Three.js" %}
### More about parents

Set the object's place under the parent only when you pass `false`. Without it, that place is worked out when the tick ends. Writing `localPosition` after `setParent(p)` in the same block gives an error (PTS0011): write `setParent(p, false)`.

`this.parent` reads the parent. `spawn({ parent, localPosition })` makes an object under another.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Where you can snap

Call `Snap()` directly in a `[Simulate]`, `[On<T>]` or `[Command]` method. In a helper it can give an error (PCS0579). Let the helper calculate the destination, and snap in its caller, right after the move.
{% endtab %}
{% tab title="Godot" %}
### Where you can snap

Call `Simulated.snap` directly in a tick handler or a node's signal handler. Helpers can't snap.

A whole-match handler, such as one for `Simulated.player_joined` or `Events.round_over`, can't snap either. Emit a signal declared on the node, and snap in that signal's `Simulated.on` handler.
{% endtab %}
{% tab title="Godot C#" %}
### Where you can snap

Call `Snap()` directly in a `[Simulate]`, `[On<T>]` or `[Command]` method. In a helper it can give an error (PCS0579). Let the helper calculate the destination, and snap in its caller, right after the move.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Reuse a fixed number of projectiles

Instead of spawning and destroying projectiles, you can keep a fixed pool of them in the scene. This gallery has eight balls:

1. Place eight `Shot` objects in the scene.
2. Give each one a dynamic `PurrRigidbody2D` with **Simulated** off and gravity scale zero.
3. Give each one a circle collider with a bouncy material.
4. Assign the eight shots to the gun's `pool` in the Inspector.
5. Give the gun to its player with `GiveOwnership`.

The gun fires the first shot that isn't in use:

```csharp
public class GalleryGun : SimulatedIdentity
{
    public Shot[] pool;
    public int ammo = 12;
    public int cooldown;

    void Fire(Vector2 origin, Vector2 velocity)
    {
        if (ammo <= 0 || cooldown > 0) return;
        for (int i = 0; i < pool.Length; i++)
        {
            var shot = pool[i];
            if (shot == null) continue;
            if (shot.active) continue;
            shot.Launch(origin, velocity);
            ammo--;
            cooldown = 6;
            return;
        }
        // All eight are busy. Leave ammo and cooldown alone.
    }

    [Simulate]
    void TickGun()
    {
        if (cooldown > 0) cooldown--;
        if (Input.GetKeyDown(KeyCode.Space)) Fire(Vector2.zero, Vector2.up * 10f);
    }
}
```

Each shot tracks its own flight and hit count:

```csharp
public class Shot : SimulatedIdentity
{
    public bool active;
    public int hits;

    public void Launch(Vector2 origin, Vector2 velocity)
    {
        var body = GetComponent<PurrRigidbody2D>();
        body.simulated = true;
        body.position = origin;
        body.linearVelocity = velocity;
        hits = 0;
        active = true;
    }

    [On<Events.Touched2D>]
    void OnCollisionEnter2D(Collision2D collision)
    {
        if (!active) return;
        hits++;
        if (hits >= 4) Recycle();
    }

    public void Recycle()
    {
        active = false;
        var body = GetComponent<PurrRigidbody2D>();
        body.linearVelocity = Vector2.zero;
        body.angularVelocity = 0f;
        body.simulated = false;
    }
}
```

- Call `Recycle()` when a target scores, when the shot expires, and on every shot when the round resets.
- In a `[View]` method, set the sprite's visibility from `active`. Turning off the physics alone leaves the sprite visible.
- The gun reads and changes shots through a reference, which runs on one thread (PCS0902). So a shot already taken this tick can't be handed out twice.

To test a rebound:

1. Fire left at a vertical rail, with room for the ball to bounce back.
2. Wait for `hits` to increase.
3. Wait more ticks for the body's `linearVelocity.x` to become positive, and only then recycle the shot.

Give each wait a deadline. The collision message can be visible before the new velocity, and its `relativeVelocity` describes the approach (see [2D physics](../world/physics-2d/README.md)).
{% endtab %}
{% endtabs %}

## Next

- [Commands](commands.md): let a player take an object, or press a button that changes the match.
- [Events](events.md): tell other objects what happened.
- [Input](../world/input/README.md): read the owner's keys and sticks in a tick.
