---
description: Send a headset and hands to the match, so everyone sees them move.
---

# VR: a headset and hands

In VR, a player's headset and hands are input, like a stick or a button. Each player's machine sends where they are, and the match shows them to everyone.

You hold each one in a `TrackedTransform`: a position and a rotation, sent small and shown smoothly. This page does it for one hand.

## 1. Make the input

An [input type](your-own-input.md) with the hand in it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct VrInput : IInput
{
    // Where it is, and how it's turned
    public TrackedTransform hand;
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="vr_input.gd" %}
```gdscript
class_name VrInput
extends SimulatedInput

# Where it is, and how it's turned
var hand := TrackedTransform.new()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="VrInput.cs" %}
```csharp
public struct VrInput : IInput
{
    // Where it is, and how it's turned
    public TrackedTransform Hand;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="vr-input.ts" %}
```ts
import { Input, Quat, Vec3, type TrackedTransform } from "@purrnet/cheetah";

export class VrInput extends Input {
    // Where it is, and how it's turned
    hand: TrackedTransform = { position: Vec3.zero, rotation: Quat.identity };
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="VrPlayer.h" %}
```cpp
USTRUCT(BlueprintType)
struct FVrInput : public FMatchInput
{
	GENERATED_BODY()

	// Where it is, and how it's turned
	UPROPERTY(BlueprintReadWrite) FTrackedTransform Hand;
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## 2. Send the hand

An ordinary script on the play area reads the controller every frame:

{% tabs %}
{% tab title="Unity" %}
```csharp
// PurrRunner
using PurrNet.Cheetah.Unity;

public class VrRig : MonoBehaviour
{
    public static VrRig current;
    // The controller
    public Transform hand;

    void Awake() => current = this;

    void Update()
    {
        PurrRunner.current.SetInput(new VrInput { hand = InPlayArea(hand) });
    }

    TrackedTransform InPlayArea(Transform tracked) => new TrackedTransform(
        transform.InverseTransformPoint(tracked.position),
        Quaternion.Inverse(transform.rotation) * tracked.rotation);
}
```

Put it on the **XR Origin**, and drag in the controller that a **Tracked Pose Driver** moves.
{% endtab %}
{% tab title="Godot" %}
{% code title="vr_rig.gd" %}
```gdscript
class_name VrRig
extends XROrigin3D

static var mine: VrRig
var input := VrInput.new()

@onready var hand: XRController3D = $Hand


func _ready() -> void:
	mine = self


func _process(_delta: float) -> void:
	input.hand = TrackedTransform.new(hand.position, hand.quaternion)
	Purr.set_input(input)
```
{% endcode %}

Put it on the `XROrigin3D`, with an `XRController3D` named `Hand` under it.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="VrRig.cs" %}
```csharp
public partial class VrRig : XROrigin3D
{
    public static VrRig Mine;
    [Export] public XRController3D Hand;

    public override void _Ready() => Mine = this;

    public override void _Process(double delta)
    {
        Session.SetInput(new VrInput { Hand = new TrackedTransform(Hand.Position, Hand.Quaternion) });
    }
}
```
{% endcode %}

Put it on the `XROrigin3D`, and drag in its `XRController3D`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="rig.ts" %}
```ts
import { Quat, Vec3, type Simulation } from "@purrnet/cheetah";
import { Group, type Camera, type WebGLRenderer } from "three";
import { VrInput } from "./vr-input.js";

// The play area, in your scene
export const rig = new Group();
const input = new VrInput();

export function start(sim: Simulation, renderer: WebGLRenderer, camera: Camera) {
    const hand = renderer.xr.getControllerGrip(0);
    rig.add(camera, hand);

    renderer.setAnimationLoop(() => {
        const p = hand.position, q = hand.quaternion;
        input.hand = { position: new Vec3(p.x, p.y, p.z), rotation: new Quat(q.x, q.y, q.z, q.w) };
        sim.setInput(input);
        sim.frame();
    });
}
```
{% endcode %}

Call `start` once the match has loaded, and add `rig` to your scene.
{% endtab %}
{% tab title="Unreal" %}
{% code title="VrRig.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "VrRig.generated.h"

UCLASS()
class AVrRig : public AActor
{
	GENERATED_BODY()

public:
	static inline TWeakObjectPtr<AVrRig> Current;
	// The motion controller
	UPROPERTY(BlueprintReadWrite) TObjectPtr<USceneComponent> Hand;

	AVrRig() { PrimaryActorTick.bCanEverTick = true; }
	virtual void Tick(float DeltaSeconds) override;
};
```
{% endcode %}

{% code title="VrRig.cpp" %}
```cpp
#include "VrRig.h"

#include "Components/SceneComponent.h"
#include "VrPlayer.h"

void AVrRig::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Current = this;
	if (!Hand) return;

	FVrInput In;
	In.Hand = FTrackedTransform(Hand->GetRelativeTransform());
	Session::SetInput(In);
}
```
{% endcode %}

Give this Actor your camera and motion controllers under its root, and set `Hand` to one of the controllers.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Send where the hand is **in the play area**, not in the world. The match already knows where the player stands. A hand sent in world space would trail behind a player who walks.
{% endhint %}

## 3. Show it to everyone

The player's object keeps the hand's place and moves a model to it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class VrPlayer : SimulatedIdentity
{
    [Position] public Vector3 handAt;
    [Rotation] public Quaternion handTurn = Quaternion.identity;
    // A child: the model other players see
    public Transform hand;

    [Simulate]
    // The owner's input, on every machine
    void Follow(in VrInput input)
    {
        handAt = input.hand.position;
        handTurn = input.hand.rotation;
    }

    [View]
    // This machine, every frame
    void Show()
    {
        hand.localPosition = handAt;
        hand.localRotation = handTurn;
        // You see your controller instead
        hand.gameObject.SetActive(!isOwner);

        // Your play area goes where your player is
        if (isOwner)
            VrRig.current.transform.SetPositionAndRotation(transform.position, transform.rotation);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="vr_player.gd" %}
```gdscript
class_name VrPlayer
extends SimulatedIdentity

