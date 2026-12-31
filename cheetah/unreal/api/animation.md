---
description: "API reference of Cheetah for Unreal. Animations that are part of the match."
version: ">=0.37.0"
---

# Animation

To learn how to use this, read [Animation that affects gameplay](../../world/animation.md).

## UPurrAnimatorComponent

`class UPurrAnimatorComponent : UActorComponent`

Plays an Animation Blueprint in the match: its state machines run in simulated code's ticks, the same on every machine, so a hit is held against the pose everyone sees. It plays the Skeletal Mesh Component of its Actor whose Anim Class is an Animation Blueprint, and simulated code sets that Blueprint's variables, which its transitions compare.

Animator->SetFloat(TEXT("Speed"), 300); Animator->SetTrigger(TEXT("Swing")); Every Get... reads in Tick and an Event Graph too, as the last frame showed the animator.

| Property | What it is |
|---|---|
| `FComponentReference Mesh` | What it plays, where its Actor has more than one Skeletal Mesh Component with an Animation Blueprint. |

| Method | What it does |
|---|---|
| `float GetFloat(FName Parameter) const` | The value of one of the Animation Blueprint's variables. |
| `int32 GetInteger(FName Parameter) const` | A whole number, or an enum as the number it is. |
| `bool GetBool(FName Parameter) const` | Whether a bool, or a trigger, is on. |
| `void SetFloat(FName Parameter, float Value, float DampTime = 0, float DeltaTime = 0)` | With a Damp Time it goes there over about so many seconds, a step each call: Delta Time is what a step takes, Match Delta Time. |
| `void SetInteger(FName Parameter, int32 Value)` | A whole number, or an enum by the number it is. |
| `void SetBool(FName Parameter, bool bValue)` | Turns a bool on or off. |
| `void SetTrigger(FName Parameter)` | Sets a bool that the first transition it lets through turns off again. |
| `void ResetTrigger(FName Parameter)` | Turns off what SetTrigger turned on, where no transition took it yet. |
| `void Play(FName State, int32 Layer = -1, float NormalizedTime = -1)` | Goes to a state at once, with no blend. A Layer of -1 is the first that has it, and a Normalized Time of -1 its start, or where it is if it plays already. |
| `void PlayInFixedTime(FName State, int32 Layer = -1, float FixedTime = -1)` | Goes to a state right away, with no blend, from Fixed Time seconds into it. |
| `void CrossFade(FName State, float NormalizedTransitionDuration, int32 Layer = -1, float NormalizedTimeOffset = 0)` | Blends to a state over a part of what plays now: 0.25 is a quarter of its length. |
| `void CrossFadeInFixedTime(FName State, float FixedTransitionDuration, int32 Layer = -1, float FixedTimeOffset = 0)` | Blends to a state over Fixed Transition Duration seconds. |
| `void Rebind()` | Starts it over, its variables as the Animation Blueprint has them. |
| `FString GetCurrentStateName(int32 Layer = 0) const` | As the Animation Blueprint names it. |
| `FAnimatorStateInfo GetCurrentAnimatorStateInfo(int32 Layer = 0) const` | What a layer plays now. While it blends, that's the state it comes from. |
| `FAnimatorStateInfo GetNextAnimatorStateInfo(int32 Layer = 0) const` | What it blends to: all zeros while it doesn't. |
| `bool IsInTransition(int32 Layer = 0) const` | Whether a layer is blending from one state to another. |
| `FAnimatorTransitionInfo GetAnimatorTransitionInfo(int32 Layer = 0) const` | How far a layer's blend is. All zeros while it doesn't blend. |
| `bool HasState(int32 Layer, FName State) const` | With a Layer of -1, whether any layer has it. |
| `static bool IsStateName(const FAnimatorStateInfo& Info, FName State)` | Whether what a state info tells is a state of a name: Swing, or with its layer's, Upper Body.Swing. |
| `int32 GetLayerIndex(FName Layer) const` | -1 for one it hasn't. |
| `float GetLayerWeight(int32 Layer) const` | How much of a layer shows over those below it, from 0 to 1. |
| `void SetLayerWeight(int32 Layer, float Weight)` | From 0 to 1. One whose weight the Animation Blueprint reads from a variable is that variable's again each tick. |
| `float GetPlayRate() const` | 1 is as the animations were made. |
| `void SetPlayRate(float Rate)` | Plays everything faster or slower: 1 is as the animations were made, 2 twice as fast. |
| `bool GetApplyRootMotion() const` | Whether they do: at first, where the Animation Blueprint's Root Motion Mode is Root Motion from Everything. |
| `void SetApplyRootMotion(bool bApply)` | Whether its animations move the Actor from now on. |
| `FVector GetDeltaPosition() const` | How far its animations' root went in the last tick, in the world. |
| `FRotator GetDeltaRotation() const` | How far its animations' root turned in the last tick. |
| `FQuat GetDeltaQuat() const` | How far its animations' root turned in the last tick, as a quaternion. |
| `FVector GetSocketLocation(FName Socket) const` | Where a socket or a bone is in the world, in this tick's pose. |
| `FRotator GetSocketRotation(FName Socket) const` | How a socket or a bone is turned in the world, in this tick's pose. |
| `FQuat GetSocketQuaternion(FName Socket) const` | How a socket or a bone is turned in the world, as a quaternion. |
| `FTransform GetSocketTransform(FName Socket) const` | Where a socket or a bone is in the world and how it's turned, in this tick's pose. |
| `FVector GetBoneLocation(FName Bone) const` | Where a bone is in the world, in this tick's pose. |
| `bool DoesSocketExist(FName Socket) const` | Whether its mesh has a socket or a bone of that name. |
| `void SetIKPosition(FName Bone, FVector Location)` | Where a hand or a foot reaches, by its bone. Its elbow or knee bends as it has to. |
| `void SetIKPositionWeight(FName Bone, float Weight)` | From 0, as it's animated, to 1. |
| `void SetIKRotation(FName Bone, FRotator Rotation)` | How that hand or foot is turned in the world. |
| `void SetIKRotation(FName Bone, const FQuat& Rotation)` | How that hand or foot is turned in the world, as a quaternion. |
| `void SetIKRotationWeight(FName Bone, float Weight)` | How much of that turn it takes: from 0, as it's animated, to 1. |
| `void SetIKHintPosition(FName Bone, FVector Location)` | Where the elbow or knee above the bone points. |
| `void SetIKHintPositionWeight(FName Bone, float Weight)` | How much the elbow or knee follows its hint: from 0, not at all, to 1. |
| `void SetLookAtPosition(FVector Location)` | The place in the world it looks at. SetLookAtWeight says how much it does. |
| `void SetLookAtWeight(float Weight, float BodyWeight = 0, float HeadWeight = 1, float EyesWeight = 0, float ClampWeight = 0.5f)` | How much of the look the whole, the body, the head and the eyes take, and how far the head may turn: a Clamp Weight of 0 lets it turn all the way, 1 not at all. |
| `void SetLookAtBone(FName Bone)` | What it looks with, where the skeleton has no bone named head. |
| `USkeletalMeshComponent* FindMesh(FString* Why = nullptr) const` | What it plays: Mesh, or the one Skeletal Mesh Component of its Actor with an Animation Blueprint. Null, and Why what to do. |

## FAnimatorStateInfo

`struct FAnimatorStateInfo`

What a layer of an animator plays, or goes on to.

| Property | What it is |
|---|---|
| `float NormalizedTime` | How many times it has played through, with how far it is through this one: 2.5 is half way through its third. |
| `float Length` | In seconds, at the speed it plays at. |
| `float Speed` | How fast its state plays: 1 is as the animation was made. |
| `float SpeedMultiplier` | What a variable of the Animation Blueprint makes that times, or 1. |
| `bool bLoop` | Whether it starts over when it ends. |

| Method | What it does |
|---|---|
| `bool IsName(FName State) const` | By its name in the Animation Blueprint, or with its layer's: Swing, or Upper Body.Swing. |

## FAnimatorTransitionInfo

`struct FAnimatorTransitionInfo`

Where a layer of an animator is between two states.

| Property | What it is |
|---|---|
| `float NormalizedTime` | From 0 to 1. |
| `float Duration` | In seconds. |
