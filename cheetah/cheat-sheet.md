---
description: Look up a line of Cheetah code. Spawning, ownership, commands, events, physics, UI and rooms, all on one page for your engine.
---

# Cheat sheet

Copy a line, and follow **More** when you want to know how it works.

## Write a simulated script

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Player : SimulatedIdentity
{
    public int hp = 3;            // the same on every machine
    [Local] public float flash;   // only on this machine
    public Slider healthBar;

    [On<Events.Spawned>]          // also EarlySpawned and Destroyed
    void Begin() => hp = 5;

    [Simulate]                    // every tick, in the match
    void Turn() => transform.Rotate(0, 90 * Match.deltaTime, 0);

    [View]                        // every frame, on this screen
    void Show() => healthBar.value = hp;
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
class_name Player
extends SimulatedIdentity   # or SimulatedCharacterBody3D and others

var hp := 3                 # the same on every machine
var _flash := 0.0           # only on this machine, because of the _


# Runs once. Also early_spawned and destroyed
#@on(spawned)
func _begin() -> void:
	hp = 5


# Runs every tick, in the match
#@simulate
func _move(delta: float) -> void:
	position += Vector3.FORWARD * delta


# Runs every frame, on this screen
func _process(_delta: float) -> void:
	($HealthBar as ProgressBar).value = hp
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public partial class Player : SimulatedIdentity
{
    public int Hp = 3;            // the same on every machine
    [Local] public float Flash;   // only on this machine
    [Export] public ProgressBar HealthBar;

    [On<Events.Spawned>]          // also EarlySpawned and Destroyed
    void Begin() => Hp = 5;

    [Simulate]                    // every tick, in the match
    void Move() => Position += Vector3.Forward * Match.DeltaTime;

    [View]                        // every frame, on this screen
    void Show() => HealthBar.Value = Hp;
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
import {
    Events, local, Match, on, simulate, Simulated, Vec3, view, type i32,
} from "@purrnet/cheetah";
import type { Object3D } from "three";

export class Player extends Simulated {
    hp: i32 = 3;               // the same on every machine
    @local flash = 0;          // only on this machine

    @on(Events.Spawned) begin() {   // also EarlySpawned and Destroyed
        this.hp = 5;
    }

    @simulate move() {         // every tick, in the match
        const step = new Vec3(0, 0, Match.deltaTime);
        this.position = this.position.add(step);
    }

    @view show(model: Object3D) {   // every frame, on this screen
        model.visible = this.hp > 0;
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Hero.generated.h"

UCLASS()
class AHero : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Hp = 3;   // the same on every machine
	float Flash = 0;            // only on this machine: no UPROPERTY

	// Runs once. Also EarlySpawned and Destroyed
	ON(Spawned) void Begin() { Hp = 5; }

	// Runs every tick, in the match
	SIMULATE() void Move()
	{
		AddActorWorldOffset(FVector(100 * Match::DeltaTime(), 0, 0));
	}

	// Runs every frame, on this screen
	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		SetActorHiddenInGame(Hp <= 0);
	}
};
```
{% endtab %}
{% endtabs %}

More: [Simulated scripts](simulated-code/simulated-scripts.md)

## Read input

{% tabs %}
{% tab title="Unity" %}
```csharp
// In a [Simulate] method: the input of the object's owner
float x = Input.GetAxisRaw("Horizontal");
bool run = Input.GetKey(KeyCode.LeftShift);        // held
bool jump = Input.GetKeyDown(KeyCode.Space);       // pressed this tick
bool fire = Input.GetMouseButtonDown(0);
float yaw = Camera.main.transform.eulerAngles.y;   // the owner's camera
Ray aim = Camera.main.ScreenPointToRay(Input.mousePosition);

// With the Input System
void Awake() => move = InputSystem.actions.FindAction("Move");

// In a [Simulate] method
Vector2 way = move.ReadValue<Vector2>();
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# In a #@simulate function: the input of the node's owner
var way := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
var fire := Input.is_action_pressed("fire")           # held
var jump := Input.is_action_just_pressed("jump")      # pressed this tick
var run := Input.is_key_pressed(KEY_SHIFT)
var click := Input.is_mouse_button_pressed(MOUSE_BUTTON_LEFT)
var camera := get_viewport().get_camera_3d()          # the owner's
var mouse := get_viewport().get_mouse_position()
var aim := camera.project_ray_normal(mouse)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
// In a [Simulate] method: the input of the node's owner
var way = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
bool fire = Input.IsActionPressed("fire");         // held
bool jump = Input.IsActionJustPressed("jump");     // pressed this tick
bool run = Input.IsKeyPressed(Key.Shift);
bool click = Input.IsMouseButtonPressed(MouseButton.Left);
var camera = GetViewport().GetCamera3D();          // the owner's camera
var mouse = GetViewport().GetMousePosition();
var aim = camera.ProjectRayNormal(mouse);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
// What each player sends every tick
export class Controls extends Input {
    move = Vec2.zero;
    run = false;
    jump = false;

    sample(devices: Devices) {
        this.move = devices.gamepad.leftStick;
        this.run = devices.keyboard.leftShift.pressed;   // held
        this.jump = devices.keyboard.space.down;   // pressed this tick
    }
}

// In a simulated class: the input of the object's owner
@simulate walk(controls: Controls) {
    if (controls.run) this.speed = 8;
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// In a SIMULATE(WithOwner) method: the input of the Actor's owner
const FVector2D Way = Input::Axis2D(MoveAction);
const bool bFire = Input::Triggered(FireAction);             // held
const bool bJump = Input::Started(JumpAction);               // pressed
const bool bRun = Input::IsKeyDown(EKeys::LeftShift);
const bool bUse = Input::WasKeyJustPressed(EKeys::E);
const double Yaw = Input::GetControlRotation().Yaw;          // camera
FHitResult Under;                                            // mouse
Input::GetHitResultUnderCursor(ECC_Visibility, false, Under);
```
{% endtab %}
{% endtabs %}

More: [Input](world/input/README.md), [the camera and the mouse](world/input/camera-and-pointer.md)

## Spawn and destroy

{% tabs %}
{% tab title="Unity" %}
```csharp
var shot = Instantiate(shotPrefab, transform.position, transform.rotation);
shot.speed = 20;             // set fields and the owner right after
shot.GiveOwnership(owner);

Destroy(shot.gameObject);    // another object
Destroy(gameObject);         // this one
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
var shot := shot_scene.instantiate() as Shot
shot.position = position
shot.speed = 20              # set fields and the owner before adding it
shot.give_ownership(owner_id)
add_sibling(shot)

shot.queue_free()            # another node
queue_free()                 # this one
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
var shot = ShotScene.Instantiate<Shot>();
shot.Position = Position;
shot.Speed = 20;             // set fields and the owner before adding it
shot.GiveOwnership(OwnerId);
AddSibling(shot);

shot.QueueFree();            // another node
QueueFree();                 // this one
```
{% endtab %}
{% tab title="Three.js" %}
```ts
const shot = Shot.spawn({
    speed: 20, position: this.position, owner: this.owner,
});

shot.destroy();   // another object
this.destroy();   // this one
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
AShot* Shot = Match::Spawn<AShot>(GetActorLocation(), GetActorRotation());
Shot->Speed = 2000;          // set fields and the owner right after
Shot->GiveOwnership(OwnerId);

Shot->Destroy();             // another Actor
Destroy();                   // this one
```
{% endtab %}
{% endtabs %}

More: [Spawn and destroy objects](simulated-code/spawning.md)

## Give players an object

{% tabs %}
{% tab title="Unity" %}
```csharp
[On<Events.PlayerJoined>]    // also PlayerLeft
void Join(Events.PlayerJoined e)
{
    var player = Instantiate(playerPrefab);
    player.GiveOwnership(e.player);
}

// owner is the player who controls this object
if (owner == id) RemoveOwnership();

// Find the object of one player, or of all of them
if (Match.TryGetPlayer<Player>(id, out var player)) player.hp = 3;
foreach (var each in Match.AllPlayers<Player>()) each.hp = 3;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Also player_left
#@on(Simulated.player_joined)
func _joined(id: int) -> void:
	var player := player_scene.instantiate() as Player
	player.give_ownership(id)
	add_child(player)

# owner_id is the player who controls this node. 0 is nobody
if owner_id == id:
	remove_ownership()

# Find the node of one player
for player: Player in Simulated.find_all(Player):
	if player.owner_id == id:
		player.hp = 3
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[On<Events.PlayerJoined>]    // also PlayerLeft
void Join(Events.PlayerJoined e)
{
    var player = PlayerScene.Instantiate<Player>();
    player.GiveOwnership(e.Player);
    AddChild(player);
}

// OwnerId is the player who controls this node
if (OwnerId == id) RemoveOwnership();

// Find the node of one player, or of all of them
if (Match.TryGetPlayer<Player>(id, out var player)) player.Hp = 3;
foreach (var each in Match.AllPlayers<Player>()) each.Hp = 3;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@on(Events.PlayerJoined)     // also PlayerLeft
static join(e: Events.PlayerJoined) {
    Player.spawn({ owner: e.player });
}

// owner is the player who controls this object
if (this.owner === id) this.removeOwnership();

// Find the object of one player
for (const player of Player.findAll())
    if (player.owner === id) player.hp = 3;
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Also PlayerLeft
ON(PlayerJoined) void Join(FPlayerID Player)
{
	AHero* Hero = Match::Spawn<AHero>(FVector::ZeroVector);
	Hero->GiveOwnership(Player);
}

// OwnerId is the player who controls this Actor
if (OwnerId == Player) RemoveOwnership();

// Find the Actor of one player
for (AHero* Hero : Match::FindAll<AHero>())
	if (Hero->OwnerId == Player) Hero->Hp = 3;
```
{% endtab %}
{% endtabs %}

More: [Ownership](simulated-code/ownership.md), [a player's object](simulated-code/player-objects.md)

## Change the match from UI

{% tabs %}
{% tab title="Unity" %}
```csharp
[Command, WithOwnership]     // only the owner can send it
public void Rename(string newName) => displayName = newName;

[Command]                    // any player can send it
public void Claim([Sender] PlayerID sender = default)
{
    GiveOwnership(sender);
}

// In your button's script
racer.Rename(text);
racer.Claim();
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Only the owner can send it
#@command @with_ownership
func rename(new_name: String) -> void:
	display_name = new_name

# Any player can send it
#@command @sender
func claim(sender: int) -> void:
	give_ownership(sender)

# In your button's script
Simulated.send_command(racer.rename, [text])
Simulated.send_command(racer.claim, [])
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[Command, WithOwnership]     // only the owner can send it
public void Rename(string newName) => DisplayName = newName;

[Command]                    // any player can send it
public void Claim([Sender] PlayerID sender = default)
{
    GiveOwnership(sender);
}

// In your button's script
racer.Rename(text);
racer.Claim();
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@command @withOwnership      // only the owner can send it
rename(newName: string) {
    this.displayName = newName;
}

@command                     // any player can send it
claim(sender?: Sender) {
    this.giveOwnership(sender!);
}

// In your page's code
racer.rename(text);
racer.claim();
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Only the owner can send it
COMMAND(WithOwnership) void Rename(const FString& NewName)
{
	DisplayName = NewName;
}

// Any player can send it
COMMAND(WithSender) void Claim(FPlayerID Sender)
{
	GiveOwnership(Sender);
}

// In your widget
Racer->SendCommand<&ARacer::Rename>(Text);
Racer->SendCommand<&ARacer::Claim>();
```
{% endtab %}
{% endtabs %}

More: [Commands](simulated-code/commands.md)

## Send an event

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Hit : IEvent { public int damage; }

public struct RoundOver : IEvent { public int number; }

player.Send(new Hit { damage = 1 });       // to one object
Match.Send(new RoundOver { number = 1 });  // to every object

[On<Hit>]
void Hurt(Hit hit) => hp -= hit.damage;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
signal hit(damage: int)

player.hit.emit(1)           # to one node

#@on(hit)
func _hurt(damage: int) -> void:
	hp -= damage

# For the whole match: an autoload named Events
extends SimulatedEvents
signal round_over(number: int)

Events.round_over.emit(1)    # to every node
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public struct Hit : IEvent { public int Damage; }

public struct RoundOver : IEvent { public int Number; }

player.Send(new Hit { Damage = 1 });       // to one node
Match.Send(new RoundOver { Number = 1 });  // to every node

[On<Hit>]
void Hurt(Hit hit) => Hp -= hit.Damage;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
export class Hit extends MatchEvent { damage: i32 = 1; }

export class RoundOver extends MatchEvent { number: i32 = 0; }

player.send(Hit, { damage: 1 });           // to one object
Match.send(RoundOver, { number: 1 });      // to every object

@on(Hit) hurt(hit: Hit) {
    this.hp -= hit.damage;
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
USTRUCT()
struct FStruck : public FMatchEvent
{
	GENERATED_BODY()
	UPROPERTY() int32 Damage = 1;
};

Hero->Send(FStruck{.Damage = 1});          // to one Actor
Match::Send(FRoundOver{.Number = 1});      // to every Actor

ON(Struck) void Hurt(const FStruck& Struck)
{
	Hp -= Struck.Damage;
}
```
{% endtab %}
{% endtabs %}

More: [Events](simulated-code/events.md), [the events you get from Cheetah](simulated-code/events/built-in-events.md)

## Play an effect

{% tabs %}
{% tab title="Unity" %}
```csharp
[On<Hit>, Local]             // plays right away
void PlayHit() => hitSound.Play();

[On<Hit>, Local, Verified]   // waits until the hit is certain
void ShowHit() => hitMarker.SetActive(true);

// In simulated code. The class must be partial
View(() => Instantiate(explosion, transform.position, transform.rotation));
View(verified: true, () => deathScreen.SetActive(true));
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Plays right away
#@on(hit) @local
func _play_hit(_damage: int) -> void:
	($HitSound as AudioStreamPlayer3D).play()

# Waits until the hit is certain
#@on(hit) @local @verified
func _show_hit(_damage: int) -> void:
	($HitMarker as Control).show()

# In simulated code
var at := global_position
Simulated.view(func():
	var effect := _explosion.instantiate() as Node3D
	get_tree().current_scene.add_child(effect)
	effect.global_position = at)
Simulated.view_verified(func(): ($DeathScreen as Control).show())
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[On<Hit>, Local]             // plays right away
void PlayHit() => HitSound.Play();

[On<Hit>, Local, Verified]   // waits until the hit is certain
void ShowHit() => HitMarker.Show();

// In simulated code
Vector3 at = GlobalPosition;
View(() =>
{
    var effect = Explosion.Instantiate<Node3D>();
    GetTree().CurrentScene.AddChild(effect);
    effect.GlobalPosition = at;
});
View(verified: true, () => DeathScreen.Show());
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@on(Hit) @local              // plays right away
playHit() {
    hitSound.play();
}

@on(Hit) @local @verified    // waits until the hit is certain
showHit() {
    hitMarker.show();
}

// In simulated code
View(() => playExplosion(at));
View({ verified: true }, () => deathScreen.open());
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Plays right away
ON(Struck, Local) UFUNCTION() void PlayHit(const FStruck& Struck)
{
	UGameplayStatics::PlaySound2D(this, HitSound);
}

// Waits until the hit is certain
ON(Struck, Local, Verified) UFUNCTION() void ShowHit(const FStruck& Struck)
{
	UGameplayStatics::PlaySound2D(this, CertainSound);
}

// Call it from simulated code. It can also be VIEW_CALL(Verified)
VIEW_CALL() UFUNCTION() void ShowExplosion(FVector At)
{
	UGameplayStatics::SpawnEmitterAtLocation(GetWorld(), Explosion, At);
}
```
{% endtab %}
{% endtabs %}

More: [Effects](simulated-code/effects.md)

## Show it on screen

{% tabs %}
{% tab title="Unity" %}
```csharp
[View]                       // every frame
void ShowArrow() => arrow.SetActive(isOwner);   // only for its owner

[OnChanged(nameof(open)), Local]   // when the field open changes
void PlayCreak(bool nowOpen) => creak.Play();

// In a HUD's Update
if (Match.TryGetLocalPlayer<Player>(out var me))
    label.text = me.hp.ToString();
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Runs every frame
func _process(_delta: float) -> void:
	($Arrow as Node3D).visible = is_owner   # only for its owner

# Runs when the field open changes
#@on_changed(open) @local
func _play_creak(_now_open: bool) -> void:
	($Creak as AudioStreamPlayer3D).play()

# In a HUD's _process
for player: Player in Simulated.find_all(Player):
	if player.is_owner:
		text = str(player.hp)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[View]                       // every frame
void ShowArrow() => Arrow.Visible = IsOwner;    // only for its owner

[OnChanged(nameof(Open)), Local]   // when the field Open changes
void PlayCreak(bool nowOpen) => Creak.Play();

// In a HUD's _Process
if (Match.TryGetLocalPlayer<Player>(out var me))
    Text = me.Hp.ToString();
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@view showArrow() {          // every frame
    arrow.visible = this.isOwner;   // only for its owner
}

@onChanged("open") @local    // when the field open changes
playCreak(nowOpen: boolean) {
    creak.play();
}

// In your page's code, every frame
for (const player of Player.findAll())
    if (player.isOwner) label.textContent = String(player.hp);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// In Tick, every frame
Arrow->SetVisibility(IsOwner());   // only for its owner

// Runs when the field bOpen changes
ON_CHANGED(bOpen, Local) UFUNCTION() void PlayCreak(bool bWas, bool bNow)
{
	UGameplayStatics::PlaySound2D(this, Creak);
}

// In a widget's NativeTick
for (AHero* Hero : Match::FindAll<AHero>())
	if (Hero->IsOwner()) Label->SetText(FText::AsNumber(Hero->Hp));
```
{% endtab %}
{% endtabs %}

More: [Views and UI](simulated-code/views.md), [when a field changes](simulated-code/views/field-changes.md)

## Wait

{% tabs %}
{% tab title="Unity" %}
```csharp
[On<Events.Spawned>]
async PurrTask Explode()
{
    await Wait.Seconds(3);
    Destroy(gameObject);
}

// A cooldown, in a [Simulate] method
if (Match.time < readyAt) return;
readyAt = Match.time + 0.5f;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
#@on(spawned)
func _begin() -> void:
	explode()

func explode() -> void:
	await get_tree().create_timer(3.0).timeout
	queue_free()

# A cooldown, in a #@simulate function
if Match.time < ready_at:
	return
ready_at = Match.time + 0.5
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[On<Events.Spawned>]
async PurrTask Explode()
{
    await Wait.Seconds(3);
    QueueFree();
}

// A cooldown, in a [Simulate] method
if (Match.Time < ReadyAt) return;
ReadyAt = Match.Time + 0.5f;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@on(Events.Spawned) async explode() {
    await Match.wait(3);
    this.destroy();
}

// A cooldown, in a @simulate method
if (Match.time < this.readyAt) return;
this.readyAt = Match.time + 0.5;
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
ON(Spawned) FMatchTask Explode()
{
	co_await Match::Wait(3);
	Destroy();
}

// A cooldown, in a SIMULATE() method
if (Match::Time() < ReadyAt) return;
ReadyAt = Match::Time() + 0.5f;
```
{% endtab %}
{% endtabs %}

More: [Waiting and timers](simulated-code/waiting-and-timers.md)

## Roll a random number

{% tabs %}
{% tab title="Unity" %}
```csharp
int damage = Random.Range(5, 21);         // 5 to 20
float angle = Random.Range(0f, 360f);
bool crit = Random.value < 0.05f;         // 5% of the time
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
var damage := randi_range(5, 20)
var angle := randf_range(0.0, 360.0)
var crit := randf() < 0.05                # 5% of the time
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
int damage = GD.RandRange(5, 20);
bool crit = GD.Randf() < 0.05f;           // 5% of the time
```
{% endtab %}
{% tab title="Three.js" %}
```ts
const damage = Math.floor(5 + Math.random() * 16);   // 5 to 20
const angle = Math.random() * 360;
const crit = Math.random() < 0.05;                   // 5% of the time
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
const int32 Damage = Match::RandRange(5, 20);
const float Angle = Match::FRandRange(0.f, 360.f);
const bool bCrit = Match::FRand() < 0.05f;   // 5% of the time
```
{% endtab %}
{% endtabs %}

More: [Random numbers](simulated-code/random.md)

## Move a character

{% tabs %}
{% tab title="Unity" %}
```csharp
// controller is this object's CharacterController
[Simulate]
void Walk()
{
    if (controller.isGrounded)
        fall = Input.GetButtonDown("Jump") ? 5 : -2;
    fall += -20 * Match.deltaTime;
    float x = Input.GetAxisRaw("Horizontal") * 6;
    float z = Input.GetAxisRaw("Vertical") * 6;
    controller.Move(new Vector3(x, fall, z) * Match.deltaTime);
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# In a class that extends SimulatedCharacterBody3D
#@simulate
func _walk(delta: float) -> void:
	var way := Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
	velocity.x = way.x * 5
	velocity.z = way.y * 5
	if not is_on_floor():
		velocity += get_gravity() * delta
	elif Input.is_action_just_pressed("ui_accept"):
		velocity.y = 6
	move_and_slide()
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
// In a class that extends SimulatedCharacterBody3D
[Simulate]
void Walk()
{
    var way = Input.GetVector("ui_left", "ui_right", "ui_up", "ui_down");
    var velocity = new Vector3(way.X * 5, Velocity.Y, way.Y * 5);
    if (!IsOnFloor())
        velocity += GetGravity() * Match.DeltaTime;
    else if (Input.IsActionJustPressed("ui_accept"))
        velocity.Y = 6;
    Velocity = velocity;
    MoveAndSlide();
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@simulate walk(
    controller: Physics3D.CharacterController, controls: Controls,
) {
    if (controller.isGrounded) this.fall = controls.jump ? 6 : -2;
    this.fall += -20 * Match.deltaTime;
    const way = controls.move;
    const move = new Vec3(way.x * 5, this.fall, -way.y * 5);
    controller.move(move.scale(Match.deltaTime));
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Movement is this Actor's UPurrCharacterMovement
SIMULATE(WithOwner) void Walk()
{
	const FVector2D Way = Input::Axis2D(MoveAction);
	Movement->AddMovementInput(FVector(Way.Y, Way.X, 0));
	if (Input::Triggered(JumpAction)) Movement->Jump();
}
```
{% endtab %}
{% endtabs %}

More: [Characters](world/physics/character.md)

## Push a body

{% tabs %}
{% tab title="Unity" %}
```csharp
// rb is this object's PurrRigidbody
rb.AddForce(Vector3.up * 5, ForceMode.Impulse);   // one push
rb.AddForce(Vector3.forward * 10);                // while you hold a key
rb.linearVelocity = Vector3.zero;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# In a class that extends SimulatedRigidBody3D
apply_central_impulse(Vector3.UP * 5)        # one push
apply_central_force(Vector3.FORWARD * 10)    # while you hold a key
linear_velocity = Vector3.ZERO
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
// In a class that extends SimulatedRigidBody3D
ApplyCentralImpulse(Vector3.Up * 5);         // one push
ApplyCentralForce(Vector3.Forward * 10);     // while you hold a key
LinearVelocity = Vector3.Zero;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@simulate push(body: Physics3D.Body) {
    body.impulse = new Vec3(0, 5, 0);        // one push
    body.force = new Vec3(0, 0, 10);         // while you hold a key
    body.velocity = Vec3.zero;
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Body is this Actor's UPurrBodyComponent
Body->AddImpulse(FVector(0, 0, 500), true);  // one push
Body->AddForce(FVector(1000, 0, 0), true);   // while you hold a key
Body->SetPhysicsLinearVelocity(FVector::ZeroVector);
```
{% endtab %}
{% endtabs %}

More: [Moving bodies](world/physics/moving-bodies.md)

## Cast a ray, or find what is near

{% tabs %}
{% tab title="Unity" %}
```csharp
if (Physics.Raycast(rb.position, Vector3.forward, out RaycastHit hit, 50f))
{
    var enemy = hit.collider.GetComponent<Enemy>();
    if (enemy != null) enemy.hp--;
}

foreach (var near in Physics.OverlapSphere(rb.position, 2))
    if (near.TryGetComponent(out Enemy enemy)) enemy.hp--;
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# ray is a RayCast3D under this node
if ray.is_colliding() and ray.get_collider() is Enemy:
	var enemy := ray.get_collider() as Enemy
	enemy.hp -= 1

var ball := SphereShape3D.new()
ball.radius = 2.0
var query := PhysicsShapeQueryParameters3D.new()
query.shape = ball
query.transform = global_transform
for near in get_world_3d().direct_space_state.intersect_shape(query):
	if near.collider is Enemy:
		(near.collider as Enemy).hp -= 1
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
// Ray is a RayCast3D under this node
if (Ray.IsColliding() && Ray.GetCollider() is Enemy enemy) enemy.Hp--;

var space = GetWorld3D().DirectSpaceState;
var query = new PhysicsShapeQueryParameters3D
{
    Shape = new SphereShape3D { Radius = 2f },
    Transform = GlobalTransform,
};
var found = space.IntersectShape(query);
foreach (var near in found)
    if (near["collider"].As<Node3D>() is Enemy enemy) enemy.Hp--;
```
{% endtab %}
{% tab title="Three.js" %}
```ts
const to = this.position.add(new Vec3(0, 0, 50));
const hit = Physics3D.raycast(this.position, to, { ignore: this });
if (hit !== null) this.place = hit.point;

const ball = new Physics3D.SphereCollider({ radius: 2 });
this.near = Physics3D.overlap(ball, this.position).length;
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
const FVector From = GetActorLocation();
const FVector To = From + GetActorForwardVector() * 5000;
FHitResult Hit;
if (Match::LineTrace(Hit, From, To, this))
	if (AEnemy* Enemy = Cast<AEnemy>(Hit.GetActor())) Enemy->Hp--;

TArray<AEnemy*> Near;
Match::SphereOverlapActors(Near, GetActorLocation(), 200, this);
for (AEnemy* Enemy : Near) Enemy->Hp--;
```
{% endtab %}
{% endtabs %}

More: [Raycasts and queries](world/physics/queries.md)

## React to a touch

{% tabs %}
{% tab title="Unity" %}
```csharp
[On<Events.Touched>]         // Events.Parted for the Exit messages
void OnTriggerEnter(Collider other)
{
    if (other.TryGetComponent(out Coin coin)) Destroy(coin.gameObject);
}

[On<Events.Touched>]
void OnCollisionEnter(Collision collision)
{
    if (collision.relativeVelocity.magnitude > 8) hp--;
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# On an Area3D or a RigidBody3D. Also body_exited
#@on(body_entered)
func _entered(body: Node3D) -> void:
	if body is Coin:
		body.queue_free()
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
[On<Events.Touched>]         // also Events.Parted
void Collect(Events.Touched touch)
{
    if (touch.Other is Coin coin) coin.QueueFree();
}

[On<Events.Hit>]             // two bodies that meet with some speed
void Bump(Events.Hit hit)
{
    if (hit.Speed > 8) Hp--;
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
@on(Physics3D.Touched)       // also Physics3D.Parted
collect(touch: Physics3D.Touched) {
    if (touch.other instanceof Coin) touch.other.destroy();
}

@on(Physics3D.Hit)           // two bodies that meet with some speed
bump(hit: Physics3D.Hit) {
    if (hit.speed > 8) this.hp--;
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Also Parted
ON(Touched) void Collect(const FTouched& Touch)
{
	if (ACoin* Coin = Cast<ACoin>(Touch.Other)) Coin->Destroy();
}

// Two bodies that meet with some speed
ON(Hit) void Bump(const FHit& Hit)
{
	if (Hit.Speed > 800) Hp--;
}
```
{% endtab %}
{% endtabs %}

More: [Collisions and triggers](world/physics/touches.md)

## Find objects

{% tabs %}
{% tab title="Unity" %}
```csharp
foreach (var enemy in FindAll<Enemy>()) enemy.hp--;

public Enemy target;         // a field can keep one

if (target != null) target.hp--;   // null after it is destroyed
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
for enemy: Enemy in Simulated.find_all(Enemy):
	enemy.hp -= 1

var target: Enemy            # a field can keep one

if target != null:           # null after it is destroyed
	target.hp -= 1
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
foreach (var enemy in FindAll<Enemy>()) enemy.Hp--;

public Enemy Target;         // a field can keep one

if (Target != null) Target.Hp--;   // null after it is destroyed
```
{% endtab %}
{% tab title="Three.js" %}
```ts
for (const enemy of Enemy.findAll()) enemy.hp--;

target: Enemy | null = null;   // a field can keep one

if (this.target !== null) this.target.hp--;   // null once destroyed
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
for (AEnemy* Enemy : Match::FindAll<AEnemy>()) Enemy->Hp--;

UPROPERTY() TObjectPtr<AEnemy> Target;   // a field can keep one

if (Target) Target->Hp--;    // null after it is destroyed
```
{% endtab %}
{% endtabs %}

More: [Finding objects](simulated-code/spawning/finding-objects.md)

## Keep a list or a map

{% tabs %}
{% tab title="Unity" %}
```csharp
public Dictionary<PlayerID, int> points = new();

public List<PlayerID> recent = new();

points[player] = points.GetValueOrDefault(player) + 1;
recent.Add(player);
if (recent.Count > 5) recent.RemoveAt(0);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
var points: Dictionary[int, int] = {}   # always write the type

var recent: Array[int] = []

points[player] = points.get(player, 0) + 1
recent.append(player)
if recent.size() > 5:
	recent.pop_front()
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public Dictionary<PlayerID, int> Points = new();

public List<PlayerID> Recent = new();

Points[player] = Points.GetValueOrDefault(player) + 1;
Recent.Add(player);
if (Recent.Count > 5) Recent.RemoveAt(0);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
points = new Map<PlayerID, i32>();

recent: PlayerID[] = [];

this.points.set(player, (this.points.get(player) ?? 0) + 1);
this.recent.push(player);
if (this.recent.length > 5) this.recent.shift();
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
UPROPERTY() TMap<FPlayerID, int32> Points;

UPROPERTY() TArray<FPlayerID> Recent;

Points.FindOrAdd(Player)++;
Recent.Add(Player);
if (Recent.Num() > 5) Recent.RemoveAt(0);
```
{% endtab %}
{% endtabs %}

More: [Lists and maps](simulated-code/collections.md)

## Host, join and leave

{% tabs %}
{% tab title="Unity" %}
```csharp
// In your menu's script
var hosted = await Session.OpenAsync();
label.text = hosted.ok ? "Room: " + hosted.room : hosted.message;

var joined = await Session.JoinAsync(code);
label.text = joined.ok ? "Joined" : joined.message;

Session.Leave();
label.text = Session.players.Count + " playing";
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# In your menu's script
var hosted := await Session.open_async()
text = "Room: " + hosted.room if hosted.ok else hosted.message

var joined := await Session.join_async(code)
text = "Joined" if joined.ok else joined.message

Session.leave()
text = "%d playing" % Session.players.size()
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
// In your menu's script
var hosted = await Session.OpenAsync();
Text = hosted.Ok ? "Room: " + hosted.Room : hosted.Message;

var joined = await Session.JoinAsync(code);
Text = joined.Ok ? "Joined" : joined.Message;

Session.Leave();
Text = Session.Players.Count + " playing";
```
{% endtab %}
{% tab title="Three.js" %}
```ts
// In your page's code
const hosted = await Session.open();
label.textContent = hosted.ok ? "Room: " + hosted.room : hosted.message;

const joined = await Session.join(code);
label.textContent = joined.ok ? "Joined" : joined.message;

Session.leave();
label.textContent = Session.players.length + " playing";
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// In your menu widget
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Open(FPurrSessionDone::CreateWeakLambda(this,
	[this](const FPurrSessionResult& Result)
	{
		Show(Result.bOk ? Result.Room : Result.Message);
	}));

Match->Join(Code, FPurrSessionDone::CreateWeakLambda(this,
	[this](const FPurrSessionResult& Result)
	{
		Show(Result.bOk ? TEXT("Joined") : Result.Message);
	}));

Match->Leave();
const int32 Playing = Match->GetPlayers().Num();
```
{% endtab %}
{% endtabs %}

More: [Host, join and leave](multiplayer/where-a-match-is-played.md)

## Test with two players

{% tabs %}
{% tab title="Unity" %}
Open the project in a second editor, with Multiplayer Play Mode or ParrelSync. Press **Play** in both, and the second one joins by itself.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2. Press Play, and the second window joins by itself.
{% endtab %}
{% tab title="Three.js" %}
Open the page in two browser windows. Press your Host button in one, and join with its code in the other.
{% endtab %}
{% tab title="Unreal" %}
In the menu beside **Play**, pick **Standalone Game** twice. The second window joins by itself.
{% endtab %}
{% endtabs %}

More: [Testing](testing/README.md)

## Look up a name

{% tabs %}
{% tab title="Unity" %}
Every type and method is in the [API reference](unity/api/README.md).
{% endtab %}
{% tab title="Godot" %}
Every type and method is in the [API reference](godot/api/README.md).
{% endtab %}
{% tab title="Godot C#" %}
Every type and method is in the [API reference](godot-csharp/api/README.md).
{% endtab %}
{% tab title="Three.js" %}
Every type and method is in the [API reference](three-js/api/README.md).
{% endtab %}
{% tab title="Unreal" %}
Every type and method is in the [API reference](unreal/api/README.md).
{% endtab %}
{% endtabs %}
