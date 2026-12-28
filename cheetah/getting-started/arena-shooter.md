---
description: Build a small arena shooter with Cheetah, step by step - players who move and shoot, hits, a score, a HUD and particle effects.
---

# Make a small arena shooter

You will build a small game to play with friends. Each player moves with WASD and shoots with Space. Three hits send a player back to their corner and give the shooter a point.

You add it in five steps:

1. The player: moves, shoots and loses health.
2. The shot: flies, hits and shows an effect.
3. The spawner: gives each person a player.
4. The HUD: shows the scores and your health.
5. The scene: puts the pieces together.

## Before you start

Install Cheetah and make [your first game](your-first-game.md). It shows how to play a match with other people.

You will see two words often. *Simulated* code and fields are part of the match, the same on every machine. *Local* code, such as UI, sounds and particles, runs only on this machine and only shows the match.

{% tabs %}
{% tab title="Unity" %}
Put the four scripts in one folder, for example `Assets/Game`. If you want to [test the game](../testing/README.md) later, you make that folder an assembly of its own.
{% endtab %}
{% tab title="Unreal" %}
In Unreal, this game is ready to open: the **Arena** sample, written in C++. Here you open it, then read how each part works.

1. Download the [Arena sample](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip) and extract it into a new folder. The project includes Cheetah.
2. Open `PurrArena.uproject` and accept the prompt to rebuild the modules.
3. Press **Play**. WASD or the arrow keys move your hero, and Space or the left mouse button shoots.

You need Unreal Engine 5.8 and, on Windows, Visual Studio with **Game development with C++**.

The sample differs a little from the game described above. Heroes can also shoot crates, which are pushed about, and targets that slide back and forth. Hits show a flash of colour, not particles. There is no Blueprint version.

Its files are in `Source/PurrArena`:

| File | What it shows |
|---|---|
| `Hero` | A player: input, a body, firing, taking damage |
| `Bullet` | Something spawned that flies and hits |
| `Target` | Moving by code, and waiting three seconds with `co_await` |
| `Crate` | A body that is pushed |
| `Arena` | A hero for each player who joins, and a command from a button |
| `ArenaHud` | Opening, joining and leaving a match |

`ArenaLook` is the sample's own helper for shapes and colours. Nothing in it is part of the match.
{% endtab %}
{% endtabs %}

## Step 1: add the player

This is the biggest script. Once a *tick*, a fixed step of the match's time, it reads its owner's keys to move and shoot. The *owner* is the person whose input moves this player. When its health runs out, it goes back to where it started.

{% tabs %}
{% tab title="Unity" %}
Save this as `Player.cs`:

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

What's new here:

* **`Control`** reads the keys of the player who owns this object, on every machine.
* **`Input.GetKeyDown`** is true for one tick per press. Holding Space fires one shot.
* **`Instantiate`** makes the shot in the match. Set its values on the lines right after it, as `Control` does with `direction` and `shooter`.
* **`TakeHit`** is plain C# that the shot calls. It changes the match, because the shot calls it from a simulated method.
* **`entity.Snap()`** shows the player at its corner at once. Without it, the player would glide across the arena.

**What you should see:** Unity shows an error about `Projectile`. That's expected. You add it in the next step.
{% endtab %}
{% tab title="Godot" %}
Save this as `player.gd`:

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

What's new here:

* **`_control`** reads the keys of the player who owns this node, on every machine.
* **`Input.is_action_just_pressed`** is true for one tick per press. Holding Space fires one shot. You add the actions (`move_left`, `fire` and so on) to the project's Input Map in step 5.
* **`instantiate()` and `add_sibling`** make the shot in the match. Set its values on the lines in between, as `_control` does with its position, direction and shooter.
* **`take_hit`** is an ordinary function that the shot calls, with `(body as Player).take_hit()`. It runs inside the tick and changes the match.
* **`Simulated.snap(self)`** shows the player at its corner at once. Without it, the player would glide across the arena.

