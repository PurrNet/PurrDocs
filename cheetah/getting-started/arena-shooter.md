---
description: Build a small arena shooter with Cheetah, step by step. Players shoot each other, lose health and score points.
---

# Make a small arena shooter

In this tutorial, you turn [your first game](your-first-game.md) into a small shooter. Players shoot with Space. After three hits, a player starts again at their spawn point, and the shooter gets a point.

You can play it after every step.

## 1. Shoot

This player walks with WASD and shoots with Space. It replaces the script of your first game:

{% tabs %}
{% tab title="Unity" %}
{% code title="Player.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class Player : SimulatedIdentity
{
    public float speed = 6;
    public Projectile projectilePrefab;
    public Vector3 facing = Vector3.forward;

    [Simulate]
    void Control()
    {
        var x = Input.GetAxisRaw("Horizontal");
        var z = Input.GetAxisRaw("Vertical");
        if (x != 0 || z != 0)
        {
            facing = new Vector3(x, 0, z).normalized;
            transform.localPosition += facing * speed * Match.deltaTime;
        }

        if (Input.GetKeyDown(KeyCode.Space)) Shoot();
    }

    void Shoot()
    {
        var at = transform.position + facing;
        var shot = Instantiate(projectilePrefab, at, Quaternion.identity);
        shot.direction = facing;
    }
}
```
{% endcode %}

`Instantiate` spawns the shot in the match, so every player sees it. The shot flies forward, and destroys itself after two seconds:

{% code title="Projectile.cs" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class Projectile : SimulatedIdentity
{
    public float speed = 12;
    public float age;
    public Vector3 direction;

    [Simulate]
    void Fly()
    {
        transform.localPosition += direction * speed * Match.deltaTime;
        age += Match.deltaTime;
        if (age >= 2) Destroy(gameObject);
    }
}
```
{% endcode %}

In the editor:

1. **The shot:** make a prefab of a small sphere with `Projectile`. Remove its collider. The script looks for hits itself, in step 2.
2. **The player:** on your player prefab, replace `Mover` with `Player`, and set **Projectile Prefab** to the shot. Give the prefab a **Capsule Collider**, so that shots can hit it.
3. **The arena:** add a floor, and give the spawner four **Spawn Points**, one in each corner, 1 meter above the floor.
{% endtab %}
{% tab title="Godot" %}
{% code title="player.gd" %}
```gdscript
class_name Player
extends SimulatedRigidBody3D

@export var speed := 6.0
@export var shot_scene: PackedScene
var facing := Vector3.FORWARD


#@simulate
func _control(_delta: float) -> void:
	var move := Input.get_vector(
			"move_left", "move_right", "move_forward", "move_back")
	var direction := Vector3(move.x, 0.0, move.y)
	linear_velocity = direction * speed
	if direction != Vector3.ZERO:
		facing = direction.normalized()

	if Input.is_action_just_pressed("fire"):
		var shot := shot_scene.instantiate() as Shot
		shot.position = position + facing
		shot.direction = facing
		add_sibling(shot)
```
{% endcode %}

`instantiate()` and `add_sibling` spawn the shot in the match, so every player sees it. The shot flies forward, and removes itself after two seconds:

{% code title="shot.gd" %}
```gdscript
class_name Shot
extends SimulatedArea3D

@export var speed := 12.0
var age := 0.0
var direction := Vector3.FORWARD


#@simulate
func _fly(delta: float) -> void:
	position += direction * speed * delta
	age += delta
	if age >= 2.0:
		queue_free()
```
{% endcode %}

In the editor:

1. **The keys:** in **Project Settings > Input Map**, add `move_left`, `move_right`, `move_forward` and `move_back` for A, D, W and S, and `fire` for Space.
2. **The shot:** make a scene `shot.tscn` with an `Area3D` as its root, and attach `shot.gd`. Add a `CollisionShape3D` with a small sphere, and a mesh.
3. **The player:** in `player.tscn`, change the type of the root to `RigidBody3D`, turn on **Lock Rotation**, and attach `player.gd` instead of `mover.gd`. Add a `CollisionShape3D` with a capsule. Set **Shot Scene** to `shot.tscn`.
4. **The arena:** in your main scene, add a floor: a `StaticBody3D` with a box shape and a mesh. Give the spawner four **Spawn Points**, one in each corner, 1 meter above the floor.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Player.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Player : SimulatedRigidBody3D
{
    [Export] public float Speed = 6;
    [Export] public PackedScene ShotScene;
    public Vector3 Facing = Vector3.Forward;

    [Simulate]
    void Control()
    {
        var move = Input.GetVector(
            "move_left", "move_right", "move_forward", "move_back");
        var direction = new Vector3(move.X, 0, move.Y);
        LinearVelocity = direction * Speed;
        if (direction != Vector3.Zero) Facing = direction.Normalized();

        if (Input.IsActionJustPressed("fire"))
        {
            var shot = ShotScene.Instantiate<Shot>();
            shot.Position = Position + Facing;
            shot.Direction = Facing;
            AddSibling(shot);
        }
    }
}
```
{% endcode %}

`Instantiate` and `AddSibling` spawn the shot in the match, so every player sees it. The shot flies forward, and removes itself after two seconds:

{% code title="Shot.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Shot : SimulatedArea3D
{
    [Export] public float Speed = 12;
    public float Age;
    public Vector3 Direction;

    [Simulate]
    void Fly()
    {
        Position += Direction * Speed * Match.DeltaTime;
        Age += Match.DeltaTime;
        if (Age >= 2) QueueFree();
    }
}
```
{% endcode %}

In the editor:

1. **The keys:** in **Project Settings > Input Map**, add `move_left`, `move_right`, `move_forward` and `move_back` for A, D, W and S, and `fire` for Space.
2. **The shot:** make a scene `shot.tscn` with an `Area3D` as its root, and attach `Shot.cs`. Add a `CollisionShape3D` with a small sphere, and a mesh.
3. **The player:** in `player.tscn`, change the type of the root to `RigidBody3D`, turn on **Lock Rotation**, and attach `Player.cs` instead of `Mover.cs`. Add a `CollisionShape3D` with a capsule. Set **Shot Scene** to `shot.tscn`.
4. **The arena:** in your main scene, add a floor: a `StaticBody3D` with a box shape and a mesh. Give the spawner four **Spawn Points**, one in each corner, 1 meter above the floor.
{% endtab %}
{% tab title="Three.js" %}
{% code title="src/player.ts" %}
```ts
import { defineEntity, Input, Match, Physics3D } from "@purrnet/cheetah";
import { simulate, Simulated, Vec2, Vec3 } from "@purrnet/cheetah";
import type { Devices } from "@purrnet/cheetah";
import { Shot } from "./shot.js";

// What a player presses
export class Controls extends Input {
    move = Vec2.zero;
    fire = false;

    sample(devices: Devices) {
        const k = devices.keyboard;
        const x = (k.d.pressed ? 1 : 0) - (k.a.pressed ? 1 : 0);
        const z = (k.s.pressed ? 1 : 0) - (k.w.pressed ? 1 : 0);
        this.move = new Vec2(x, z);
        this.fire = k.space.down;   // true once for each press
    }
}

export class PlayerState extends Simulated {
    speed = 6;
    facing = Vec3.back;

    @simulate control(input: Controls, body: Physics3D.CharacterController) {
        const move = new Vec3(input.move.x, 0, input.move.y);
        if (move.lengthSq() > 0) {
            this.facing = move.normalized();
            body.move(this.facing.scale(this.speed * Match.deltaTime));
        }

        if (input.fire) {
            Shot.spawn({
                position: this.position.add(this.facing),
                body: { velocity: this.facing.scale(12) },
            });
        }
    }
}

export const Player = defineEntity({
    state: PlayerState,
    controller: new Physics3D.CharacterController({
        radius: 0.5, height: 2,
    }),
});
```
{% endcode %}

`defineEntity` puts a script and its physics together. `Shot.spawn` spawns the shot in the match, so every player sees it. The shot flies with the velocity it gets, and destroys itself after two seconds:

{% code title="src/shot.ts" %}
```ts
import { defineEntity, Match, Physics3D } from "@purrnet/cheetah";
import { simulate, Simulated, type f32 } from "@purrnet/cheetah";

export class ShotState extends Simulated {
    age: f32 = 0;

    @simulate fly() {
        this.age += Match.deltaTime;
        if (this.age >= 2) this.destroy();
    }
}

export const Shot = defineEntity({
    state: ShotState,
    body: new Physics3D.Body({
        type: "dynamic", gravityScale: 0, bullet: true,
    }),
    sphere: new Physics3D.SphereCollider({ radius: 0.2, trigger: true }),
});
```
{% endcode %}

Spawn it instead of the `Mover`:

{% code title="src/spawner.ts" %}
```ts
import { Events, on, Simulated, Vec3, type i32 } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Spawner extends Simulated {
    static joined: i32 = 0;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        for (const player of Player.findAll())
            if (player.owner === e.player) return;   // they came back

        const i = Spawner.joined % 4;   // one of the four corners
        const at = new Vec3(i % 2 === 0 ? -4 : 4, 1, i < 2 ? -3 : 3);
        Player.spawn({ position: at, owner: e.player });
        Spawner.joined += 1;
    }

    @on(Events.PlayerLeft) static leave(e: Events.PlayerLeft) {
        for (const player of Player.findAll())
            if (player.owner === e.player) player.destroy();
    }
}
```
{% endcode %}

Delete `src/mover.ts`. In `src/main.ts`, replace the lines about `Mover` with these:

```ts
import { Player } from "./player.js";
import { Shot } from "./shot.js";
```

```ts
const capsule = new THREE.CapsuleGeometry(0.5, 1);
const ball = new THREE.SphereGeometry(0.2);
const orange = new THREE.MeshStandardMaterial({ color: "#f2a33a" });
const blue = new THREE.MeshStandardMaterial({ color: "#6aa7e8" });
sim.models(Player, (player) =>
    new THREE.Mesh(capsule, player.isOwner ? orange : blue));
sim.models(Shot, () => new THREE.Mesh(ball, orange));
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="ArenaPlayer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "ArenaPlayer.generated.h"

class AProjectile;

UCLASS()
class AArenaPlayer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 600;
	UPROPERTY(EditAnywhere) TSubclassOf<AProjectile> ProjectileClass;
	UPROPERTY() FVector Facing = FVector::ForwardVector;

	SIMULATE(WithOwner) void Control();
};
```
{% endcode %}

{% code title="ArenaPlayer.cpp" %}
```cpp
#include "ArenaPlayer.h"

#include "Projectile.h"

void AArenaPlayer::Control()
{
	FVector Way = FVector::ZeroVector;
	if (Input::IsKeyDown(EKeys::W)) Way.X += 1;
	if (Input::IsKeyDown(EKeys::S)) Way.X -= 1;
	if (Input::IsKeyDown(EKeys::D)) Way.Y += 1;
	if (Input::IsKeyDown(EKeys::A)) Way.Y -= 1;
	if (!Way.IsZero())
	{
		Facing = Way.GetSafeNormal();
		AddActorWorldOffset(Facing * Speed * Match::DeltaTime());
	}

	if (Input::WasKeyJustPressed(EKeys::SpaceBar))
	{
		const FVector At = GetActorLocation() + Facing * 100;
		AProjectile* Shot = Match::Spawn(ProjectileClass, At);
		Shot->Direction = Facing;
	}
}
```
{% endcode %}

`Match::Spawn` spawns the shot in the match, so every player sees it. The shot flies forward, and destroys itself after two seconds:

{% code title="Projectile.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "ArenaPlayer.h"
#include "Projectile.generated.h"

UCLASS()
class AProjectile : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float Speed = 1200;
	UPROPERTY() float Age = 0;
	UPROPERTY() FVector Direction = FVector::ForwardVector;

	SIMULATE() void Fly()
	{
		AddActorWorldOffset(Direction * Speed * Match::DeltaTime());
		Age += Match::DeltaTime();
		if (Age >= 2) Destroy();
	}
};
```
{% endcode %}

Build, then in the editor:

1. **The shot:** make a Blueprint of **Projectile** with a small **Sphere**. Set its **Collision Presets** to NoCollision. The code looks for hits itself, in step 2.
2. **The player:** make a Blueprint of **Arena Player** with a **Cylinder**. Set its **Collision Presets** to BlockAllDynamic, so that shots can hit it. Set **Projectile Class** to the shot's Blueprint.
3. **The arena:** add a floor, and put a **Player Start** in each corner. On the **Purr Player Spawner**, set **Player Class** to the new player's Blueprint.
{% endtab %}
{% endtabs %}

**What you should see:** press Play. You walk with WASD, and each press of Space fires one shot. In a [second editor](your-first-game.md#5-add-a-second-player), you see the same shots.

## 2. Hit someone

Now a shot takes health from the player it hits.

{% tabs %}
{% tab title="Unity" %}
Add this to `Player`:

```csharp
public int health = 3;
public int score;
public Vector3 spawnPoint;

[On<Events.EarlySpawned>]
void Begin() => spawnPoint = transform.position;

// True if this was the last hit
public bool TakeHit()
{
    health -= 1;
    return health == 0;
}

[Simulate]
void Respawn()
{
    if (health > 0) return;
    health = 3;
    transform.localPosition = spawnPoint;
    entity.Snap();   // jump there, don't slide
}
```

The shot has to know who fired it. In `Shoot`, add a line at the end:

```csharp
shot.shooter = this;
```

In `Projectile`, replace `Fly` with this:

```csharp
public Player shooter;

[Simulate]
void Fly()
{
    var step = speed * Match.deltaTime;
    var from = transform.position;
    if (Physics.SphereCast(from, 0.2f, direction, out var hit, step))
    {
        var target = hit.transform.GetComponent<Player>();
        if (target != null && target.TakeHit() && shooter != null)
            shooter.score += 1;
        Destroy(gameObject);
        return;
    }

    transform.localPosition += direction * step;
    age += Match.deltaTime;
    if (age >= 2) Destroy(gameObject);
}
```

`SphereCast` looks ahead as far as the shot flies in this tick, so a fast shot can't skip a player.
{% endtab %}
{% tab title="Godot" %}
First, put what a shot can hit into a separate script:

{% code title="target.gd" %}
```gdscript
class_name Target
extends SimulatedRigidBody3D

var health := 3
var score := 0


# True if this was the last hit
func take_hit() -> bool:
	health -= 1
	return health == 0
```
{% endcode %}

The shot uses `Target` instead of `Player`, because Godot can crash on closing when two scripts name each other.

In `player.gd`, change the second line to `extends Target`, and add this:

```gdscript
var spawn_point := Vector3.ZERO


#@on(early_spawned)
func _begin() -> void:
	spawn_point = position


#@simulate
func _respawn(_delta: float) -> void:
	if health > 0:
		return
	health = 3
	position = spawn_point
	Simulated.snap(self)    # jump there, don't slide
```

The shot has to know who fired it. In `_control`, add a line before `add_sibling(shot)`:

```gdscript
shot.shooter = self
```

Add this to `shot.gd`:

```gdscript
var shooter: Target


#@on(body_entered)
func _touched(body: Node3D) -> void:
	if body == shooter:
		return
	if body is Target and (body as Target).take_hit() and shooter != null:
		shooter.score += 1
	queue_free()
```

`body_entered` is Godot's own signal. Here, the match's physics emits it, so every machine agrees on the hit.
{% endtab %}
{% tab title="Godot C#" %}
Add this to `Player`:

```csharp
public int Health = 3;
public int Score;
public Vector3 SpawnPoint;

[On<Events.EarlySpawned>]
void Begin() => SpawnPoint = Position;

// True if this was the last hit
public bool TakeHit()
{
    Health -= 1;
    return Health == 0;
}

[Simulate]
void Respawn()
{
    if (Health > 0) return;
    Health = 3;
    Position = SpawnPoint;
    Entity.Snap();   // jump there, don't slide
}
```

The shot has to know who fired it. In `Control`, add a line before `AddSibling(shot)`:

```csharp
shot.Shooter = this;
```

Add this to `Shot`:

```csharp
public Player Shooter;

[On<Events.Touched>]
void Hit(Events.Touched touched)
{
    if (touched.Other == Shooter) return;
    if (touched.Other is Player target && target.TakeHit()
        && Shooter != null) Shooter.Score += 1;
    QueueFree();
}
```

`Events.Touched` comes from the match's physics, so every machine agrees on the hit.
{% endtab %}
{% tab title="Three.js" %}
Add this to `PlayerState`, and import `Events`, `on` and `type i32`:

```ts
health: i32 = 3;
score: i32 = 0;
spawnPoint = Vec3.zero;

@on(Events.EarlySpawned) begin() {
    this.spawnPoint = this.position;
}

takeHit(): void {
    this.health -= 1;
}

@simulate respawn() {
    if (this.health > 0) return;
    this.health = 3;
    this.position = this.spawnPoint;
    this.snap();   // jump there, don't slide
}
```

The shot has to know who fired it. In `Shot.spawn`, add a line below `position`:

```ts
state: { shooter: this },
```

Add this to `ShotState`, and import `on` and `PlayerState`:

```ts
shooter: PlayerState | null = null;

@on(Physics3D.Touched) hit(e: Physics3D.Touched) {
    const other = e.other, shooter = this.shooter;
    if (other === shooter) return;
    if (other instanceof PlayerState) {
        other.takeHit();
        if (other.health === 0 && shooter !== null) shooter.score += 1;
    }
    this.destroy();
}
```

`Physics3D.Touched` comes from the match's physics, so every machine agrees on the hit.
{% endtab %}
{% tab title="Unreal" %}
Add this to `AArenaPlayer`:

```cpp
UPROPERTY() int32 Health = 3;
UPROPERTY() int32 Score = 0;
UPROPERTY() FVector SpawnPoint = FVector::ZeroVector;

ON(EarlySpawned) void Begin() { SpawnPoint = GetActorLocation(); }

// True if this was the last hit
bool TakeHit()
{
	Health -= 1;
	return Health == 0;
}

SIMULATE() void Respawn()
{
	if (Health > 0) return;
	Health = 3;
	TeleportTo(SpawnPoint, GetActorRotation());   // jump there, don't slide
}
```

The shot has to know who fired it. In `Control`, add a line below `Shot->Direction = Facing;`:

```cpp
Shot->Shooter = this;
```

In `AProjectile`, replace `Fly` with this:

```cpp
UPROPERTY() TObjectPtr<AArenaPlayer> Shooter;

SIMULATE() void Fly()
{
	const FVector From = GetActorLocation();
	const FVector Step = Direction * Speed * Match::DeltaTime();
	FHitResult Hit;
	if (Match::SphereTrace(Hit, From, From + Step, 20))
	{
		AArenaPlayer* Target = Cast<AArenaPlayer>(Hit.GetActor());
		if (Target && Target->TakeHit() && Shooter) Shooter->Score += 1;
		Destroy();
		return;
	}

	AddActorWorldOffset(Step);
	Age += Match::DeltaTime();
	if (Age >= 2) Destroy();
}
```

`SphereTrace` looks ahead as far as the shot flies in this tick, so a fast shot can't skip a player.
{% endtab %}
{% endtabs %}

**What you should see:** open the second player again, and shoot them three times. They jump back to their spawn point.

You didn't send the health to anyone. Every machine counts the same hits, so it's the same everywhere.

## 3. Show where a shot lands

{% tabs %}
{% tab title="Unity" %}
Make a prefab of a short **Particle System** that doesn't loop, with **Stop Action** set to **Destroy**. Then make `Projectile` a `partial` class, and add a field for it:

```csharp
public GameObject hitEffect;
```

In `Fly`, add this above the first `Destroy(gameObject)`, and set **Hit Effect** on the shot's prefab:

```csharp
var point = hit.point;
View(() => Instantiate(hitEffect, point, Quaternion.identity));
```

`View(...)` is for things that players only see. Each machine spawns its own particles, and they aren't part of the match.
{% endtab %}
{% tab title="Godot" %}
Make a scene with a short `GPUParticles3D` that has **One Shot** and **Emitting** on. Then add this to `shot.gd`:

```gdscript
@export var _hit_effect: PackedScene


func _burst(at: Vector3) -> void:
	var burst := _hit_effect.instantiate() as Node3D
	burst.position = at
	add_sibling(burst)
```

In `_touched`, add this above `queue_free()`, and set **Hit Effect** in `shot.tscn`:

```gdscript
	var point := position
	Simulated.view(func(): _burst(point))
```

`Simulated.view(...)` is for things that players only see. Each machine spawns its own particles, and they aren't part of the match.
{% endtab %}
{% tab title="Godot C#" %}
Make a scene with a short `GpuParticles3D` that has **One Shot** and **Emitting** on. Then add a field for it to `Shot`:

```csharp
[Export] public PackedScene HitEffect;
```

In `Hit`, add this above `QueueFree()`, and set **Hit Effect** in `shot.tscn`:

```csharp
var point = Position;
View(() =>
{
    var burst = HitEffect.Instantiate<Node3D>();
    burst.Position = point;
    AddSibling(burst);
});
```

`View(...)` is for things that players only see. Each machine spawns its own particles, and they aren't part of the match.
{% endtab %}
{% tab title="Three.js" %}
These sparks are ordinary Three.js code:

{% code title="src/effects.ts" %}
```ts
import * as THREE from "three";
import type { Vec3 } from "@purrnet/cheetah";

export const effects = new THREE.Group();

const shape = new THREE.SphereGeometry(0.08);
const paint = new THREE.MeshBasicMaterial({ color: "#ffd75e" });

// 12 sparks that fly out for 0.4 seconds
export function burst(at: Vec3): void {
    const group = new THREE.Group();
    group.position.set(at.x, at.y, at.z);
    effects.add(group);
    const ways = Array.from({ length: 12 },
        () => new THREE.Vector3().randomDirection());
    for (const _ of ways) group.add(new THREE.Mesh(shape, paint));

    const began = performance.now();
    const fly = () => {
        const age = (performance.now() - began) / 1000;
        if (age > 0.4) return void group.removeFromParent();
        group.children.forEach((spark, i) =>
            spark.position.copy(ways[i]!).multiplyScalar(age * 4));
        requestAnimationFrame(fly);
    };
    fly();
}
```
{% endcode %}

In `src/main.ts`, add them to the scene with `scene.add(effects)`. In `hit`, add this above `this.destroy()`, and import `View` and `burst`:

```ts
const point = this.position;
View(() => burst(point));
```

`View(...)` is for things that players only see. Each page draws its own sparks, and they aren't part of the match.
{% endtab %}
{% tab title="Unreal" %}
Add this to `AProjectile`, and include `Kismet/GameplayStatics.h`:

```cpp
UPROPERTY(EditAnywhere) TObjectPtr<UParticleSystem> HitEffect;

VIEW_CALL() UFUNCTION() void ShowHit(const FVector& At)
{
	UGameplayStatics::SpawnEmitterAtLocation(this, HitEffect, At);
}
```

In `Fly`, add this above the first `Destroy()`, and set **Hit Effect** on the shot's Blueprint to a short particle system:

```cpp
ShowHit(Hit.ImpactPoint);
```

`VIEW_CALL()` is for things that players only see. Each machine spawns its own particles, and they aren't part of the match.
{% endtab %}
{% endtabs %}

**What you should see:** particles where a shot hits something.

## 4. Show the score

The HUD is an ordinary script. It reads the match every frame:

{% tabs %}
{% tab title="Unity" %}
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
        var players = FindObjectsByType<Player>(FindObjectsSortMode.None);
        foreach (var p in players)
        {
            text += $"Player {p.owner}: {p.score}\n";
            if (p.isOwner) health.text = $"Health: {p.health}";
        }
        scores.text = text;
    }
}
```
{% endcode %}

Put it on a Canvas with two `Text`s, and set **Scores** and **Health** to them. `isOwner` is true for the player that you control.

On Unity 6000.5 and newer, leave out `FindObjectsSortMode.None`.
{% endtab %}
{% tab title="Godot" %}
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

Put it on a `CanvasLayer` with two `Label`s, and set **Scores** and **Health** to them. `is_owner` is true for the player that you control.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Hud.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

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

Put it on a `CanvasLayer` with two `Label`s, and set **Scores** and **Health** to them. `IsOwner` is true for the player that you control.
{% endtab %}
{% tab title="Three.js" %}
{% code title="src/hud.ts" %}
```ts
import type { Simulation } from "@purrnet/three";
import { Player } from "./player.js";

const health = document.querySelector("#health")!;
const scores = document.querySelector("#scores")!;

export function showHud(sim: Simulation): void {
    let text = "";
    for (const p of sim.entities(Player)) {
        text += `Player ${p.state.owner}: ${p.state.score}\n`;
        if (p.isOwner) health.textContent = `Health: ${p.state.health}`;
    }
    scores.textContent = text;
}
```
{% endcode %}

In `index.html`, replace `<div id="hud"></div>` with this:

```html
<div id="hud"><div id="health"></div><pre id="scores"></pre></div>
```

In `src/main.ts`, call `showHud(sim)` right after `sim.frame()`. `isOwner` is true for the player that you control.
{% endtab %}
{% tab title="Unreal" %}
{% code title="ScoreHud.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "ArenaPlayer.h"
#include "EngineUtils.h"
#include "GameFramework/HUD.h"
#include "ScoreHud.generated.h"

UCLASS()
class AScoreHud : public AHUD
{
	GENERATED_BODY()

	void Say(const FString& Text, float X, float Y)
	{
		DrawText(Text, FLinearColor::White, X, Y, nullptr, 2);
	}

public:
	virtual void DrawHUD() override
	{
		Super::DrawHUD();
		float Y = 20;
		for (const AArenaPlayer* P : TActorRange<AArenaPlayer>(GetWorld()))
		{
			const int32 Number = P->OwnerId.Number;
			Say(FString::Printf(TEXT("Player %d: %d"), Number, P->Score), 20, Y);
			if (P->IsOwner())
				Say(FString::Printf(TEXT("Health: %d"), P->Health), 400, 20);
			Y += 40;
		}
	}
};
```
{% endcode %}

Make a Game Mode Blueprint with **HUD Class** set to **Score Hud** and **Default Pawn Class** set to **None**. In **World Settings**, set it as the **GameMode Override**. `IsOwner()` is true for the player that you control.
{% endtab %}
{% endtabs %}

**What you should see:** everyone's score, and your own health. After the third hit, the shooter's score goes up.

## Play it with friends

{% tabs %}
{% tab title="Unity" %}
Add the [ready-made menu](../multiplayer/where-a-match-is-played.md#use-the-ready-made-menu) with Host and Join buttons, and send your friends the room code.
{% endtab %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
Add a [menu with Host and Join buttons](../multiplayer/where-a-match-is-played.md), and send your friends the room code.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unreal" %}
## The Arena sample

There's also a finished game to look at: the **Arena** sample, in C++. It has crates to push, targets that move, and a menu to play with friends.

1. Download the [Arena sample](https://github.com/PurrNet/Cheetah/releases/latest/download/purr-unreal-arena.zip) and extract it into a new folder. Cheetah is in it.
2. Open `PurrArena.uproject`, and let Unreal rebuild the modules.
3. Press **Play**. Move with WASD, and shoot with Space or the left mouse button.

It needs [a supported Unreal Engine](../unreal/installation.md) and, on Windows, Visual Studio with **Game development with C++**. The code is in `Source/PurrArena`:

| File | What it shows |
|---|---|
| `Hero` | A player with a physics body, who takes damage from an event |
| `Bullet` | A shot that hits things |
| `Target` | Something that moves by itself, and waits three seconds with `co_await` |
| `Crate` | A body that shots push |
| `Arena` | A hero for each player, and a command to start again |
| `ArenaHud` | Buttons to open, join and leave a match |
{% endtab %}
{% endtabs %}

## Next

* [Test your game](../testing/README.md): let a test press the keys for you.
* [Spawning objects](../simulated-code/spawning.md): spawn and destroy more things.
* [Showing the match on screen](../simulated-code/views.md): animations, sounds and health bars.
