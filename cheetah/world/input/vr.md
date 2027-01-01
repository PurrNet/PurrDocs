---
description: Send a headset and hands to the match, so everyone sees them move.
---

# VR: a headset and hands

In VR, a player's headset and hands are input, like a stick or a button. Each player sends where theirs are, and everyone sees them move smoothly.

Store each one in a `TrackedTransform`, which holds a position and a rotation. This page does it for one hand.

## 1. Write the input

Create an [input type](your-own-input.md) with a field for the hand:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct VrInput : IInput
{
    public TrackedTransform hand;
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="vr_input.gd" %}
```gdscript
class_name VrInput
extends SimulatedInput

var hand := TrackedTransform.new()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="VrInput.cs" %}
```csharp
public struct VrInput : IInput
{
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
    hand: TrackedTransform = { position: Vec3.zero, rotation: Quat.identity };
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="VrInput.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "VrInput.generated.h"

USTRUCT(BlueprintType)
struct FVrInput : public FMatchInput
{
	GENERATED_BODY()

	UPROPERTY(BlueprintReadWrite) FTrackedTransform Hand;
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## 2. Send the hand

An ordinary script on the play area reads the controller every frame and sends its position:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah.Unity;

public class VrRig : MonoBehaviour
{
    public static VrRig current;
    public Transform hand;      // the controller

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
        var tracked = new TrackedTransform(Hand.Position, Hand.Quaternion);
        Session.SetInput(new VrInput { Hand = tracked });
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
        input.hand = {
            position: new Vec3(p.x, p.y, p.z),
            rotation: new Quat(q.x, q.y, q.z, q.w),
        };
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
	UPROPERTY(BlueprintReadWrite) TObjectPtr<USceneComponent> Hand;   // the motion controller

	AVrRig() { PrimaryActorTick.bCanEverTick = true; }
	virtual void Tick(float DeltaSeconds) override;
};
```
{% endcode %}

{% code title="VrRig.cpp" %}
```cpp
#include "VrRig.h"

#include "Components/SceneComponent.h"
#include "VrInput.h"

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
Send where the hand is **in the play area**, not in the world. In world space, the hand would trail behind a player who walks.
{% endhint %}

## 3. Show it to everyone

The player's object stores where the hand is, and moves a model there:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class VrPlayer : SimulatedIdentity
{
    [Position] public Vector3 handAt;
    [Rotation] public Quaternion handTurn = Quaternion.identity;
    public Transform hand;      // a child: the model that others see

    [Simulate]
    void Follow(in VrInput input)
    {
        handAt = input.hand.position;
        handTurn = input.hand.rotation;
    }

    [View]
    void Show()
    {
        hand.localPosition = handAt;
        hand.localRotation = handTurn;
        // The owner already sees their controller
        hand.gameObject.SetActive(!isOwner);

        // The play area follows the player
        if (isOwner)
            VrRig.current.transform.SetPositionAndRotation(
                transform.position, transform.rotation);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="vr_player.gd" %}
```gdscript
class_name VrPlayer
extends SimulatedIdentity

#@position
var hand_at := Vector3.ZERO
#@rotation
var hand_turn := Quaternion.IDENTITY


#@simulate
func _follow(_delta: float, input: VrInput) -> void:
	hand_at = input.hand.position
	hand_turn = input.hand.rotation


func _process(_delta: float) -> void:
	# The model that others see
	var hand := $Hand as Node3D
	hand.position = hand_at
	hand.quaternion = hand_turn
	# The owner already sees their controller
	hand.visible = not is_owner

	# The play area follows the player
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
    [Export] public Node3D Hand;      // a child: the model that others see

    [Simulate]
    void Follow(in VrInput input)
    {
        HandAt = input.Hand.Position;
        HandTurn = input.Hand.Rotation;
    }

    [View]
    void ShowHand()
    {
        Hand.Position = HandAt;
        Hand.Quaternion = HandTurn;
        // The owner already sees their controller
        Hand.Visible = !IsOwner;

        // The play area follows the player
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

    @simulate follow(input: VrInput) {
        this.handAt = input.hand.position;
        this.handTurn = input.hand.rotation;
    }

    @view show(model: Object3D) {
        // The model that others see
        const hand = model.getObjectByName("Hand")!;
        hand.position.copy(this.handAt);
        hand.quaternion.copy(this.handTurn);
        // The owner already sees their controller
        hand.visible = !this.isOwner;

        // The play area follows the player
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
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "VrInput.h"
#include "VrPlayer.generated.h"

UCLASS()
class AVrPlayer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(meta = (Position)) FVector HandAt = FVector::ZeroVector;
	UPROPERTY(meta = (Rotation)) FQuat HandTurn = FQuat::Identity;
	// Put the model that others see under it
	UPROPERTY(VisibleAnywhere) TObjectPtr<USceneComponent> Hand;

	AVrPlayer();
	virtual void Tick(float DeltaSeconds) override;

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
	// The owner already sees their controller
	Hand->SetHiddenInGame(IsOwner(), true);

	// The play area follows the player
	AVrRig* Rig = AVrRig::Current.Get();
	if (IsOwner() && Rig)
		Rig->SetActorLocationAndRotation(GetActorLocation(), GetActorRotation());
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

To walk, move the player's object in simulated code, as in any game. The play area follows it.

## Add the head and the other hand

Do the same for each: a field in the input, a field in the player and a model. A tracker on a foot or a tracked prop works the same way.

{% tabs %}
{% tab title="Unity / Godot C#" %}
A `TrackedTransform` is accurate to a tenth of a millimeter. For something that needs less, such as the hips, write `[Precision(0.001f)]` on the field. It is then sent in steps of a millimeter and takes less bandwidth.
{% endtab %}
{% tab title="Godot" %}
A `TrackedTransform` is accurate to a tenth of a millimeter. For something that needs less, such as the hips, write `#@precision(0.001)` above the field. It is then sent in steps of a millimeter and takes less bandwidth.
{% endtab %}
{% tab title="Three.js" %}
A `TrackedTransform` is accurate to a tenth of a millimeter. For something that needs less, such as the hips, write `@precision(0.001)` before the field. It is then sent in steps of a millimeter and takes less bandwidth.
{% endtab %}
{% tab title="Unreal" %}
An `FTrackedTransform` is accurate to a tenth of a millimeter. For something that needs less, such as the hips, add `meta = (Precision = 0.001)` to the field. It is then sent in steps of a millimeter and takes less bandwidth.
{% endtab %}
{% endtabs %}

## Good to know

* **Draw your own hands from the headset**, as above. The match's hands are a moment behind, which feels wrong on your own body.
* **Decide what a hand does in simulated code.** Then everyone agrees on what it grabs, hits or pushes.
* **A cheater can put their hands anywhere.** Check how far a hand is from the head before it opens a door.
* **Send snap turns and teleports as a [command](../../simulated-code/commands.md).** They happen once, unlike a stick that is held.
* **A turn is around the middle of the play area.** If the player stands elsewhere in the room, also move their object back by as much as the turn moved their head.

## Next

* [Your own input type](your-own-input.md): add a stick or a button to the same input.
* [Showing the match on screen](../../simulated-code/views.md): code that runs every frame.