**What you should see:** Godot complains about `Shot`. That's expected. You add it in the next step.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Player.cs`:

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

What's new here:

* **`Control`** reads the keys of the player who owns this node, on every machine.
* **`Input.IsActionJustPressed`** is true for one tick per press. Holding Space fires one shot. You add the actions (`move_left`, `fire` and so on) to the project's Input Map in step 5.
* **`Instantiate<T>()` and `AddSibling`** make the shot in the match. Set its values on the lines in between.
* **`TakeHit`** is plain C# that the shot calls. It changes the match, because the shot calls it from a simulated method.
* **`Entity.Snap()`** shows the player at its corner at once. Without it, the player would glide across the arena.

**What you should see:** the build reports an error about `Shot`. That's expected. You add it in the next step.
{% endtab %}
{% tab title="Three.js" %}
Save this as `player.ts`:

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

What's new here:

* **`Controls`** says what a player presses. A `@simulate` method that takes it as a parameter gets the input of the player who owns the entity.
* **`k.space.down`** is true for one tick per press. Holding Space fires one shot.
* **`Shot.spawn`** makes the shot in the match. You give its values in `state`.
* **`takeHit`** is plain TypeScript that the shot calls. It changes the match, because the shot calls it from a simulated method. A call that changes another entity goes on its own line.
* **`this.snap()`** shows the player at its corner at once. Without it, the player would glide across the arena.

**What you should see:** nothing yet. This file imports `shot.js`, which you add in the next step.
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

What's new here:

* **`SIMULATE(WithOwner)`** runs `Step` for each hero a player owns, with that player's keys. `Input::IsKeyDown` reads them.
* **Firing is held, not tapped.** Holding Space or the left mouse button fires a bullet every 8 ticks. `Reload` counts down once a tick.
* **The Purr Body** makes the hero a body in the match's physics. `Step` sets its speed with `SetPhysicsLinearVelocity`. See [Physics in Unreal](../unreal/physics.md).
* **`Match::Spawn`** makes the bullet in the match. Set its values on the lines right after it, as `Step` does with `Shooter`.
* **Hits are events.** A bullet sends the hero an `FDamaged` event, and `Hurt` takes it. When its health runs out, the hero sends `FScored` to the shooter and goes back to `Home`.
* **Fields without `UPROPERTY` are local.** `Flash` and `HitsSeen` have none. They only show a hit on this machine.
* **`Tick` is local.** It reads `Hp`, `Score` and `Number` to colour the hero and write its label. It changes nothing in the match.

**What you should see:** in the sample, WASD moves your hero, and holding Space fires bullets the way it faces.
{% endtab %}
{% endtabs %}

The health, the score and the direction are the same on every machine. When Cheetah corrects a wrong guess, they go back with the match. You write no code to send them.

## Step 2: add the shot

The shot flies in a straight line. If it hits a player, they lose health, and a knockout scores a point for the shooter. The hit is shown with an effect, and the shot is removed. A shot that hits nothing goes away after about two seconds.

{% tabs %}
{% tab title="Unity" %}
Save this as `Projectile.cs`:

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

What's new here:

* **`Physics.SphereCast`** looks ahead by the distance the shot will move this tick, so it can't pass through someone between two ticks. It sees the players' capsules where the match has them.
* **`View(() => ...)`** is a *view call*: local code, started from simulated code. Here it makes the particles. The class is `partial` because it uses `View`.
* **`Destroy(gameObject)`** removes the shot from the match, on every machine.

**What you should see:** the error about `Projectile` is gone.
{% endtab %}
{% tab title="Godot" %}
Save this as `shot.gd`:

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

What's new here:

* **`body_entered`** runs `_touched` when the shot touches something, such as a player's capsule. The match's physics decides that.
* **`Simulated.view(func(): ...)`** is a *view call*: local code, started from simulated code. Here it makes the particles.
* **`queue_free()`** removes the shot from the match, on every machine.

