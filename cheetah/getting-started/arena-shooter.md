---
description: Build a small arena shooter with Cheetah, step by step: players who move and shoot, hits, a score, a HUD and particle effects.
---

# A whole small game: an arena shooter

[Your first game](your-first-game.md) moved a cube around. This tutorial builds something you could actually play
with friends: a small arena shooter. Each player moves with WASD and shoots with Space. A player who takes three hits
comes back at their spawn point, and the player who landed the last hit scores a point. A HUD shows everyone's score
and your own health, and a burst of particles plays wherever a shot lands.

The whole game is four scripts and a scene. You'll add them one at a time, and each step points out which rule of
simulated code it shows. By the end you'll have used most of what a typical Cheetah game needs: simulated fields,
per-player input, spawning, physics, events, views and plain UI code that reads the match.

Before you start, have Cheetah installed in a project (see your engine's installation page) and work through
[Your first game](your-first-game.md), which shows how to play a match with other people.

{% hint style="info" %}
Two words you'll see a lot here. **The match** is the game state that every machine runs in exactly the same way,
tick by tick. A **simulated** class or field is part of the match. Everything else (UI, sounds, particles) belongs to
this machine alone and only shows the match.
{% endhint %}

{% tabs %}
{% tab title="Unity" %}
Put the four scripts in one folder, for example `Assets/Game`. If you later want to
[test the game](../testing/README.md), the tests need the game's scripts in an assembly of their own, and that folder is
where it goes.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, this game comes ready to open as the **Arena** sample, written in C++. Its game is a little different from
the one on this page: heroes also shoot crates that are pushed about and targets that slide back and forth, and the
effects are a flash of colour rather than particles. Each step below shows the sample's file that does what the step
does, and says where it differs. There is no Blueprint version of the sample.

1. Download the [Arena sample](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip) and
   extract it into a new folder. The project includes Cheetah.
2. Open `PurrArena.uproject` and agree to rebuild the modules when Unreal asks.
3. Press **Play**.

You need Unreal Engine 5.8 and, on Windows, Visual Studio with **Game development with C++**. The sample's files are in
`Source/PurrArena`:

| File | What it shows |
|---|---|
| `Hero` | A player: input, a body, firing, taking damage |
| `Bullet` | Something spawned that flies and hits |
| `Target` | Moving by code, and waiting three seconds with `co_await` |
| `Crate` | A body that is pushed |
| `Arena` | A hero for each player who joins, and a command from a button |
| `ArenaHud` | Opening, joining and leaving a match |

`ArenaLook` is the sample's own helper for shapes and colours. Nothing in it is the match's.
{% endtab %}
{% endtabs %}

## Step 1: the player

The player is the biggest script. It holds everything about one player that the match needs to know: their health,
their score, which way they face and where they respawn. It reads the owner's keys once a tick to move and shoot, and
it sends the player back to their spawn point when their health runs out.

{% tabs %}
{% tab title="Unity" %}
Save this as `Player.cs`. Unity shows an error about `Projectile` until you add the shot in the next step; that's
expected.

{% code title="Player.cs" %}
```csharp
using PurrNet;
using PurrNet.Cheetah;
using UnityEngine;

public class Player : SimulatedIdentity
{
    public float speed = 6;
    public int health = 3;
    public int score;
    public Vector3 facing = Vector3.forward;
    public Vector3 spawnPoint;
    public PlayerID player;
    public Projectile projectilePrefab;

    // Where it was made (by the Spawner, or placed in a scene): where it comes back to
    [On<Events.EarlySpawned>]
    void Begin()
    {
        spawnPoint = transform.position;
    }

    // Once a tick, on every machine, for the player who owns this object, with their keys
    [Simulate]
    void Control()
    {
        var move = new Vector3(Input.GetAxisRaw("Horizontal"), 0, Input.GetAxisRaw("Vertical"));
        if (move != Vector3.zero)
        {
            facing = move.normalized;
            transform.localPosition += facing * speed * Match.deltaTime;
        }

        if (Input.GetKeyDown(KeyCode.Space))
        {
            var shot = Instantiate(projectilePrefab, transform.position + facing, Quaternion.identity);
            shot.direction = facing;
            shot.shooter = this;
        }
    }

    // Called by a projectile that hit this player, inside the tick: whether the hit knocked it out
    public bool TakeHit()
    {
        health -= 1;
        return health == 0;
    }

    // Once a tick, for every player, owned or not: back to the spawn point at 0 health
    [Simulate]
    void Respawn()
    {
        if (health > 0) return;
        health = 3;
        transform.localPosition = spawnPoint;
        entity.Snap(); // shown there at once, not gliding across the arena
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
Save this as `player.gd`. Godot complains about `Shot` until you add the shot in the next step; that's expected.

{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedRigidBody3D

@export var speed := 6.0
@export var shot_scene: PackedScene
var health := 3
var score := 0
var facing := Vector3.FORWARD
var spawn_point := Vector3.ZERO


func _ready() -> void:
	Simulated.on(early_spawned, _begin)
	Simulated.on(tick, _control)
	Simulated.on(tick, _respawn)


# Where it was made (by the spawner, or placed in a scene): where it comes back to
func _begin() -> void:
	spawn_point = position


# Once a tick, on every machine, with the keys of the player who owns this node
func _control(_delta: float) -> void:
	var move := Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	var direction := Vector3(move.x, 0.0, move.y)
	linear_velocity = direction * speed
	if direction != Vector3.ZERO:
		facing = direction.normalized()

	if Input.is_action_just_pressed("fire"):
		var shot := shot_scene.instantiate() as Shot
		shot.position = position + facing
		shot.direction = facing
		shot.shooter = self
		add_sibling(shot)


# Called by a shot that hit this player, inside the tick: whether the hit knocked it out
func take_hit() -> bool:
	health -= 1
	return health == 0


# Once a tick, for every player: back to the spawn point at 0 health
func _respawn(_delta: float) -> void:
	if health > 0:
		return
	health = 3
	position = spawn_point
	Simulated.snap(self)    # shown there at once, not gliding across the arena
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Player.cs`. The build reports an error about `Shot` until you add the shot in the next step; that's
expected.

{% code title="Player.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;
using static PurrNet.Cheetah.Match;

public partial class Player : SimulatedRigidBody3D
{
    [Export] public float Speed = 6;
    [Export] public PackedScene ShotScene;
    public int Health = 3;
    public int Score;
    public Vector3 Facing = Vector3.Forward;
    public Vector3 SpawnPoint;

    // Where it was made (by the Spawner, or placed in a scene): where it comes back to
    [On<Events.EarlySpawned>]
    void Begin()
    {
        SpawnPoint = Position;
    }

    // Once a tick, on every machine, for the player who owns this node, with their keys
    [Simulate]
    void Control()
    {
        var move = Input.GetVector("move_left", "move_right", "move_forward", "move_back");
        var direction = new Vector3(move.X, 0, move.Y);
        LinearVelocity = direction * Speed;
        if (direction != Vector3.Zero) Facing = direction.Normalized();

        if (Input.IsActionJustPressed("fire"))
        {
            var shot = ShotScene.Instantiate<Shot>();
            shot.Position = Position + Facing;
            shot.Direction = Facing;
            shot.Shooter = this;
            AddSibling(shot);
        }
    }

    // Called by a shot that hit this player, inside the tick: true when it was the last of its health
    public bool TakeHit()
    {
        Health -= 1;
        return Health == 0;
    }

    // Once a tick, for every player, owned or not: back to the spawn point at 0 health
    [Simulate]
    void Respawn()
    {
        if (Health > 0) return;
        Health = 3;
        Position = SpawnPoint;
        Entity.Snap(); // shown there at once, not gliding across the arena
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Save this as `player.ts`. It imports the shot, which you add in the next step.

{% code title="player.ts" %}
```ts
import { defineEntity, Events, Input, Match, on, Physics3D, simulate, Simulated, Vec2, Vec3, type Devices, type i32 } from "@purrnet/cheetah";
import { Shot } from "./shot.js";

// What a player presses, once a tick
export class Controls extends Input {
    move = Vec2.zero;
    fire = false;

    sample(devices: Devices) {
        const k = devices.keyboard;
        this.move = new Vec2((k.d.pressed ? 1 : 0) - (k.a.pressed ? 1 : 0), (k.w.pressed ? 1 : 0) - (k.s.pressed ? 1 : 0));
        this.fire = k.space.down;
    }
}

export class PlayerState extends Simulated {
    speed = 6;
    health: i32 = 3;
    score: i32 = 0;
    facing = Vec3.back;
    spawnPoint = Vec3.zero;

    // Where it was made (by the spawner): where it comes back to
    @on(Events.EarlySpawned) begin() {
        this.spawnPoint = this.position;
    }

    // Once a tick, on every machine, for the player who owns this entity, with their keys
    @simulate control(controls: Controls, controller: Physics3D.CharacterController) {
        const move = new Vec3(controls.move.x, 0, -controls.move.y);
        if (move.lengthSq() > 0) {
            this.facing = move.normalized();
            controller.move(this.facing.scale(this.speed * Match.deltaTime));
        }

        if (controls.fire) {
            Shot.spawn({
                position: this.position.add(this.facing),
                state: { shooter: this },
                body: { velocity: this.facing.scale(12) },
            });
        }
    }

    // Called by a shot that hit this player, inside the tick
    takeHit(): void {
        this.health -= 1;
    }

    // Once a tick, for every player: back to the spawn point at 0 health
    @simulate respawn() {
        if (this.health > 0) return;
        this.health = 3;
        this.position = this.spawnPoint;
        this.snap(); // shown there at once, not gliding across the arena
    }
}

// A player: a capsule that walks, with its state
export const Player = defineEntity({
    state: PlayerState,
    controller: new Physics3D.CharacterController({ radius: 0.5, height: 2 }),
});
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
The sample's player is `AHero`. Its header, `Hero.h`:

{% code title="Hero.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "ArenaEvents.h"
#include "PurrBody.h"
#include "Simulated.h"
#include "Hero.generated.h"

class ABullet;
class UStaticMeshComponent;
class UTextRenderComponent;

/**
 * A player. Its owner moves with WASD or the arrows and fires with Space or the left mouse button. After three hits the
 * shooter scores and the player returns to its corner.
 */
UCLASS()
class PURRARENA_API AHero : public ASimulatedActor
{
	GENERATED_BODY()

public:
	AHero();

	// The match's: the same on every machine
	UPROPERTY(EditAnywhere, Category = "Hero") float Speed = 600;
	UPROPERTY() int32 Hp = 3;
	UPROPERTY() int32 Score = 0;
	UPROPERTY() int32 Number = 0;
	UPROPERTY() FVector Home = FVector::ZeroVector;
	UPROPERTY() int32 Reload = 0;

	SIMULATE(WithOwner) void Step();
	ON(Damaged) void Hurt(const FDamaged& D);
	ON(Scored) void AddScore(const FScored& S);
	ON(Restarted) void Reset();

	// This machine's: what the player sees
	virtual void Tick(float DeltaSeconds) override;
	ON(Damaged, Local) UFUNCTION() void ShowHit(const FDamaged& D);

	UPROPERTY(VisibleAnywhere, Category = "Hero") TObjectPtr<UPurrBodyComponent> Body;
	UPROPERTY(VisibleAnywhere, Category = "Hero") TObjectPtr<UStaticMeshComponent> Mesh;
	UPROPERTY(VisibleAnywhere, Category = "Hero") TObjectPtr<UStaticMeshComponent> Nose;
	UPROPERTY(VisibleAnywhere, Category = "Hero") TObjectPtr<UTextRenderComponent> Label;

	int32 HitsSeen = 0;

private:
	float Flash = 0;
};
```
{% endcode %}

And `Hero.cpp`:

{% code title="Hero.cpp" %}
```cpp
#include "Hero.h"

#include "ArenaLook.h"
#include "Bullet.h"
#include "Components/CapsuleComponent.h"
#include "Components/StaticMeshComponent.h"
#include "Components/TextRenderComponent.h"

AHero::AHero()
{
	PrimaryActorTick.bCanEverTick = true;

	UCapsuleComponent* Capsule = CreateDefaultSubobject<UCapsuleComponent>(TEXT("Capsule"));
	Capsule->InitCapsuleSize(50, 100);
	Capsule->SetCollisionProfileName(TEXT("BlockAllDynamic"));
	RootComponent = Capsule;

	Body = CreateDefaultSubobject<UPurrBodyComponent>(TEXT("Body"));
	Body->bLockXRotation = Body->bLockYRotation = Body->bLockZRotation = true;

	Mesh = ArenaLook::AddShape(this, TEXT("Mesh"), TEXT("Cylinder"), FVector::ZeroVector, FVector(0.9, 0.9, 1.9));
	Nose = ArenaLook::AddShape(this, TEXT("Nose"), TEXT("Cube"), FVector(55, 0, 35), FVector(0.5, 0.2, 0.2));
	Label = CreateDefaultSubobject<UTextRenderComponent>(TEXT("Label"));
	Label->SetupAttachment(RootComponent);
	Label->SetHorizontalAlignment(EHTA_Center);
	Label->SetWorldSize(60);
}

void AHero::Step()
{
	FVector Way = FVector(0, 0, 0);
	if (Input::IsKeyDown(EKeys::W) || Input::IsKeyDown(EKeys::Up)) Way.X += 1;
	if (Input::IsKeyDown(EKeys::S) || Input::IsKeyDown(EKeys::Down)) Way.X -= 1;
	if (Input::IsKeyDown(EKeys::D) || Input::IsKeyDown(EKeys::Right)) Way.Y += 1;
	if (Input::IsKeyDown(EKeys::A) || Input::IsKeyDown(EKeys::Left)) Way.Y -= 1;
	Way = Way.GetSafeNormal();
	Body->SetPhysicsLinearVelocity(FVector(Way.X * Speed, Way.Y * Speed, Body->GetPhysicsLinearVelocity().Z));
	if (!Way.IsZero()) SetActorRotation(Way.Rotation());

	if (Reload > 0) Reload--;
	if (Reload == 0 && (Input::IsKeyDown(EKeys::SpaceBar) || Input::IsKeyDown(EKeys::LeftMouseButton)))
	{
		ABullet* Bullet = Match::Spawn<ABullet>(GetActorLocation() + GetActorForwardVector() * 90, GetActorQuat());
		Bullet->Shooter = this;
		Reload = 8;
	}
}

void AHero::Hurt(const FDamaged& D)
{
	Hp -= D.Amount;
	if (Hp > 0) return;
	if (D.From) D.From->Send(FScored{.Points = 1});
	Hp = 3;
	SetActorLocation(Home);
}

void AHero::AddScore(const FScored& S)
{
	Score += S.Points;
}

void AHero::Reset()
{
	Hp = 3;
	Score = 0;
	SetActorLocation(Home);
}

void AHero::ShowHit(const FDamaged& D)
{
	Flash = 0.25f;
	HitsSeen++;
}

void AHero::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Flash = FMath::Max(Flash - DeltaSeconds, 0.0f);
	const FLinearColor Color = ArenaLook::PlayerColor(Number);
	ArenaLook::SetColor(Mesh, Flash > 0 ? FLinearColor(1, 0.1f, 0.05f) : Hp > 1 ? Color : FMath::Lerp(Color, FLinearColor::White, 0.6f));
	ArenaLook::SetColor(Nose, FLinearColor(0.05f, 0.05f, 0.05f));
	Label->SetText(FText::FromString(FString::Printf(TEXT("%s%s  %d"), IsOwner() ? TEXT("you  ") : TEXT(""), ArenaLook::PlayerName(Number), Score)));
	// Over its head and to the camera, whichever way the player turned
	Label->SetWorldLocationAndRotation(GetActorLocation() + FVector(0, 0, 170), FRotator(55, 180, 0));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

### What this step shows

Every field on the player belongs to the match: its health, its score, the direction it faces. That means they have
the same value on every machine, and when Cheetah rolls the match back to correct a prediction, these fields roll
back with it. You don't write any code to send them anywhere.

Between ticks, an object is drawn gliding from where it was to where the match now has it, so movement looks smooth
even though the match only changes once a tick. That's usually what you want, but not for a respawn: you don't want
the player to slide across the arena back to their spawn point. A jump like a respawn or a teleport is shown at once
by snapping the object, which is what the last line of the respawn method does.

{% tabs %}
{% tab title="Unity" %}
- **`entity.Snap()`** must be called in the `[Simulate]` or `[On<T>]` method itself, not in a method that method calls.
- **`Control` reads the keys of the player who owns this object**, on every machine. Each machine steers its own
  player, and the server runs everyone's.
- **`Input.GetKeyDown`** is true for one tick per press, however long the key is held. Holding Space fires one shot.
- **A simulated object is made with `Instantiate`**, and you set its values on the lines right after it, as
  `Control` does with the shot's `direction` and `shooter`.
- **A method like `TakeHit`** is plain C# that a simulated method calls. It changes the match just as its caller
  does, because it runs inside the tick.
{% endtab %}
{% tab title="Godot" %}
- **Input is the keys of the player who owns the node** (you give ownership with `give_ownership`, in step 3). Each
  machine steers its own player, and the server runs everyone's. A node nobody owns reads the server's player.
- **`Input.is_action_just_pressed`** is true for one tick per press, however long the key is held. Holding Space fires
  one shot. The actions (`move_left`, `fire` and so on) come from the project's Input Map, which you set up in step 5.
- **A simulated node is made with `instantiate()` and `add_sibling`**, and you set its values on the lines in
  between, as `_control` does with the shot's position, direction and shooter.
- **A function like `take_hit`** is called on another simulated node as you would in any GDScript, typed with its
  class (`(body as Player).take_hit()`). It runs inside the tick and changes that node there.
{% endtab %}
{% tab title="Godot C#" %}
- **`Entity.Snap()`** snaps the node, as described above.
- **`Control` reads the keys of the player who owns this node**, on every machine. Each machine steers its own
  player, and the server runs everyone's.
- **`Input.IsActionJustPressed`** is true for one tick per press, however long the key is held. Holding Space fires
  one shot. The actions come from the project's Input Map, which you set up in step 5.
- **A simulated node is made with `Instantiate<T>()` and `AddSibling`**, and you set its values on the lines in
  between.
- **A method like `TakeHit`** is plain C# that a simulated method calls. It changes the match just as its caller
  does, because it runs inside the tick.
{% endtab %}
{% tab title="Three.js" %}
- **An `Input` class** (`Controls` here) says what a player presses. A `@simulate` method that takes it as a parameter
  gets the input of the player who owns the entity. Each machine steers its own player, and the server runs
  everyone's. An entity nobody owns reads the server's input.
- **`k.space.down`** is true for one tick per press, however long the key is held. Holding Space fires one shot.
- **A simulated entity is made with `spawn`**, and its state's values are given in `state`.
- **`this.snap()`** snaps the entity, as described above.
- **A method like `takeHit`** is plain TypeScript that a simulated method calls. It changes the match just as its
  caller does. A call that changes another entity goes on its own line.
{% endtab %}
{% tab title="Unreal" %}
- **A field with `UPROPERTY` is the match's**: `Hp`, `Score`, `Home` and the rest. `Flash` and `HitsSeen` have none,
  so they are this machine's alone, used only to show a hit.
- **`SIMULATE(WithOwner)`** runs `Step` only for a hero a player owns, with that player's keys:
  `Input::IsKeyDown` reads them. Each machine steers its own hero, and the server runs everyone's.
- **Firing is held, not tapped.** Holding Space or the left mouse button fires a bullet every 8 ticks: `Reload` counts
  down once a tick.
- **The hero moves by its body.** Its **Purr Body** component makes it a body of the match's physics, and `Step` sets
  its speed with `SetPhysicsLinearVelocity`. See [Physics](../unreal/physics.md).
- **A simulated Actor is made with `Match::Spawn`**, and you set its values on the lines right after it, as `Step`
  does with the bullet's `Shooter`.
- **Hits are events.** Instead of a `TakeHit` method, a bullet sends the hero an `FDamaged` event, and the hero's
  `ON(Damaged)` method takes it. When its health runs out, it sends `FScored` to the shooter and goes back to `Home`
  with `SetActorLocation`. The sample has no snap call.
- **`Tick` is this machine's.** It reads the match's fields (`Hp`, `Score`, `Number`) to colour the hero and write its
  label, and changes nothing in the match.
{% endtab %}
{% endtabs %}

## Step 2: the shot

The shot flies in a straight line. When it touches a player other than the one who fired it, that player takes a hit,
and if the hit knocked them out, the shooter scores a point. Either way the shot plays a burst of particles where it
landed and disappears. A shot that hits nothing is removed after two seconds.

{% tabs %}
{% tab title="Unity" %}
Save this as `Projectile.cs`.

{% code title="Projectile.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public partial class Projectile : SimulatedIdentity
{
    public float speed = 12;
    public float age;
    public Vector3 direction;
    public Player shooter;
    public GameObject hitEffect; // a particle prefab: only shown, never part of the match

    [Simulate]
    void Fly()
    {
        var step = speed * Match.deltaTime;
        if (Physics.SphereCast(transform.position, 0.2f, direction, out RaycastHit hit, step))
        {
            var target = hit.transform.GetComponent<Player>();
            if (target != null && target != shooter && target.TakeHit() && shooter != null) shooter.score += 1;
            var point = hit.point;
            View(() => Instantiate(hitEffect, point, Quaternion.identity));
            Destroy(gameObject);
            return;
        }

        transform.localPosition += direction * step;
        age += Match.deltaTime;
        if (age >= 2) Destroy(gameObject);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
Save this as `shot.gd`.

{% code title="shot.gd" %}
```gdscript
class_name Shot
extends SimulatedArea3D

@export var speed := 12.0
@export var hit_effect: PackedScene     # a particle scene: only shown, never part of the match
var age := 0.0
var direction := Vector3.FORWARD
var shooter: Player


func _ready() -> void:
	Simulated.on(tick, _fly)
	Simulated.on(body_entered, _touched)


func _fly(delta: float) -> void:
	position += direction * speed * delta
	age += delta
	if age >= 2.0:
		queue_free()


func _touched(body: Node3D) -> void:
	if body == shooter:
		return
	if body is Player and (body as Player).take_hit() and shooter != null:
		shooter.score += 1
	var point := position
	Simulated.view(func(): _burst(point))
	queue_free()


func _burst(at: Vector3) -> void:
	var burst := hit_effect.instantiate() as Node3D
	burst.position = at
	add_sibling(burst)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Shot.cs`.

{% code title="Shot.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;
using static PurrNet.Cheetah.Match;

public partial class Shot : SimulatedArea3D
{
    [Export] public float Speed = 12;
    [Export] public PackedScene HitEffect; // a particle scene: only shown, never part of the match
    public float Age;
    public Vector3 Direction;
    public Player Shooter;

    [Simulate]
    void Fly()
    {
        Position += Direction * Speed * Match.DeltaTime;
        Age += Match.DeltaTime;
        if (Age >= 2) QueueFree();
    }

    [On<Events.Touched>]
    void Hit(Events.Touched touched)
    {
        if (touched.Other == Shooter) return;
        if (touched.Other is Player target && target.TakeHit() && Shooter != null) Shooter.Score += 1;
        var point = Position;
        View(() =>
        {
            var burst = HitEffect.Instantiate<Node3D>();
            burst.Position = point;
            AddSibling(burst);
        });
        QueueFree();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Save this as `shot.ts`.

{% code title="shot.ts" %}
```ts
import { defineEntity, Match, on, Physics3D, simulate, Simulated, View, type f32 } from "@purrnet/cheetah";
import { PlayerState } from "./player.js";
import { burst } from "./effects.js";

export class ShotState extends Simulated {
    age: f32 = 0;
    shooter: PlayerState | null = null;

    @simulate fly() {
        this.age += Match.deltaTime;
        if (this.age >= 2) this.destroy();
    }

    @on(Physics3D.Touched) hit(e: Physics3D.Touched) {
        const other = e.other;
        if (other === this.shooter) return;
        const shooter = this.shooter;
        if (other instanceof PlayerState) {
            other.takeHit();
            if (other.health === 0 && shooter !== null) shooter.score += 1;
        }
        const point = this.position;
        View(() => burst(point)); // particles on the page: only shown, never part of the match
        this.destroy();
    }
}

// A shot: a small sphere with no gravity that feels what it touches, and flies at the speed it was given
export const Shot = defineEntity({
    state: ShotState,
    body: new Physics3D.Body({ type: "dynamic", gravityScale: 0, bullet: true }),
    sphere: new Physics3D.SphereCollider({ radius: 0.2, trigger: true }),
});
```
{% endcode %}

The shot calls `burst` from `effects.ts`, the code that draws particles on the page. Start with an empty one and fill
it in with whatever effect you like:

{% code title="effects.ts" %}
```ts
import type { Vec3 } from "@purrnet/cheetah";

export function burst(_at: Vec3): void {}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
The sample's shot is `ABullet`, and the events it sends are declared in `ArenaEvents.h`:

{% code title="ArenaEvents.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "ArenaEvents.generated.h"

class AHero;

/** A bullet hit this Actor. */
USTRUCT()
struct FDamaged : public FMatchEvent
{
	GENERATED_BODY()
	UPROPERTY() int32 Amount = 1;
	UPROPERTY() TObjectPtr<AHero> From;
};

/** This hero brought something down. */
USTRUCT()
struct FScored : public FMatchEvent
{
	GENERATED_BODY()
	UPROPERTY() int32 Points = 1;
};

/** Everything goes back to its start. */
USTRUCT()
struct FRestarted : public FMatchEvent
{
	GENERATED_BODY()
};
```
{% endcode %}

`Bullet.h`:

{% code title="Bullet.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Bullet.generated.h"

class AHero;

/** Flies straight until it meets something. It damages heroes and targets, pushes crates, and is gone. */
UCLASS()
class PURRARENA_API ABullet : public ASimulatedActor
{
	GENERATED_BODY()

public:
	ABullet();

	UPROPERTY(EditAnywhere, Category = "Bullet") float Speed = 1600;
	UPROPERTY(EditAnywhere, Category = "Bullet") float Push = 300;
	UPROPERTY() int32 Life = 60;
	UPROPERTY() bool bSpent = false;
	UPROPERTY() TObjectPtr<AHero> Shooter;

	SIMULATE() void Fly();
	ON(Touched) void Hit(const FTouched& Touch);

	virtual void BeginPlay() override; // This machine's: its color
};
```
{% endcode %}

And `Bullet.cpp`:

{% code title="Bullet.cpp" %}
```cpp
#include "Bullet.h"

#include "ArenaLook.h"
#include "Components/SphereComponent.h"
#include "Components/StaticMeshComponent.h"
#include "Crate.h"
#include "Hero.h"
#include "Target.h"

ABullet::ABullet()
{
	USphereComponent* Ball = CreateDefaultSubobject<USphereComponent>(TEXT("Ball"));
	Ball->InitSphereRadius(15);
	Ball->SetCollisionProfileName(TEXT("OverlapAllDynamic"));
	RootComponent = Ball;
	ArenaLook::AddShape(this, TEXT("Mesh"), TEXT("Sphere"), FVector::ZeroVector, FVector(0.3));
}

void ABullet::Fly()
{
	AddActorWorldOffset(GetActorForwardVector() * Speed * Match::DeltaTime());
	Life--;
	if (Life <= 0) Destroy();
}

void ABullet::Hit(const FTouched& Touch)
{
	AHero* Hero = Cast<AHero>(Touch.Other);
	if (bSpent || (Hero && Hero == Shooter)) return;
	if (Cast<ABullet>(Touch.Other)) return;
	if (Hero) Hero->Send(FDamaged{.Amount = 1, .From = Shooter});
	if (ATarget* Target = Cast<ATarget>(Touch.Other)) Target->Send(FDamaged{.Amount = 1, .From = Shooter});
	if (ACrate* Crate = Cast<ACrate>(Touch.Other)) Crate->Body->AddImpulse(GetActorForwardVector() * Push, true);
	bSpent = true;
	Destroy();
}

void ABullet::BeginPlay()
{
	Super::BeginPlay();
	ArenaLook::SetColor(FindComponentByClass<UStaticMeshComponent>(), FLinearColor(1, 0.7f, 0.05f));
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

### What this step shows

The particles are the interesting part. They are not part of the match: nothing in the game depends on them, and they
would only make the match bigger and slower if every machine had to keep them in step. So the shot wraps them in a
**view call**, the part of simulated code that only this machine shows. Each machine makes the particles once, after
the tick has run there. Anything the view call reads from the match (`point` here) is copied at that line, so the
particles appear where the shot was when it hit.

Removing the shot takes it out of the match on every machine.

{% tabs %}
{% tab title="Unity" %}
- **`View(() => ...)`** is the view call, and the class is `partial` because it uses `View`.
- **`Destroy(gameObject)`** removes the shot from the match.
- **Physics queries** like `Physics.SphereCast` see the match's colliders where the match has them: the players'
  capsules here. Because the shot casts ahead by the distance it will move each tick, it can't pass through someone
  between two ticks. See [Physics](../world/physics/README.md) for rigidbodies, `OnTriggerEnter` and the rest.
{% endtab %}
{% tab title="Godot" %}
- **`Simulated.view(func(): ...)`** is the view call.
- **`queue_free()`** removes the shot from the match.
- **The match's physics** decides what the shot touches (`body_entered`): the players' capsules here, where the match
  has them. See [Physics](../world/physics/README.md).
{% endtab %}
{% tab title="Godot C#" %}
- **`View(() => ...)`** is the view call, and the class is `partial` because it uses `View`.
- **`QueueFree()`** removes the shot from the match.
- **The match's physics** decides what the shot touches (`Events.Touched`): the players' capsules here, where the
  match has them. See [Physics](../world/physics/README.md).
{% endtab %}
{% tab title="Three.js" %}
- **`View(() => ...)`** is the view call.
- **`this.destroy()`** removes the shot from the match.
- **The match's physics** decides what the shot touches (`Physics3D.Touched`): the players' capsules here, where the
  match has them. See [Physics](../world/physics/README.md).
{% endtab %}
{% tab title="Unreal" %}
- **There's no view call here.** C++ has no `View(...)` lambda, so the sample shows a hit from the event instead:
  `ON(Damaged, Local) UFUNCTION() void ShowHit(...)` in `Hero` and `Target` runs on this machine when the event comes,
  sets `Flash`, and `Tick` colours the mesh while it lasts. A method marked `VIEW_CALL()` is the other way to start
  an effect from simulated code ([What only this machine shows](../simulated-code/views.md)).
- **`Destroy()`** removes the bullet from the match. `Fly` destroys it after 60 ticks if it hits nothing.
- **The match's physics** decides what the bullet touches: its sphere overlaps, and `ON(Touched)` hears it, with the
  other Actor in `Touch.Other`. A crate it touches is pushed with the crate body's `AddImpulse`.
- **`BeginPlay` is this machine's**, like `Tick`: it only colours the bullet.

`Target` shows one more thing: a method that waits in the match's time. After three hits it goes down, and comes back
three seconds later:

```cpp
FMatchTask ATarget::RiseLater()
{
	co_await Match::Wait(3);
	Rise();
}
```

It keeps the task in a `UPROPERTY() FMatchTask Rising`, so `Reset` can stop it with `Rising.Cancel()`. See
[Waiting in the match's time](../simulated-code/waiting-and-timers.md).
{% endtab %}
{% endtabs %}

For more on what only this machine shows, see [Effects](../simulated-code/effects.md).

## Step 3: a player for each person

Nobody has a player yet. The spawner makes one for each person who joins, at one of the arena's four corners, and
removes it again when they leave.

{% tabs %}
{% tab title="Unity" %}
Save this as `Spawner.cs`.

{% code title="Spawner.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class Spawner : SimulatedIdentity
{
    public Player playerPrefab;
    public Vector3[] spawnPoints = { new Vector3(-6, 1, -6), new Vector3(6, 1, 6), new Vector3(-6, 1, 6), new Vector3(6, 1, -6) };
    public int joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var point = spawnPoints[joined % spawnPoints.Length];
        var body = Instantiate(playerPrefab, point, Quaternion.identity);
        body.player = e.player;
        body.GiveOwnership(e.player);
        joined++;
    }

    [On<Events.PlayerLeft>]
    void Leave(Events.PlayerLeft e)
    {
        foreach (var body in FindAll<Player>())
            if (body.player == e.player) Destroy(body.gameObject);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
Save this as `spawner.gd`.

{% code title="spawner.gd" %}
```gdscript
class_name Spawner
extends SimulatedIdentity

@export var player_scene: PackedScene
var joined := 0


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _join)
	Simulated.on(Simulated.player_left, _leave)


func _join(player: int) -> void:
	var body := player_scene.instantiate() as Player
	body.position = spawn_point(joined)
	body.give_ownership(player)
	add_sibling(body)
	joined += 1


func _leave(player: int) -> void:
	for body: Player in Simulated.find_all(Player):
		if body.owner_id == player:
			body.queue_free()


# The arena's four corners, in the order players join
func spawn_point(i: int) -> Vector3:
	var x := -6.0 if i % 2 == 0 else 6.0
	var z := -6.0 if i % 4 < 2 else 6.0
	return Vector3(x, 1.0, z)
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Spawner.cs`.

{% code title="Spawner.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;
using static PurrNet.Cheetah.Match;

public partial class Spawner : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;
    public int Joined;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        var body = PlayerScene.Instantiate<Player>();
        body.Position = SpawnPoint(Joined);
        body.GiveOwnership(e.Player);
        AddSibling(body);
        Joined++;
    }

    [On<Events.PlayerLeft>]
    void Leave(Events.PlayerLeft e)
    {
        foreach (var body in FindAll<Player>())
            if (body.OwnerId == e.Player) body.QueueFree();
    }

    // The arena's four corners, in the order players join
    Vector3 SpawnPoint(int i)
    {
        float x = i % 2 == 0 ? -6 : 6;
        float z = i % 4 < 2 ? -6 : 6;
        return new Vector3(x, 1, z);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Save this as `spawner.ts`.

{% code title="spawner.ts" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Spawner extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        const i: i32 = Spawner.joined;
        Player.spawn({ owner: e.player, position: new Vec3(i % 2 === 0 ? -6 : 6, 1, i % 4 < 2 ? -6 : 6) });
        Spawner.joined += 1;
    }

    @on(Events.PlayerLeft) static leave(e: Events.PlayerLeft) {
        for (const body of Player.findAll())
            if (body.owner === e.player) body.destroy();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
The sample's spawner is `AArena`. It also has the command the HUD's **Restart** button sends. `Arena.h`:

{% code title="Arena.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "ArenaEvents.h"
#include "Simulated.h"
#include "Arena.generated.h"

/** Gives each player who joins a hero, and takes it away when they leave. The HUD's Restart button is its command. */
UCLASS()
class PURRARENA_API AArena : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Joined = 0;

	ON(PlayerJoined) void Join(FPlayerID Player);
	ON(PlayerLeft) void Leave(FPlayerID Player);
	COMMAND(WithSender) void Restart(FPlayerID Sender); // Anyone may, here

private:
	FVector Corner(int32 Index) const;
};
```
{% endcode %}

And `Arena.cpp`:

{% code title="Arena.cpp" %}
```cpp
#include "Arena.h"

#include "Hero.h"

void AArena::Join(FPlayerID Player)
{
	const FVector At = Corner(Joined);
	AHero* Hero = Match::Spawn<AHero>(At, FVector(-At.X, -At.Y, 0).Rotation());
	Hero->Number = Joined;
	Hero->Home = At;
	Hero->GiveOwnership(Player);
	Joined++;
}

void AArena::Leave(FPlayerID Player)
{
	for (AHero* Hero : Match::FindAll<AHero>())
	{
		if (Hero->OwnerId == Player) Hero->Destroy();
	}
}

void AArena::Restart(FPlayerID Sender)
{
	Match::Send(FRestarted{});
}

FVector AArena::Corner(int32 Index) const
{
	const float X = Index % 4 < 2 ? -500 : 500;
	const float Y = Index % 2 == 0 ? -900 : 900;
	return FVector(X, Y, 101);
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

### What this step shows

**A player joining is an event of the match.** Its handler runs on every machine when someone joins, so every machine
makes the same player at the same corner. The host counts as a player too: its join happens as Play starts, which is
why you get a player without doing anything.

Giving the new player ownership makes it theirs, so the player's tick from step 1 runs with their input. Finding all
the players returns every player in the match, in the same order on every machine, which is what lets the leave
handler remove the right one everywhere.

{% tabs %}
{% tab title="Unity" %}
Ownership is given with `GiveOwnership(player)`, and `FindAll<Player>()` finds every player.
{% endtab %}
{% tab title="Godot" %}
Ownership is given with `give_ownership(player)`, and `Simulated.find_all(Player)` finds every player.
{% endtab %}
{% tab title="Godot C#" %}
Ownership is given with `GiveOwnership(player)`, and `FindAll<Player>()` finds every player.
{% endtab %}
{% tab title="Three.js" %}
Ownership is given with `owner: player` in `spawn`, and `Player.findAll()` finds every player.
{% endtab %}
{% tab title="Unreal" %}
Ownership is given with `GiveOwnership(Player)`, and `Match::FindAll<AHero>()` finds every hero. `OwnerId` says whose
a hero is. `Restart` is a `COMMAND(WithSender)`: any player may send it, and it tells every Actor with `Match::Send`.
{% endtab %}
{% endtabs %}

## Step 4: the HUD

The HUD is not simulated at all. It's ordinary UI code that runs every frame on this machine, reads the match's
players and writes their scores into a label, plus your own health into another.

{% tabs %}
{% tab title="Unity" %}
Save this as `Hud.cs`.

{% code title="Hud.cs" %}
```csharp
using UnityEngine;
using UnityEngine.UI;

public class Hud : MonoBehaviour
{
    public Text scores;
    public Text health;

    void Update()
    {
        var text = "";
        foreach (var p in FindObjectsByType<Player>(FindObjectsSortMode.None))
        {
            text += $"Player {p.player}: {p.score}\n";
            if (p.isOwner) health.text = $"Health: {p.health}";
        }
        scores.text = text;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
Save this as `hud.gd`.

{% code title="hud.gd" %}
```gdscript
extends CanvasLayer

@export var scores: Label
@export var health: Label


func _process(_delta: float) -> void:
	var text := ""
	for p: Player in Simulated.find_all(Player):
		text += "Player %d: %d\n" % [p.owner_id, p.score]
		if p.is_owner:
			health.text = "Health: %d" % p.health
	scores.text = text
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Hud.cs`.

{% code title="Hud.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;
using static PurrNet.Cheetah.Match;

public partial class Hud : CanvasLayer
{
    [Export] public Label Scores;
    [Export] public Label Health;

    public override void _Process(double delta)
    {
        var text = "";
        foreach (var p in Match.FindAll<Player>())
        {
            text += $"Player {p.OwnerId}: {p.Score}\n";
            if (p.IsOwner) Health.Text = $"Health: {p.Health}";
        }
        Scores.Text = text;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Save this as `hud.ts`. The page calls it once a frame, in step 5.

{% code title="hud.ts" %}
```ts
import type { Simulation } from "@purrnet/three";
import { Player } from "./player.js";

// Called by the page each frame, after sim.frame()
export function showHud(sim: Simulation, scores: HTMLElement, health: HTMLElement): void {
    let text = "";
    for (const p of sim.entities(Player)) {
        text += `Player ${p.state.owner}: ${p.state.score}\n`;
        if (p.isOwner) health.textContent = `Health: ${p.state.health}`;
    }
    scores.textContent = text;
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
The sample shows each hero's score over its head, from `AHero::Tick` in step 1, so its HUD is a panel for playing
together: **Open to others**, **Copy the room code**, a box for a friend's code, **Join**, **Leave** and **Restart**.
`AArenaHud` is an ordinary `AHUD`, nothing simulated. Its buttons call the game instance's `UPurrMatch` subsystem, and
**Restart** sends the arena's command. From `ArenaHud.cpp`:

```cpp
UPurrMatch* AArenaHud::Match() const
{
	return GetGameInstance()->GetSubsystem<UPurrMatch>();
}
```

```cpp
void AArenaHud::Open()
{
	Problem.Reset();
	bOpened = Match()->Open();
	if (!bOpened) Problem = TEXT("Only the player who runs the match can open it.");
}

void AArenaHud::Join(const FString& Code)
{
	Problem.Reset();
	if (Code.TrimStartAndEnd().IsEmpty()) Problem = TEXT("Paste a friend's room code first.");
	else if (Match()->Join(Code.TrimStartAndEnd())) bOpened = false;
}

void AArenaHud::Leave()
{
	Problem.Reset();
	bOpened = false;
	Match()->Leave();
}

void AArenaHud::Restart()
{
	for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
}
```

Calling `Restart` on the arena directly would change nothing in the match. `SendCommand` asks the match to run it, on
every machine. [Hosting and joining](../unreal/playing-together.md) has the rest of `UPurrMatch`.
{% endtab %}
{% endtabs %}

### What this step shows

Plain code (code that isn't simulated) can read the match's objects freely. It sees them as this frame shows them, and
it changes nothing in the match. That's the right place for UI, sound and anything else that only presents the game.

To show "your" health, the HUD asks each player whether this machine owns it: that's true only for the player this
machine steers.

{% tabs %}
{% tab title="Unity / Three.js" %}
The check is `isOwner`.
{% endtab %}
{% tab title="Godot" %}
The check is `is_owner`.
{% endtab %}
{% tab title="Godot C#" %}
The check is `IsOwner`.
{% endtab %}
{% tab title="Unreal" %}
The check is `IsOwner()`. The hero's label starts with "you" where it's true.
{% endtab %}
{% endtabs %}

## Step 5: the scene

All that's left is to put the pieces together.

{% tabs %}
{% tab title="Unity" %}
1. **The shot.** Create a sphere, scale it to 0.4 and remove its collider (the shot casts for hits itself, so it
   doesn't need one). Add `Projectile` to it. Set **Hit Effect** to a prefab of a short `ParticleSystem` that isn't
   looping and has **Stop Action** set to Destroy. Make the sphere a prefab and delete it from the scene.
2. **The player.** Create a capsule and add `Player`. Set its **Projectile Prefab** to the shot prefab. Make it a
   prefab and delete it from the scene.
3. **The arena.** Add a plane for the floor, scaled to 2. Create an empty GameObject, add `Spawner` and set its
   **Player Prefab** to the player prefab.
4. **The HUD.** Create a Canvas with two `Text`s, add `Hud` to it, and set its **Scores** and **Health** to the two
   texts.
5. Save the scene.

If you'd rather build this from code, an editor script can make all of it (`PrefabUtility.SaveAsPrefabAsset`,
`EditorSceneManager.SaveScene`), just as Unity's editor API makes anything else. Cheetah needs nothing more from a
scene than its simulated scripts.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. **The actions.** In **Project Settings > Input Map**, add `move_left`, `move_right`, `move_forward` and `move_back`
   (bound to A, D, W and S) and `fire` (bound to Space).
2. **The shot.** Create an `Area3D` with the shot's script, a `CollisionShape3D` (a sphere of radius 0.2) and a small
   `MeshInstance3D`. Set **Hit Effect** to a scene holding a short `GPUParticles3D` with **One Shot** and **Emitting**
   on. Save it as `shot.tscn`.
3. **The player.** Create a `RigidBody3D` with the player's script and **Lock Rotation** on, a `CollisionShape3D`
   (a capsule) and a `MeshInstance3D` (a capsule). Set **Shot Scene** to `shot.tscn`. Save it as `player.tscn`.
4. **The arena.** Make the main scene a `Node3D` with a floor (a `StaticBody3D` with a box shape and a mesh), a camera,
   a light, and a `Node3D` with the spawner's script. Set the spawner's **Player Scene** to `player.tscn`.
5. **The HUD.** Add a `CanvasLayer` with two `Label`s and the HUD's script, and set its **Scores** and **Health** to
   the two labels.
{% endtab %}
{% tab title="Three.js" %}
The page loads the game and draws it with Three.js. It also gives each kind of entity a model: a capsule for a player
and a small sphere for a shot. Save this as `main.ts`:

{% code title="main.ts" %}
```ts
import * as THREE from "three";
import { Simulation } from "@purrnet/three";
import { game } from "./game/game.js";
import { Player } from "./player.js";
import { Shot } from "./shot.js";
import { showHud } from "./hud.js";

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(55, innerWidth / innerHeight, 0.1, 200);
camera.position.set(0, 14, 14);
camera.lookAt(0, 0, 0);
scene.add(new THREE.HemisphereLight("#ffffff", "#444444", 2));
const floor = new THREE.Mesh(new THREE.BoxGeometry(20, 0.1, 20), new THREE.MeshStandardMaterial());
floor.position.y = -0.05;
scene.add(floor);

const renderer = new THREE.WebGLRenderer();
renderer.setSize(innerWidth, innerHeight);
document.body.append(renderer.domElement);
const scores = document.querySelector<HTMLElement>("#scores")!;
const health = document.querySelector<HTMLElement>("#health")!;

const sim = await Simulation.load(game, { scene, canvas: renderer.domElement });
sim.models(Player, () => new THREE.Mesh(new THREE.CapsuleGeometry(0.5, 1), new THREE.MeshStandardMaterial()));
sim.models(Shot, () => new THREE.Mesh(new THREE.SphereGeometry(0.2), new THREE.MeshStandardMaterial()));

renderer.setAnimationLoop(() => {
    sim.frame();
    showHud(sim, scores, health);
    renderer.render(scene, camera);
});
```
{% endcode %}

`game/game.js` is written by the build, as in [Your first game](your-first-game.md). The page needs two elements for
the HUD to write into, with the ids `scores` and `health`.

The floor here is only drawn: the match has no floor of its own. Players walk on a plane at the height they were made
at.
{% endtab %}
{% tab title="Unreal" %}
The sample's level, `Arena`, is already made: the floor and walls, a camera, an `Arena`, six crates and three targets.
It is the project's startup and default map.

The game mode is `AArenaMode`, declared in `ArenaHud.h`. It has no pawn, since the arena gives each player a hero, and
uses `AArenaHud` as the HUD. The project's `Config/DefaultEngine.ini` makes it the game's mode:

```ini
[/Script/EngineSettings.GameMapsSettings]
GameDefaultMap=/Game/Arena.Arena
EditorStartupMap=/Game/Arena.Arena
GlobalDefaultGameMode=/Script/PurrArena.ArenaMode
```

To use Cheetah in a project of your own, copy `Plugins/Purr` into its `Plugins` folder, add `"Purr"` to
`PublicDependencyModuleNames` in your module's `Build.cs` and rebuild ([Installation](../unreal/installation.md)).
{% endtab %}
{% endtabs %}

## Play it

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
Press Play.
{% endtab %}
{% tab title="Three.js" %}
Run `npm run dev` and open the page.
{% endtab %}
{% tab title="Unreal" %}
Press **Play**. WASD or the arrow keys move your hero, and Space or the left mouse button shoots the way it faces.
{% endtab %}
{% endtabs %}

You are a capsule in a corner of the arena. WASD moves it and Space shoots in the direction you last moved. The HUD
lists your score and shows your health.

On your own there's nobody to shoot, so bring in a second player.

{% tabs %}
{% tab title="Unity" %}
Others join as in [Your first game](your-first-game.md#6-add-a-second-player): a built player joins the editor by the runner's start flags, or use the [Host and Join menu](../multiplayer/where-a-match-is-played.md#a-ready-made-menu). Each new player appears in the
next corner. Hit someone three times and they reappear at their corner, and your score goes up by one.
{% endtab %}
{% tab title="Godot / Godot C# / Three.js" %}
Others join as [Your first game](your-first-game.md) shows. Each new player appears in the next corner. Hit someone
three times and they reappear at their corner, and your score goes up by one.
{% endtab %}
{% tab title="Unreal" %}
Press **Open to others** and send the room code to a friend (**Copy the room code** puts it on the clipboard). They
paste it in their own copy of the sample and press **Join**. Each new player appears in the next corner. Three hits
send a hero back to its corner and score a point for the shooter, and so does bringing down a target. **Restart**
starts everything over.
{% endtab %}
{% endtabs %}

## What's next

- [Testing your game](../testing/README.md) plays this arena in automated tests: it starts the match, presses keys
  and checks what happened.
- [Simulated scripts](../simulated-code/simulated-scripts.md) explains the rules the scripts above follow.
- [Spawning, owners and finding objects](../simulated-code/spawning.md) goes further with step 3.
- [What only this machine shows](../simulated-code/views.md) and [Effects](../simulated-code/effects.md) cover view
  code like the particles and the HUD.
