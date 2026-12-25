---
description: Make an object for each player, remove it when they leave, give objects owners, find other objects, change parents and teleport.
---

# Spawning, owners and finding objects

Most games make objects while they run: a character for each player who joins, a projectile, a pickup. In Cheetah the
match's code makes and destroys the match's objects, and it does so the same way on every machine. What it makes is in
the match from the end of the tick, and every machine shows it from then on.

This page starts with the most common case, an object for each player, and then covers owners, finding other
objects, changing an object's parent and teleporting.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: changing an Actor's parent in the match, and snapping an Actor that teleports so it
doesn't glide. An Actor attached to another in the level starts where it is, attached to nothing in the match.
{% endhint %}
{% endtab %}
{% endtabs %}

## An object for each player

Hear each player join, make their object, and give it to them. Giving it to them makes them its owner, so their input
steers it (see [Owners](#owners)).

{% tabs %}
{% tab title="Unity" %}
The **Player Spawner** component does this without code. Add it to an object in the scene (**Add Component > PurrNet
Cheetah > Player Spawner**), give it a **Player Prefab** and, if you like, **Spawn Points**, which it uses in turn. The
prefab needs a simulated class on it. **Despawn On Leave** removes a player's object when they leave.

To do more than that, write your own:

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

`Join` is declared `ON(PlayerJoined) void Join(FPlayerID Player);` in `AArena`, with `UPROPERTY() int32 Joined = 0;`.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
When the host plays too, the match handles that player's join at the end of the first tick. If a scene object
increments `age` from zero every tick, its join handler already sees `1`, so a check for `age == 0` would skip the
first player. For setup that should happen only once, store a flag in the match and set it when you create the
objects. A checkpoint keeps the flag alongside those objects.
{% endhint %}

### Setting up the new object

How you give the new object its starting values depends on your engine.

{% tabs %}
{% tab title="Unity" %}
`Instantiate` takes a prefab set in the Inspector (`public Player playerPrefab;`, or a `GameObject` field). The lines
right after it that set the new object's fields and its transform are what it is made with. A line of anything else
between them is an error that says so.

The new object's `[On<Events.EarlySpawned>]` and `[On<Events.Spawned>]` methods run at the end of the tick, after those
lines. (Unity runs `Awake` inside `Instantiate`, before them.)

You can read a saved struct field here (`island.stock = saved.stock;`). If a value needs a helper you wrote, compute it
before `Instantiate` and assign the local afterwards. A call such as `island.seed = MakeSeed(x, z);` ends the
initializer sequence, so PCS0524 can also appear on the field assignments that follow.

An object of the match can't be copied: `Instantiate` of one is refused (PCS0523). Instantiate a prefab asset instead.
{% endtab %}
{% tab title="Godot" %}
The build bakes the scene's nodes, colliders and Inspector values. Set the new node's initial values between
instantiating it and adding it: they override the Inspector values.

The root keeps the position and rotation saved in the packed scene. Setting only its position keeps its rotation, and
setting only its rotation keeps its position. When you add a simulated child to a simulated parent and neither is a
physics body, both values are local to that parent. For example, a 2D stamp saved at (36, 22) with a rotation of 0.75
radians keeps that rotation when you override only its position. If you override only the rotation, its local offset
stays (36, 22).

In simulated GDScript, the local returned by `instantiate()` is only for setting up and adding the node. You can write
`p.number = joined` before adding it. You can't save the node itself in a field (`last_player = p`), either before or
after `add_child(p)` or `add_sibling(p)` (PGD0065).

To find that player later, save its number when you spawn it. On a later tick, loop over
`Simulated.find_all(Player)` and compare each player's `number` with the saved number.

Where the new node goes is decided by the line that adds it, as in Godot:

| Line | The new node's parent | Its `position` is from |
|---|---|---|
| `add_child(p)` | This node | This node |
| `add_sibling(p)` | This node's parent | The parent |
| `course.add_child(p)`, `course` another simulated node | `course` | `course` |

A node spawned under another moves with it. Under a physics body it doesn't: a body moves in the world, so the new node
stays at the top of the scene, where its `position` put it.
{% endtab %}
{% tab title="Godot C#" %}
The build bakes the scene's nodes, colliders and Inspector values. Set the new node's initial values between
instantiating it and adding it: they override the Inspector values.

The root keeps the position and rotation saved in the packed scene. Setting only its position keeps its rotation, and
setting only its rotation keeps its position. When you add a simulated child to a simulated parent and neither is a
physics body, both values are local to that parent. For example, a 2D stamp saved at (36, 22) with a rotation of 0.75
radians keeps that rotation when you override only its position. If you override only the rotation, its local offset
stays (36, 22).

Put `[Export] public PackedScene PlayerScene;` on the node that spawns the player and assign the scene in the
Inspector. Call `PlayerScene.Instantiate<Player>()` or `this.PlayerScene.Instantiate<Player>()`. The bake can't follow
another node's field such as `arena.PlayerScene` (PGC0003).

Keep `Instantiate<T>()`, the assignments and `AddSibling` or `AddChild` together in one block. Decide whether to spawn
before calling `Instantiate<T>()`, and if a value depends on a condition, compute it first.

You can save the reference after adding the node (GDScript doesn't support this step). For example, a crane with a
`public Cargo Hooked;` field can write `AddSibling(crate); Hooked = crate;` and use `Hooked` on later ticks. Keep setup
such as `crate.Position = hookPoint;` before `AddSibling(crate);`.

When a packed scene spawns, a direct `SimulatedComponent` child shares the root's entity. Leave an exported reference
from the root to that component empty. If the child needs its own entity (for example, a clue with separate
visibility), make it a `SimulatedIdentity` on a Node3D and reassign the exported field in the Inspector.
{% endtab %}
{% tab title="Three.js" %}
`spawn` takes the class's fields, `position`, `rotation`, `owner` and `parent`. You can pass the returned reference into
another spawn immediately.

The new object's fields become available at the end of the tick, so set initial values in the call, as in
`Player.spawn({ owner: e.player, number: Arena.joined })` above. A separate assignment to `player.number` immediately
after spawning would arrive before the field exists.
{% endtab %}
{% tab title="Unreal" %}
`Match::Spawn<AHero>(Location)` spawns a C++ class, with a rotation (`FRotator` or `FQuat`) or a whole `FTransform`
if you like. To spawn a class picked in the Details panel, often a Blueprint of yours, keep it in a `TSubclassOf`
field and give that to `Match::Spawn`:

```cpp
UPROPERTY(EditAnywhere) TSubclassOf<ARunner> Runner;

ARunner* One = Match::Spawn(Runner, GetActorLocation());
One->GiveOwnership(Player); // Part of the spawn: it needs no null check
```

An empty `TSubclassOf` spawns nothing and gives nullptr. The new Actor starts with its class's values: its fields'
initializers, what its constructor sets, and a Blueprint's Details. The lines right after `Match::Spawn` that set its
fields, place, scale or owner are what it is made with, and go over those. Any other use of it before the tick's end is
refused (PUE0010): do the rest in an `ON(EarlySpawned)` method of its own.

`GetWorld()->SpawnActor` is refused in simulated code, and names `Match::Spawn`. In a Blueprint, the node is
**Match Spawn** (see [Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Reusing a fixed number of projectiles

Instead of spawning and destroying projectiles, you can keep a fixed pool of them in the scene. For a gallery with eight
balls, place eight `Shot` objects in the scene and assign them to the gun's `pool` in the Inspector. Give each a
dynamic `PurrRigidbody2D` with **Simulated** off, gravity scale zero, and a circle collider with a bouncy material. Give
the gun to its player with `GiveOwnership`.

The gun checks the current state before reusing a shot. This read and write through a reference runs on one thread
(PCS0902), so a shot already taken this tick cannot be handed out twice.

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

Each pooled shot tracks its own flight and hit count:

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

Call `Recycle()` when a target scores or the shot expires, and on every shot at round reset. In a `[View]` method, set
the sprite's visibility from `active`: disabling physics alone leaves the sprite visible.

To test a rebound, fire left at a vertical rail with room for the ball to bounce back. First wait for `hits` to
increase. Then allow further ticks for the body's `linearVelocity.x` to become positive before recycling it, and give
each wait a deadline. The collision message (see [2D physics](../world/physics-2d/README.md)) can be visible before
the new velocity, and its `relativeVelocity` describes the approach.
{% endtab %}
{% endtabs %}

## Removing it when they leave

When a player leaves, their object should go too. In the player's own script, every player object hears that a player
left, and the one they owned destroys itself:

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

Put one `Scoreboard` in the main scene alongside `Arena` to count departures. The player updates it before leaving.
Keeping that counter separate lets `Arena` spawn a `Player` without `Player` having to look up `Arena` in return. That
cycle can crash Godot 4.7.2 at exit (see [Testing your game](../testing/README.md)).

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
{% endtab %}
{% tab title="Unreal" %}
In the Unreal sample, the arena that spawned the heroes takes them away again:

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

Destroying an object in the match's code removes it at the end of the tick, on every machine. Another object is
destroyed the same way through a reference to it, and so is an entity you hold.

{% tabs %}
{% tab title="Unity" %}
`Destroy(gameObject)` destroys this object, `Destroy(other.gameObject)` another object, and `entity.Destroy()` an
`Entity` you hold.
{% endtab %}
{% tab title="Godot" %}
`queue_free()` destroys this node, and `other.queue_free()` another simulated node.

A `player_joined` or `player_left` handler runs once for each node of its script, and changes that node's own state, as
`queue_free()` does here. One that `await`s and then changes its node is refused (`PGD0054`, see
[Events](events.md#to-the-whole-match)).
{% endtab %}
{% tab title="Godot C#" %}
`QueueFree()` destroys this node, and is the same as the entity's `Destroy()`. `other.QueueFree()` destroys another
simulated node, and `Destroy(entity)` or `entity.Destroy()` an `Entity` you hold.
{% endtab %}
{% tab title="Three.js" %}
`this.destroy()` destroys this object, and `other.destroy()` another object.
{% endtab %}
{% tab title="Unreal" %}
`Destroy()` destroys this Actor, and `Other->Destroy()` another. In a simulated component, `GetOwner()->Destroy()`
destroys its Actor. `delete` is refused.
{% endtab %}
{% endtabs %}

This machine's code (a HUD, a view method) doesn't destroy what the match has: it sends a [command](commands.md) that
does. For an explosion or a sound as the object goes, hear its destroyed event in a local handler on this machine (see
[Events](events.md#on-this-machine)).

## Owners

Every simulated object can have an owner, one of the match's players. Ownership decides two things:

- Input read in an object's tick is its owner's (see [Input](../world/input/README.md)). An object with no owner reads
  the host's.
- Its owner is who may send its owner-only commands (see [Commands and ownership](commands.md)).

A player is the same player on every machine: the one a join or a leave names, an object's owner, a command's sender.
The match's code keeps a player in a field and compares two players. It doesn't count with one or make one, since what
the network calls a player belongs to this machine. This machine's code may read a player's number, to show "Player 2"
or pick a color.

Whether this machine's player owns an object is this machine's answer: read it in a view method and plain code. In the
match's code, compare the owner with a player instead, because every machine runs that code and each would get a
different answer.

Here a round remembers the first player who joined as its seeker:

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

{% tabs %}
{% tab title="Unity" %}
- `owner` is the `PlayerID` who owns it, `default` for nobody. `GiveOwnership(player)` and `RemoveOwnership()` change
  it during the match, in the match's code.
- `isOwner` says whether this machine's player owns it: read it in a `[View]`, an `[On<T>, Local]` or plain C#. In the
  match's code it is refused (PCS0587), since every machine runs that code: compare `owner` with a player there.
- Write `using PurrNet;` for `PlayerID` in both setups. Cheetah supplies the type in standalone projects and uses
  PurrNet Lion's own type when that is installed. Match code can store and compare players. Read `sender.id` only in a view or plain
  C# (PCS0586). For a seat or a color, keep a field of your own.
- `[Simulate]` methods read the input of the player who owns the object. An object nobody owns reads the host's.
{% endtab %}
{% tab title="Godot" %}
- `owner_id` is the player who owns it, the same on every machine. `is_owner` says whether this machine's player does:
  it is for views and `_process`.
- In the match's code, compare players (`owner_id`, a field that holds one) with `==` and `!=`. A player isn't a number
  to count with: for a seat or a color, keep a field of your own, `var slot: int`.
- Plain scripts read `owner_id` and fields holding a player as integers starting at 1. **0 means nobody.** For example,
  assigning the player from `player_joined` to `second` makes it a player field even if you declared it as an `int`.
  Initialize it with `var second := 0` and wait for `board.second != 0` in a test. A negative value such as `-1` also
  means nobody in the simulation and reads back as 0, so `board.second != -1` can pass before the guest arrives.
- `give_ownership(player)` and `remove_ownership()` queue ownership changes. In the same handler, `owner_id` can still
  read the previous owner. To give a player both an explorer and its compass, call `explorer.give_ownership(player)`
  and `compass.give_ownership(player)` with the same argument.
{% endtab %}
{% tab title="Godot C#" %}
- `OwnerId` is the `PlayerID` who owns it, `default` for nobody. `GiveOwnership(player)` and `RemoveOwnership()`
  change it during the match, in the match's code.
- `IsOwner` says whether this machine's player owns it: read it in a `[View]`, an `[On<T>, Local]` or `_Process`. In
  the match's code it is refused (PCS0587): compare `OwnerId` with a player there.
- In the match's code, compare players and keep them (a field, a `Dictionary` key), and test for nobody with
  `== default`. `PlayerID.Id` is refused there (PCS0586). For a number to count with (a seat, a color), keep a field of
  your own.
- Plain code (a HUD, a `[View]`, an `[On<T>, Local]`, `View(() => ...)`) reads a player's number, `player.Id`: 1 for
  the first player, 0 for nobody. For example, in a `[View]`:
  `Badge.Text = IsOwner ? "You" : $"Player {OwnerId.Id}";`.
- `[Simulate]` methods read the input of the player who owns the object. An object nobody owns reads the host's.
{% endtab %}
{% tab title="Three.js" %}
- `owner` is the `PlayerID` who owns it, `noPlayer` for nobody. `giveOwnership(player)` and `removeOwnership()` change
  it during the match, in the match's code.
- `isOwner` tells you whether this machine's player owns the object. You can read it on the page, including in an
  instance `@local` event handler with or without `@verified`. In the simulation, compare `this.owner` with the
  command sender to check who may act.
{% endtab %}
{% tab title="Unreal" %}
- `OwnerId` is the `FPlayerID` who owns it, `FPlayerID()` for nobody. `GiveOwnership(Player)` and `RemoveOwnership()`
  change it during the match, in the match's code. (`AActor` has an `Owner` of its own already, so Cheetah's is
  `OwnerId`.)
- `IsOwner()` says whether this machine's player owns it: read it in `Tick`, a local handler or plain C++. In the
  match's code it is refused: compare `OwnerId` with a player there.
- In the match's code, compare players with `==` and `!=`, and keep them in a `UPROPERTY`. This machine's code may read
  a player's number, `Player.Number`, to show it.
- `SIMULATE(WithOwner)` runs a method only for Actors a player owns.
{% endtab %}
{% endtabs %}

A player takes or hands back an object by sending a command: see [Commands and ownership](commands.md).

## Finding objects, and other objects' fields

The match's code can ask for every object of a class. A field of a simulated class's type names another object: read
its fields and call its methods through it, but test it first, as it may name nothing.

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
`Match::FindAll<T>()` gives every Actor of a class, or every simulated component of one:
`for (AHero* Hero : Match::FindAll<AHero>())`. In a Blueprint, the node is **Match Find All**.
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

### Finding objects from this machine's code

This machine's code finds them too, to show them:

{% tabs %}
{% tab title="Unity" %}
In plain C#, find active Unity objects by their simulated class:

```csharp
var targets = UnityEngine.Object.FindObjectsByType<Target>(FindObjectsSortMode.None);
```

This searches the objects on this machine. In plain C#, `Match.FindAll<T>()` reads component structs such as
`struct Bullet : IComponent`. Use `FindAll<Target>()` in simulated code to query the match.
{% endtab %}
{% tab title="Godot" %}
Use `Simulated.find_all(Target)` in a HUD's `_process`.

Walk it with a typed `for` (`for t: Target in Simulated.find_all(Target):`), in the match's code and in `_process`.
`size()` counts them and `is_empty()` says there are none. To keep some of them, put them in a typed array
(`var winners: Array[Target] = []`) inside the loop.

The order can differ from the scene tree. To fill the lowest free seat, compare a seat number on each free object
instead of taking the first one you find.
{% endtab %}
{% tab title="Godot C#" %}
Use `Match.FindAll<Target>()` in `_Process` or a plain script.
{% endtab %}
{% tab title="Three.js" %}
Use `sim.entities(Target)` on the page. It gives you the same object each frame while it lives.
{% endtab %}
{% tab title="Unreal" %}
Each entity of the match is shown by an Actor, so this machine's code finds them as it finds any Actor. The Unreal
sample's HUD sends a command to its arena this way:

```cpp
for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
```
{% endtab %}
{% endtabs %}

### Entities

{% tabs %}
{% tab title="Unity" %}
Every simulated object is also an entity of the match, an `Entity`. An object's own is its `entity`.

A field of a simulated class's type (`public Target target;`) names another object and reads better, but an `Entity`
kept in a field does the same: it stays valid after the object is gone, and tests as gone. An entity is sent events
(`target.Send(...)`), destroyed (`entity.Destroy()`) and snapped (`entity.Snap()`, see [Teleporting](#teleporting)).

A reference to an object that is gone names nothing: a read through it gives zeros and a change through it does
nothing, where Unity would throw.
{% endtab %}
{% tab title="Godot" %}
Every simulated node shows one of the match's entities, its `entity` (see
[What every simulated object has](simulated-scripts.md#members-every-simulated-object-has)).
{% endtab %}
{% tab title="Godot C#" %}
Every simulated node is also an entity of the match, an `Entity`. A node's own is its `Entity`.

A field of a simulated class's type (`public Target target;`) names another node and reads better, but an `Entity`
kept in a field does the same: it stays valid after the node is gone, and tests as gone. An entity is sent events
(`target.Send(...)`), destroyed (`entity.Destroy()`) and snapped (`entity.Snap()`, see [Teleporting](#teleporting)).
{% endtab %}
{% tab title="Three.js" %}
Every simulated object is an entity of the match. A field of a simulated class's type (`Target | null`) names another
one.
{% endtab %}
{% tab title="Unreal" %}
Every simulated Actor shows one of the match's entities. A pointer to a simulated Actor (`UPROPERTY() TObjectPtr<AHero>
Shooter;`) names another one. In the match's code, `if (Other)`, `Other != nullptr` and `IsValid(Other)` are false once
that Actor is gone: test it before you use it. On this machine, a pointer is the Actor that shows the entity, and null
where none does.
{% endtab %}
{% endtabs %}

## Changing the parent

An object can be put under another, and taken out again. The parent changes at the end of the tick. Here a rider
climbs onto its seat as soon as it is spawned:

{% tabs %}
{% tab title="Unity" %}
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
{% endtab %}
{% tab title="Godot" %}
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
{% endtab %}
{% tab title="Godot C#" %}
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
{% endtab %}
{% tab title="Three.js" %}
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
{% endtab %}
{% endtabs %}

Without `false`, the object keeps its place in the world instead. Set its place under the parent only with `false`,
because without it the place is worked out when the tick ends. Taking it out again is the same call with no parent
(`null`).

{% tabs %}
{% tab title="Unity" %}
`transform.parent`, `transform.childCount`, `transform.GetChild(i)` and Unity's searches up and down read the result.
{% endtab %}
{% tab title="Godot" %}
`reparent(null)` takes it out from under the simulated node it is under: it goes to the top of the scene, or back under
the plain node it started under. `get_parent()`, `get_child_count()` and `get_child(i)` read the result. Physics bodies
can't be reparented.
{% endtab %}
{% tab title="Godot C#" %}
`GetParent()`, `GetParent<T>()`, `GetChildCount()`, `GetChild(i)` and `GetChild<T>(i)` read the result. Physics bodies
can't be reparented, nor can a node be put under one (PGC0007). Writing `Position` after `Reparent(p)` in the same
block is refused (PCS0589): write `Reparent(p, false)`.
{% endtab %}
{% tab title="Three.js" %}
`this.parent` reads it, and `spawn({ parent, localPosition })` makes an object under another. A physics body can't be
a parent or a child (PTS0012), and writing `localPosition` after `setParent(p)` in the same block is refused (PTS0011):
write `setParent(p, false)`.
{% endtab %}
{% endtabs %}

## Teleporting

On screen, an object glides smoothly from one tick's position to the next. That is what you want for walking, but not
for a respawn: the object would slide across the whole level. After moving an object far away, snap it, and it appears
at its new place at once:

{% tabs %}
{% tab title="Unity" %}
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
{% endtab %}
{% tab title="Godot" %}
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
{% endtab %}
{% tab title="Godot C#" %}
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
{% endtab %}
{% tab title="Three.js" %}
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
{% endtab %}
{% endtabs %}

Call it in the same tick as the move: a respawn, a portal, wrapping round the screen's edge. Another object is snapped
through a reference to it.

{% tabs %}
{% tab title="Unity" %}
`other.entity.Snap()` snaps another object.

Call `Snap()` directly in a simulated `[Simulate]`, `[On<T>]` or `[Command]` method. If PCS0579 points to a helper, let
the helper calculate the destination and move the snap into its caller, just after the move.
{% endtab %}
{% tab title="Godot" %}
`Simulated.snap(other)` snaps another node, where `other` is another simulated node or a field that names one.

Call it directly in a tick or node signal handler. Helpers cannot snap. From a whole-match handler such as
`Simulated.player_joined` or `Events.round_over`, emit a signal declared on the node and snap in that signal's
`Simulated.on` handler.
{% endtab %}
{% tab title="Godot C#" %}
`other.Entity.Snap()` snaps another node.

Call `Snap()` directly in a simulated `[Simulate]`, `[On<T>]` or `[Command]` method. If PCS0579 points to a helper, let
the helper calculate the destination and move the snap into its caller, just after the move.
{% endtab %}
{% tab title="Three.js" %}
`other.snap()` snaps another object.
{% endtab %}
{% endtabs %}

## Next

- [Commands and ownership](commands.md): let a player take an object, or press a button that changes the match.
- [Events](events.md): tell other objects what happened, and play an effect when something is destroyed.
- [Input](../world/input/README.md): read the owner's keys and sticks in a tick.