**What you should see:** the error about `Shot` is gone.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Shot.cs`:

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

What's new here:

* **`Events.Touched`** runs `Hit` when the shot touches something, such as a player's capsule. The match's physics decides that.
* **`View(() => ...)`** is a *view call*: local code, started from simulated code. Here it makes the particles. The class is `partial` because it uses `View`.
* **`QueueFree()`** removes the shot from the match, on every machine.

**What you should see:** the error about `Shot` is gone.
{% endtab %}
{% tab title="Three.js" %}
Save this as `shot.ts`:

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

It calls `burst` from `effects.ts`, the code that draws particles on the page. Start with an empty one, and fill it in later with any effect you like:

{% code title="effects.ts" %}
```ts
import type { Vec3 } from "@purrnet/cheetah";

export function burst(_at: Vec3): void {}
```
{% endcode %}

What's new here:

* **`Physics3D.Touched`** runs `hit` when the shot touches something, such as a player's capsule. The match's physics decides that.
* **`View(() => ...)`** is a *view call*: local code, started from simulated code. Here it draws the particles.
* **`this.destroy()`** removes the shot from the match, on every machine.

**What you should see:** nothing yet. The page draws the players and shots from step 5 on.
{% endtab %}
{% tab title="Unreal" %}
The sample's shot is `ABullet`. The events it sends are in `ArenaEvents.h`:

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

What's new here:

* **`ON(Touched)`** runs `Hit` when the bullet touches something. `Touch.Other` is the other Actor. The match's physics decides that. A crate is pushed with its body's `AddImpulse`.
* **`Destroy()`** removes the bullet from the match, on every machine. `Fly` calls it after 60 ticks if the bullet hits nothing.
* **`ON(Damaged, Local)`** shows the hit. `ShowHit` in `Hero` and `Target` runs on this machine when the event comes and sets `Flash`. `Tick` colours the mesh while it lasts.
* **`BeginPlay` is local**, like `Tick`. It only colours the bullet.

**What you should see:** in the sample, a hero or target flashes when a bullet hits it, and a crate is pushed.
{% endtab %}
{% endtabs %}

The effect is not part of the match, because nothing in the game depends on it. Each machine shows it for itself, once. See [Effects and sounds](../simulated-code/effects.md).

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
The view call runs after the tick has run on this machine. What it reads from the match, such as `point`, is copied at that line. So the particles appear where the shot was when it hit.
{% endtab %}
{% endtabs %}

## Step 3: give each person a player

The spawner makes a player for each person who joins, at one of the arena's four corners. It removes the player again when they leave.

{% tabs %}
{% tab title="Unity" %}
Save this as `Spawner.cs`:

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
        foreach (var theirs in FindAll<Player>())
            if (theirs.player == e.player) return; // They came back, and still have it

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

What's new here:

* **`Events.PlayerLeft`** runs `Leave` when someone leaves the match.
* **`GiveOwnership(player)`** makes the new object theirs, so `Control` from step 1 runs with their keys.
* **`FindAll<Player>()`** finds every player in the match, in the same order on every machine.
{% endtab %}
{% tab title="Godot" %}
Save this as `spawner.gd`:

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
	for theirs: Player in Simulated.find_all(Player):
		if theirs.owner_id == player:
			return   # They came back, and still have it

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

What's new here:

* **`Simulated.player_left`** runs `_leave` when someone leaves the match.
* **`give_ownership(player)`** makes the new node theirs, so `_control` from step 1 runs with their keys.
* **`Simulated.find_all(Player)`** finds every player in the match, in the same order on every machine.
{% endtab %}
{% tab title="Godot C#" %}
Save this as `Spawner.cs`:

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
        foreach (var theirs in FindAll<Player>())
            if (theirs.OwnerId == e.Player) return;   // They came back, and still have it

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

What's new here:

* **`Events.PlayerLeft`** runs `Leave` when someone leaves the match.
* **`GiveOwnership(player)`** makes the new node theirs, so `Control` from step 1 runs with their keys.
* **`FindAll<Player>()`** finds every player in the match, in the same order on every machine.
{% endtab %}
{% tab title="Three.js" %}
Save this as `spawner.ts`:

{% code title="spawner.ts" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Spawner extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        for (const theirs of Player.findAll())
            if (theirs.owner === e.player) return;   // They came back, and still have it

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

What's new here:

* **`Events.PlayerLeft`** runs `leave` when someone leaves the match.
* **`owner: e.player`** makes the new entity theirs, so `control` from step 1 runs with their input.
* **`Player.findAll()`** finds every player in the match, in the same order on every machine.
{% endtab %}
{% tab title="Unreal" %}
The sample's spawner is `AArena`. `Arena.h`:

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
	for (AHero* Theirs : Match::FindAll<AHero>())
	{
		if (Theirs->OwnerId == Player) return; // They came back, and still have it
	}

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

What's new here:

* **`ON(PlayerLeft)`** runs `Leave` when someone leaves the match.
* **`GiveOwnership(Player)`** makes the new hero theirs, so `Step` from step 1 runs with their keys. `OwnerId` says whose a hero is.
* **`Match::FindAll<AHero>()`** finds every hero in the match, in the same order on every machine.
* **`Restart` is a command**: a request that any player may send, here from the HUD's **Restart** button. It sends `FRestarted` to every Actor that hears it.
{% endtab %}
{% endtabs %}

The join handler runs on every machine, so each one makes the same player at the same corner. Whoever starts the match is a player too, and joins as it starts. Someone who lost their connection and comes back joins again, so the handler first looks for the player they already have. See [Players who come back](../simulated-code/events.md#players-who-come-back).

**What you should see:** once the scene is set up, a player for you in the first corner.

## Step 4: add the HUD

The HUD is ordinary UI code, not simulated. It runs every frame on this machine and reads the match.

{% tabs %}
{% tab title="Unity" %}
It writes everyone's score in one label and your own health in another. Save this as `Hud.cs`:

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

`isOwner` is true only for the player this machine moves. That's how the HUD finds your health.
{% endtab %}
{% tab title="Godot" %}
It writes everyone's score in one label and your own health in another. Save this as `hud.gd`:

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

`is_owner` is true only for the player this machine moves. That's how the HUD finds your health.
{% endtab %}
{% tab title="Godot C#" %}
It writes everyone's score in one label and your own health in another. Save this as `Hud.cs`:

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

`IsOwner` is true only for the player this machine moves. That's how the HUD finds your health.
{% endtab %}
{% tab title="Three.js" %}
It writes everyone's score in one element and your own health in another. Save this as `hud.ts`. The page calls it once a frame, in step 5:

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

`isOwner` is true only for the player this machine moves. That's how the HUD finds your health.
{% endtab %}
{% tab title="Unreal" %}
The sample shows each hero's score over its head, from `AHero::Tick` in step 1. The label starts with "you" where `IsOwner()` is true: the hero this machine moves.

Its HUD, `AArenaHud`, is a panel for playing together: **Open to others**, **Copy the room code**, a box for a friend's code, **Join**, **Leave** and **Restart**. It is an ordinary `AHUD`. The first buttons call the game instance's `UPurrMatch` subsystem. From `ArenaHud.cpp`:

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

**Restart** changes the match, so it goes through `SendCommand`. That asks the match to run `Restart` on every machine. Calling `Restart` on the arena directly would change nothing in the match.

[Host and join in Unreal](../unreal/playing-together.md) has the rest of `UPurrMatch`.
{% endtab %}
{% endtabs %}

Local code can read the match freely, but it can't change it.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
**What you should see:** nothing yet. You connect the HUD to its two texts in the next step.
{% endtab %}
{% tab title="Unreal" %}
**What you should see:** in the sample, a score over each hero, and the panel with its buttons.
{% endtab %}
{% endtabs %}

## Step 5: put the scene together

{% tabs %}
{% tab title="Unity" %}
1. **The shot.**
   * Create a sphere, scale it to 0.4 and remove its collider. The shot looks for hits itself, so it doesn't need one.
   * Add `Projectile`.
   * Set **Hit Effect** to a prefab of a short `ParticleSystem` that isn't looping and has **Stop Action** set to Destroy.
   * Make the sphere a prefab and delete it from the scene.
2. **The player.**
   * Create a capsule and add `Player`.
   * Set its **Projectile Prefab** to the shot prefab.
   * Make it a prefab and delete it from the scene.
3. **The arena.**
   * Add a plane for the floor, scaled to 2.
   * Create an empty GameObject and add `Spawner`.
   * Set its **Player Prefab** to the player prefab.
4. **The HUD.**
   * Create a Canvas with two `Text`s and add `Hud` to it.
   * Set its **Scores** and **Health** to the two texts.
5. Save the scene.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. **The actions.** In **Project Settings > Input Map**, add:
   * `move_left`, `move_right`, `move_forward` and `move_back`, bound to A, D, W and S,
   * `fire`, bound to Space.
2. **The shot.**
   * Create an `Area3D` with the shot's script.
   * Add a `CollisionShape3D` (a sphere of radius 0.2) and a small `MeshInstance3D`.
   * Set **Hit Effect** to a scene holding a short `GPUParticles3D` with **One Shot** and **Emitting** on.
   * Save it as `shot.tscn`.
3. **The player.**
   * Create a `RigidBody3D` with the player's script and **Lock Rotation** on.
   * Add a `CollisionShape3D` (a capsule) and a `MeshInstance3D` (a capsule).
   * Set **Shot Scene** to `shot.tscn`.
   * Save it as `player.tscn`.
4. **The arena.**
   * Make the main scene a `Node3D` with a camera and a light.
   * Add a floor: a `StaticBody3D` with a box shape and a mesh.
   * Add a `Node3D` with the spawner's script, and set its **Player Scene** to `player.tscn`.
5. **The HUD.**
   * Add a `CanvasLayer` with two `Label`s and the HUD's script.
   * Set its **Scores** and **Health** to the two labels.
{% endtab %}
{% tab title="Three.js" %}
1. Add two elements to the page for the HUD to write into, with the ids `scores` and `health`.
2. Save this as `main.ts`. It loads the game, draws it with Three.js, and gives each kind of entity a model:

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

const sim = await Simulation.load(game, { scene, canvas: renderer.domElement, start: true });
sim.models(Player, () => new THREE.Mesh(new THREE.CapsuleGeometry(0.5, 1), new THREE.MeshStandardMaterial()));
sim.models(Shot, () => new THREE.Mesh(new THREE.SphereGeometry(0.2), new THREE.MeshStandardMaterial()));

renderer.setAnimationLoop(() => {
    sim.frame();
    showHud(sim, scores, health);
    renderer.render(scene, camera);
});
```
{% endcode %}