var hand_at := Vector3.ZERO
var hand_turn := Quaternion.IDENTITY


func _ready() -> void:
	Simulated.position(hand_at)
	Simulated.rotation(hand_turn)
	Simulated.on(tick, _follow)


# The owner's input, on every machine
func _follow(_delta: float, input: VrInput) -> void:
	hand_at = input.hand.position
	hand_turn = input.hand.rotation


# This machine, every frame
func _process(_delta: float) -> void:
	# A child: the model other players see
	var hand := $Hand as Node3D
	hand.position = hand_at
	hand.quaternion = hand_turn
	# You see your controller instead
	hand.visible = not is_owner

	# Your play area goes where your player is
	if is_owner:
		VrRig.mine.global_position = global_position
		VrRig.mine.quaternion = quaternion
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="VrPlayer.cs" %}
```csharp
public partial class VrPlayer : SimulatedIdentity
{
    [Position] public Vector3 HandAt;
    [Rotation] public Quaternion HandTurn = Quaternion.Identity;
    // A child: the model other players see
    [Export] public Node3D Hand;

    [Simulate]
    // The owner's input, on every machine
    void Follow(in VrInput input)
    {
        HandAt = input.Hand.Position;
        HandTurn = input.Hand.Rotation;
    }

    [View]
    // This machine, every frame
    void ShowHand()
    {
        Hand.Position = HandAt;
        Hand.Quaternion = HandTurn;
        // You see your controller instead
        Hand.Visible = !IsOwner;

        // Your play area goes where your player is
        if (IsOwner)
        {
            VrRig.Mine.GlobalPosition = GlobalPosition;
            VrRig.Mine.Quaternion = Quaternion;
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="vr-player.ts" %}
```ts
import { position, Quat, rotation, simulate, Simulated, Vec3, view } from "@purrnet/cheetah";
import type { Object3D } from "three";
import { rig } from "./rig.js";
import { VrInput } from "./vr-input.js";

export class VrPlayer extends Simulated {
    @position handAt = Vec3.zero;
    @rotation handTurn = Quat.identity;

    // The owner's input, on every machine
    @simulate follow(input: VrInput) {
        this.handAt = input.hand.position;
        this.handTurn = input.hand.rotation;
    }

    // This machine, every frame
    @view show(model: Object3D) {
        // The model other players see
        const hand = model.getObjectByName("Hand")!;
        hand.position.copy(this.handAt);
        hand.quaternion.copy(this.handTurn);
        // You see your controller instead
        hand.visible = !this.isOwner;

        // Your play area goes where your player is
        if (this.isOwner) {
            rig.position.copy(model.position);
            rig.quaternion.copy(model.quaternion);
        }
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="VrPlayer.h" %}
```cpp
UCLASS()
class AVrPlayer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(meta = (Position)) FVector HandAt = FVector::ZeroVector;
	UPROPERTY(meta = (Rotation)) FQuat HandTurn = FQuat::Identity;
	// The model other players see goes under it
	UPROPERTY(VisibleAnywhere) TObjectPtr<USceneComponent> Hand;

	AVrPlayer();
	// This machine, every frame
	virtual void Tick(float DeltaSeconds) override;

	// The owner's input, on every machine
	SIMULATE(WithOwner) void Follow(const FVrInput& In);
};
```
{% endcode %}

{% code title="VrPlayer.cpp" %}
```cpp
#include "VrPlayer.h"

#include "Components/SceneComponent.h"
#include "VrRig.h"

AVrPlayer::AVrPlayer()
{
	Hand = CreateDefaultSubobject<USceneComponent>(TEXT("Hand"));
	Hand->SetupAttachment(RootComponent);
}

void AVrPlayer::Follow(const FVrInput& In)
{
	HandAt = In.Hand.Location;
	HandTurn = In.Hand.Rotation;
}

void AVrPlayer::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	Hand->SetRelativeLocationAndRotation(HandAt, HandTurn);
	// You see your controller instead
	Hand->SetHiddenInGame(IsOwner(), true);

	AVrRig* Rig = AVrRig::Current.Get();
	// Your play area goes where your player is
	if (IsOwner() && Rig)
		Rig->SetActorLocationAndRotation(GetActorLocation(), GetActorRotation());
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

Walk by moving the player's object in simulated code, as in any game. The play area follows it.

## The head and the other hand

Do the same again: a field in the input, a field in the player and a model for each. A tracker on a foot or a tracked prop works the same way.

## Good to know

* **Draw your own hands from the headset**, as above. The match has them a tick later, so they would lag behind the ones you feel.
* **Decide what a hand does in simulated code.** What it grabs, hits or pushes is then the same for everyone.
* **A hand can be anywhere.** It comes from the player's machine, so a cheater can put it across the map. Check how far it is from the head before it opens a door.
* **Snap turns and teleports are single requests.** Send them as a [command](../../simulated-code/commands.md).

## Next

* [Your own input type](your-own-input.md): add a stick or a button to the same input.
* [Showing the match on screen](../../simulated-code/views.md): more on code that runs every frame.