`game/game.js` is written by the build, as in [Your first game](your-first-game.md).

The floor here is only drawn. The match has no floor of its own: players walk on a plane at the height they were made at.
{% endtab %}
{% tab title="Unreal" %}
The sample's level, `Arena`, is already made. It has the floor and walls, a camera, an `Arena`, six crates and three targets. It is the project's startup and default map.

The game mode is `AArenaMode`, declared in `ArenaHud.h`. It uses `AArenaHud` as the HUD. It has no pawn, since the arena gives each player a hero. The project's `Config/DefaultEngine.ini` makes it the game's mode:

```ini
[/Script/EngineSettings.GameMapsSettings]
GameDefaultMap=/Game/Arena.Arena
EditorStartupMap=/Game/Arena.Arena
GlobalDefaultGameMode=/Script/PurrArena.ArenaMode
```
{% endtab %}
{% endtabs %}

## Play it

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
Press Play.

**What you should see:** you are a capsule in a corner of the arena. WASD moves it, and Space shoots in the direction you last moved. The HUD lists your score and shows your health.
{% endtab %}
{% tab title="Three.js" %}
Run `npm run dev` and open the page.

**What you should see:** you are a capsule in a corner of the arena. WASD moves it, and Space shoots in the direction you last moved. The HUD lists your score and shows your health.
{% endtab %}
{% tab title="Unreal" %}
Press **Play**.

**What you should see:** your hero in a corner of the arena. WASD or the arrow keys move it, and Space or the left mouse button shoots the way it faces.
{% endtab %}
{% endtabs %}

Now bring in a second player, so there is somebody to shoot.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
They join as in [Your first game](your-first-game.md#6-add-a-second-player). Each new player appears in the next corner. Hit someone three times: they reappear at their corner, and your score goes up by one.
{% endtab %}
{% tab title="Unreal" %}
1. Press **Open to others**, then **Copy the room code**, and send the code to a friend.
2. They paste it in their own copy of the sample and press **Join**.

Each new player appears in the next corner. Three hits send a hero back to its corner and score a point for the shooter. Bringing down a target scores too. **Restart** starts everything over.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
For a menu with Host and Join buttons, use the [ready-made one](../multiplayer/where-a-match-is-played.md#a-ready-made-menu).
{% endtab %}
{% endtabs %}

## Details

{% tabs %}
{% tab title="Unity" %}
* **Where to snap.** Call `entity.Snap()` in the `[Simulate]` or `[On<T>]` method itself, not in a method that method calls.
* **Build the scene from code.** An editor script can make all of step 5 (`PrefabUtility.SaveAsPrefabAsset`, `EditorSceneManager.SaveScene`). Cheetah needs nothing more from a scene than its simulated scripts.
{% endtab %}
{% tab title="Godot" %}
**Whose keys.** Each machine moves its own player, and the server runs everyone's. A node nobody owns reads the server's player.
{% endtab %}
{% tab title="Godot C#" %}
**Whose keys.** Each machine moves its own player, and the server runs everyone's.
{% endtab %}
{% tab title="Three.js" %}
**Whose keys.** Each machine moves its own player, and the server runs everyone's. An entity nobody owns reads the server's input.
{% endtab %}
{% tab title="Unreal" %}
**Wait in the match's time.** After three hits, a `Target` goes down. It comes back three seconds later:

```cpp
FMatchTask ATarget::RiseLater()
{
	co_await Match::Wait(3);
	Rise();
}
```

It keeps the task in a `UPROPERTY() FMatchTask Rising`, so `Reset` can stop it with `Rising.Cancel()`. See [Timers and waiting](../simulated-code/waiting-and-timers.md).

**Start an effect from simulated code.** C++ has no `View(...)` lambda. Use a local event handler, as `ShowHit` does, or a method marked `VIEW_CALL()`. See [Showing the match on screen](../simulated-code/views.md).

**No snap.** The sample sends a hero home with `SetActorLocation` and has no snap call.

**Use Cheetah in your own project.** Copy `Plugins/Purr` into its `Plugins` folder, add `"Purr"` to `PublicDependencyModuleNames` in your module's `Build.cs`, and rebuild. See [Installation](../unreal/installation.md).
{% endtab %}
{% endtabs %}

## Next

* [Test your game](../testing/README.md): play this arena in automated tests, which press keys and check what happened.
* [Simulated scripts](../simulated-code/simulated-scripts.md): the rules the scripts above follow.
* [Spawning objects](../simulated-code/spawning.md): more on step 3.
* [Showing the match on screen](../simulated-code/views.md): more on local code like the particles and the HUD.
