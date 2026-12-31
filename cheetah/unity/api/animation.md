---
description: "API reference of Cheetah for Unity. Animations that are part of the match."
---

# Animation

To learn how to use this, read [Animation that affects gameplay](../../world/animation.md).

## PurrAnimator

`class PurrAnimator : MonoBehaviour`

The match's animator, the same on every machine. It has the members of Unity's Animator. In simulated code, use `GetComponent<PurrAnimator>()`. This machine's own code (`Update`, a `[View]`) reads what the match shows this frame. What it would change (`SetFloat`, `Play`, `speed`) stays as the match has it, with an error that says so.

| Property | What it is |
|---|---|
| `RuntimeAnimatorController runtimeAnimatorController` | The Animator Controller it plays. |
| `Avatar avatar` | The avatar its humanoid animations use. |
| `bool applyRootMotion` | Moves the object by the animation's own movement. |
| `bool isHuman` | Whether its avatar is a humanoid. |
| `bool hasRootMotion` | Whether the animation moves the object. |
| `bool isInitialized` | Whether the match shows this object, with its animator. |
| `float speed` | How fast the animator plays. 1 is normal, 0 stops it. |
| `int layerCount` | How many layers it has. |
| `int parameterCount` | How many parameters it has. |
| `Vector3 deltaPosition` | How far the animation moved the object this tick, in the world. |
| `Quaternion deltaRotation` | How much the animation turned the object this tick, around its own axes. |

| Method | What it does |
|---|---|
| `static int StringToHash(string name)` | The number for a name, which every method here also takes. Keep it in a `static readonly` field instead of passing the name each tick. |
| `float GetFloat(string name)`<br>`float GetFloat(int id)` | A float parameter's value, or 0 if there is none by that name. |
| `bool GetBool(string name)`<br>`bool GetBool(int id)` | A bool parameter's value, or false if there is none by that name. |
| `int GetInteger(string name)`<br>`int GetInteger(int id)` | An int parameter's value, or 0 if there is none by that name. |
| `void SetFloat(string name, float value)`<br>`void SetFloat(int id, float value)` | Sets a float parameter. Simulated code only. |
| `void SetFloat(string name, float value, float dampTime, float deltaTime)`<br>`void SetFloat(int id, float value, float dampTime, float deltaTime)` | Moves a float parameter smoothly toward a value, in about `dampTime` seconds. Call it every tick, with [`Match.DeltaTime`](match.md#match). Simulated code only. |
| `void SetBool(string name, bool value)`<br>`void SetBool(int id, bool value)` | Sets a bool parameter. Simulated code only. |
| `void SetInteger(string name, int value)`<br>`void SetInteger(int id, int value)` | Sets an int parameter. Simulated code only. |
| `void SetTrigger(string name)`<br>`void SetTrigger(int id)` | Sets a trigger, which stays on until a transition uses it. Simulated code only. |
| `void ResetTrigger(string name)`<br>`void ResetTrigger(int id)` | Turns a trigger off before a transition uses it. Simulated code only. |
| `string GetLayerName(int layerIndex)` | A layer's name. |
| `int GetLayerIndex(string layerName)` | A layer's index, or -1 if there is none by that name. |
| `float GetLayerWeight(int layerIndex)` | How much a layer shows, from 0 to 1. |
| `void SetLayerWeight(int layerIndex, float weight)` | Sets how much a layer shows, from 0 to 1. Simulated code only. |
| `AnimatorStateInfo GetCurrentAnimatorStateInfo(int layerIndex)` | The state a layer is in. |
| `AnimatorStateInfo GetNextAnimatorStateInfo(int layerIndex)` | The state a layer is changing to. Empty when it isn't changing. |
| `AnimatorTransitionInfo GetAnimatorTransitionInfo(int layerIndex)` | The transition a layer is in. Empty when it isn't in one. |
| `bool IsInTransition(int layerIndex)` | Whether a layer is changing from one state to another. |
| `bool HasState(int layerIndex, int stateID)` | Whether a layer has the state with this hash. |
| `Transform GetBoneTransform(HumanBodyBones humanBoneId)` | A humanoid bone's Transform, or null if it has none. |
| `void Play(string stateName, int layer = -1, float normalizedTime = -Infinity)`<br>`void Play(int stateNameHash, int layer = -1, float normalizedTime = -Infinity)` | Goes to a state right away. `normalizedTime` is where to start in it, from 0 to 1. Simulated code only. |
| `void PlayInFixedTime(string stateName, int layer = -1, float fixedTime = -Infinity)`<br>`void PlayInFixedTime(int stateNameHash, int layer = -1, float fixedTime = -Infinity)` | Goes to a state right away. `fixedTime` is where to start in it, in seconds. Simulated code only. |
| `void CrossFade(string stateName, float normalizedTransitionDuration, int layer = -1, float normalizedTimeOffset = -Infinity, float normalizedTransitionTime = 0)`<br>`void CrossFade(int stateHashName, float normalizedTransitionDuration, int layer = -1, float normalizedTimeOffset = 0, float normalizedTransitionTime = 0)` | Blends to a state. The time it takes is a part of the current state's length: 0.25 is a quarter of it. Simulated code only. |
| `void CrossFadeInFixedTime(string stateName, float fixedTransitionDuration, int layer = -1, float fixedTimeOffset = 0, float normalizedTransitionTime = 0)`<br>`void CrossFadeInFixedTime(int stateHashName, float fixedTransitionDuration, int layer = -1, float fixedTimeOffset = 0, float normalizedTransitionTime = 0)` | Blends to a state in this many seconds. Simulated code only. |
| `void Rebind()` | Puts the animator back to its first states and its parameters to their defaults. Simulated code only. |
| `void SetIKPosition(AvatarIKGoal goal, Vector3 goalPosition)`<br>`void SetIKPosition(string bonePath, Vector3 goalPosition)` | Puts a hand, foot or other bone at a place in the world. It needs a weight too. In simulated code it's the match's. In plain C# only this machine shows it, for this frame. A path to a bone is from this object, like `Root/Leg/Foot`. |
| `void SetIKPositionWeight(AvatarIKGoal goal, float value)`<br>`void SetIKPositionWeight(string bonePath, float value)` | How much a bone goes to its IK position. 0 is not at all, 1 is all the way. |
| `void SetIKRotation(AvatarIKGoal goal, Quaternion goalRotation)`<br>`void SetIKRotation(string bonePath, Quaternion goalRotation)` | Turns a hand, foot or other bone to a rotation in the world. It needs a weight too. In plain C# only this machine shows it, for this frame. |
| `void SetIKRotationWeight(AvatarIKGoal goal, float value)`<br>`void SetIKRotationWeight(string bonePath, float value)` | How much a bone turns to its IK rotation. 0 is not at all, 1 is all the way. |
| `void SetIKHintPosition(AvatarIKHint hint, Vector3 hintPosition)` | A place in the world that an elbow or knee bends toward. It needs a weight too. |
| `void SetIKHintPositionWeight(AvatarIKHint hint, float value)` | How much an elbow or knee bends toward its hint. 0 is not at all, 1 is all the way. |
| `void SetLookAtPosition(Vector3 lookAtPosition)` | A place in the world for the character to look at. It needs a weight too. |
| `void SetLookAtWeight(float weight)`<br>`void SetLookAtWeight(float weight, float bodyWeight)`<br>`void SetLookAtWeight(float weight, float bodyWeight, float headWeight)`<br>`void SetLookAtWeight(float weight, float bodyWeight, float headWeight, float eyesWeight)`<br>`void SetLookAtWeight(float weight, float bodyWeight, float headWeight, float eyesWeight, float clampWeight)` | How much the character looks at the place: all of it, then its body, head and eyes, each from 0 to 1. The clamp is how far it may turn: 0 is freely, and 1 is not at all. |

## Animation

`struct Animation`

An animation clip. Sampling it gives the same pose on every machine.

| Property | What it is |
|---|---|
| `string name` | Its source name. |
| `float duration` | The clip's length in seconds. |
| `Skeleton skeleton` | The skeleton the clip was made for. |

| Method | What it does |
|---|---|
| `Pose Sample(float seconds, Playback playback = Clamp)` | Creates a pose of the clip at `seconds`. With [`Playback.Loop`](#playback) the time wraps around. |

## AnimationCatalog

`struct AnimationCatalog`

Animation clips, found by name or index. For fixed names, use [`SkinnedMesh<V, T>`](#skinnedmesh).

| Property | What it is |
|---|---|
| `int count` | How many clips there are. |

| Method | What it does |
|---|---|
| `bool TryGetAt(int index, out Animation result)` | The clip at `index`. False if there is none. |
| `bool TryGetByName(string name, out Animation result)` | Finds a clip by its exact name. False if there is none or more than one. |

## BakedBone

`struct BakedBone`

The skinning matrix of one bone in a row: its top three rows. The fourth is 0, 0, 0, 1.

| Property | What it is |
|---|---|
| `float4 x` | The matrix's first row. |
| `float4 y` | The matrix's second row. |
| `float4 z` | The matrix's third row. |

| Method | What it does |
|---|---|
| `float4x4 Matrix()` | The whole matrix. |
| `BakedBone Times(float w)` | The matrix with each value multiplied by `w`. |
| `BakedBone Plus(BakedBone b)` | The sum of both matrices. |
| `float3 Point(float3 p)` | Transforms a point or a direction by this matrix |
| `float3 Direction(float3 d)` | Turns and scales a direction by this matrix, but doesn't move it. |
| `BakedBone Toward(BakedBone b, float t)` | Blends from this matrix to `b` by `t`. |
| `static BakedBone Of(float4x4 m)` | The top three rows of a matrix. |

## BakedClip

`struct BakedClip`

The rows of one clip: `count` rows starting at `first`, spread evenly over `duration`.

| Property | What it is |
|---|---|
| `int first` | Its first row. |
| `int count` | How many rows it has. |
| `float duration` | Its length in seconds. |
| `bool loops` | Whether it starts over at its end. |

| Method | What it does |
|---|---|
| `BakedFrame At(float seconds)` | The frame at `seconds`. Past the end it starts over if the clip loops, and otherwise stays on the last row. |

## BakedFader

`struct BakedFader`

Fades an instance from one clip to another over `fadeSeconds`. Keep it in a local field of its entity.

| Property | What it is |
|---|---|
| `float fadeSeconds` | How long a fade takes. Default: `0.2`. |
| `BakedFrame shown` | The last frame, without its fade |
| `BakedFrame from` | The frame it fades from |
| `int motion` | What it shows: a clip's first row, or your own number |
| `bool showing` | Whether it has shown anything |
| `float faded` | How far the fade is, from 0 to 1. Default: `1`. |

| Method | What it does |
|---|---|
| `BakedFrame Play(BakedClip clip, float seconds, float dt)` | Shows `clip` at `seconds`. `dt` is the time since the last frame. |
| `BakedFrame Show(BakedFrame frame, int kind, float dt)` | Shows `frame`. Fades when `kind`, a number you choose for what it shows, changes. `dt` is the time since the last frame. |
| `void Cut()` | Shows the next frame without a fade. Use it when the instance wasn't visible. |

## BakedFrame

`struct BakedFrame`

What one instance shows of a BakedPoses: its current rows, and the rows it fades from.

| Property | What it is |
|---|---|
| `int4 rows` | x: the current row, y: the next row; z and w: the same for the rows it fades from |
| `float4 blend` | x: blend from x to y; y: blend from z to w; z: how much of x and y shows over z and w; w: 1 if each vertex follows only its heaviest bone |

| Method | What it does |
|---|---|
| `BakedFrame FadedFrom(BakedFrame from, float shown)` | This frame blended over `from`, where `shown` goes from 0 to 1. |
| `BakedFrame HeaviestBone(bool alone)` | Whether each vertex follows only its heaviest bone. Use it for distant instances: it is cheaper and looks the same. |
| `static BakedFrame Row(int row)` | A frame that shows one row. |
| `static BakedFrame Between(int row, int next, float t)` | A frame between two rows, where `t` goes from 0 to 1. |

## BakedInstance

`struct BakedInstance`

One instance to draw: its transform, its frame and a tint.

| Property | What it is |
|---|---|
| `float4x4 transform` | Where it is, its rotation and its size. Default: `float4x4.identity`. |
| `BakedFrame frame` | The pose it shows. |
| `Color tint` | The color it is multiplied by. Default: `Color.white`. |

## BakedPoses

`struct BakedPoses`

The baked poses of a model. Create it with `BakedPoses.Of(model.defaultPose)`, then add clips with `AddClip` or poses with `Add`.

| Property | What it is |
|---|---|
| `int bones` | Bones in each row |
| `int rows` | How many rows there are |
| `List<BakedBone> skins` | The bones of every row, row by row |
| `List<BakedSocket> sockets` | The points added with `AddSocket`. |
| `List<float4x4> unbind` | Each bone's inverse rest matrix |
| `List<float4x4> restAt` | Each bone's rest matrix |
| `Pose rest` | The model's rest pose. |

| Method | What it does |
|---|---|
| `int Add(Pose pose)` | Adds a pose and returns its row. Returns -1 if it is for another skeleton, or if there is no room: the limit is 699,050 bones in all rows. |
| `BakedClip AddClip(Animation clip, float rate, Playback playback)` | Adds a clip, sampled about `rate` times per second. A clip from another file is matched by bone names. Stops at the limit of `Add`. |
| `BakedClip AddClip(Animation clip, float rate)` | Adds a clip that holds its last pose, sampled about `rate` times per second. |
| `int AddSocket(Bone bone, float4x4 offset)` | Adds a point at `offset` from a bone, like a prop in a hand. Returns its number for `Socket`, or -1 if the bone isn't in the skeleton. |
| `int AddSocket(Bone bone)` | Adds a point at a bone. Returns its number for `Socket`, or -1 if the bone isn't in the skeleton. |
| `BakedBone BoneRows(BakedFrame frame, int bone)` | The skinning matrix of a bone in `frame`. Identity if the skeleton doesn't have the bone. |
| `float4x4 BoneSkin(BakedFrame frame, int bone)` | The skinning matrix of a bone in `frame`: its model matrix times its inverse rest matrix. |
| `BakedBone Weighed(int from, int to, float t, int4 joints, float4 weights)` | Four bones blended between two rows by `t` and summed by weight. `from` and `to` are the first bones of the rows. |
| `BakedBone SkinRows(BakedFrame frame, int4 joints, float4 weights)` | The skinning of a vertex in `frame`, from its bones and their weights, which must sum to 1. |
| `float4x4 Skin(BakedFrame frame, int4 joints, float4 weights)` | The skinning of a vertex in `frame`, as a matrix. |
| `float4x4 Socket(BakedFrame frame, int socket)` | The matrix of a socket in `frame`, in model space. Identity if there is no such socket. |
| `static BakedPoses Of(Pose rest)` | Creates baked poses for a model. Pass `model.defaultPose`. |

## BakedSocket

`struct BakedSocket`

A point attached to a bone. Made by BakedPoses.AddSocket.

| Property | What it is |
|---|---|
| `int bone` | The bone's index. |
| `BakedBone at` | Where it is in the rest pose |

## BakedVertex

`struct BakedVertex`

A vertex of a mesh with bones, for an `asset Mesh<BakedVertex>` of a skinned model's file.

| Property | What it is |
|---|---|
| `float3 position` | Where it is. |
| `float3 normal` | The way it faces. |
| `float2 uv` | Its place in the texture. |
| `int4 joints` | The four bones that move it, by index. |
| `float4 weights` | How much each of those bones moves it. They add up to 1. |

## BlendShape

`struct BlendShape`

One of a model's blend shapes.

| Property | What it is |
|---|---|
| `string name` | Its source name. |
| `float weight` | The default weight in the file. The model's vertices already include it. |

## BlendShapes

`struct BlendShapes`

A model's blend shapes, found by name or index.

| Property | What it is |
|---|---|
| `int count` | How many shapes the model has. |

| Method | What it does |
|---|---|
| `bool TryGetAt(int index, out BlendShape result)` | The shape at `index`. False if there is none. |
| `bool TryGetByName(string name, out BlendShape result)` | Finds a shape by its exact name. False if there is none or more than one. |

## Bone

`struct Bone`

A bone of a skeleton: `pose[head]`.

| Property | What it is |
|---|---|
| `int index` | The bone's index in its skeleton: `pose.Models()[bone.index]`. |

## Bones

`struct Bones`

A skeleton's bones, found by name or index. For fixed names, use [`SkinnedMesh<V, T>`](#skinnedmesh).

| Property | What it is |
|---|---|
| `int count` | How many bones the skeleton has. |

| Method | What it does |
|---|---|
| `bool TryGetAt(int index, out Bone result)` | The bone at `index`. False if there is none. |
| `bool TryGetByName(string name, out Bone result)` | Finds a bone by its exact name. False if there is none or more than one. |
| `string NameOf(Bone bone)` | The bone's name, or empty if it isn't from this skeleton. |

## BoneTransform

`struct BoneTransform`

A bone's transform relative to its parent.

| Property | What it is |
|---|---|
| `float3 position` | Where it is, relative to its parent. |
| `quaternion rotation` | Its rotation, relative to its parent. Default: `quaternion.identity`. |
| `float3 scale` | Its size, relative to its parent. Default: `float3(1)`. |

## HumanoidBone

`enum HumanoidBone`

A human bone, with the names and order of Unity's HumanBodyBones.

`Hips`, `LeftUpperLeg`, `RightUpperLeg`, `LeftLowerLeg`, `RightLowerLeg`, `LeftFoot`, `RightFoot`, `Spine`, `Chest`, `Neck`, `Head`, `LeftShoulder`, `RightShoulder`, `LeftUpperArm`, `RightUpperArm`, `LeftLowerArm`, `RightLowerArm`, `LeftHand`, `RightHand`, `LeftToes`, `RightToes`, `LeftEye`, `RightEye`, `Jaw`, `LeftThumbProximal`, `LeftThumbIntermediate`, `LeftThumbDistal`, `LeftIndexProximal`, `LeftIndexIntermediate`, `LeftIndexDistal`, `LeftMiddleProximal`, `LeftMiddleIntermediate`, `LeftMiddleDistal`, `LeftRingProximal`, `LeftRingIntermediate`, `LeftRingDistal`, `LeftLittleProximal`, `LeftLittleIntermediate`, `LeftLittleDistal`, `RightThumbProximal`, `RightThumbIntermediate`, `RightThumbDistal`, `RightIndexProximal`, `RightIndexIntermediate`, `RightIndexDistal`, `RightMiddleProximal`, `RightMiddleIntermediate`, `RightMiddleDistal`, `RightRingProximal`, `RightRingIntermediate`, `RightRingDistal`, `RightLittleProximal`, `RightLittleIntermediate`, `RightLittleDistal`, `UpperChest`

## HumanoidBoneStatus

`enum HumanoidBoneStatus`

How a human bone was assigned.

| Value | What it means |
|---|---|
| `Missing` | The rig has no bone for it. |
| `Automatic` | [`HumanoidRig.Auto`](#humanoidrig) found it. |
| `Uncertain` | [`HumanoidRig.Auto`](#humanoidrig) couldn't tell which bone it is. Set it yourself. |
| `Manual` | Your code set it. |

## HumanoidRig

`struct HumanoidRig`

A reference pose, and which of its bones is each human bone.

| Property | What it is |
|---|---|
| `Pose referencePose` | The pose the bones are matched in. A neutral one, like a T-pose, works best. |
| `Bone this[HumanoidBone bone]` | The bone for this human bone. Setting one marks it `Manual`; `default` clears it. |

| Method | What it does |
|---|---|
| `static HumanoidRig Auto(Pose referencePose)` | Creates a rig by detecting bones in a reference pose. Check the result with `GetStatus`. |
| `HumanoidBoneStatus GetStatus(HumanoidBone bone)` | How this human bone was assigned. |

## Playback

`enum Playback`

What happens past a clip's end: hold the last pose ([`Clamp`](attributes.md#clamp), the default) or start over (`Loop`).

| Value | What it means |
|---|---|
| `Clamp` | Holds the last pose. |
| `Loop` | Starts over. |

## RetargetError

`enum RetargetError`

Why a RetargetMap couldn't be made.

| Value | What it means |
|---|---|
| `InvalidRig` | A rig has no bones, or one that is wrong. |
| `MissingBone` | A rig lacks a bone that is needed. Set it. |
| `AmbiguousBone` | A bone that is needed is `Uncertain`. Set it. |
| `InvalidReferencePose` | A rig's reference pose can't be used. |
| `IncompatibleSkeleton` | The skeletons can't be matched. |
| `UnsupportedScale` | A skeleton has a scale that can't be copied, like one that differs by axis. |

## RetargetMap

`struct RetargetMap`

Copies poses from one humanoid skeleton to another.

| Property | What it is |
|---|---|
| `float rootScale` | How far the target moves for the source's movement. 0 keeps it in place. Default: `1`. |
| `float3 rootOffset` | Moves the result, in the target model's space. |
| `float headingDegrees` | Turns the result around the target's up axis, in degrees. |
| `float spineDistribution` | How much of the turn is spread over extra spine and neck bones, from 0 to 1. Default: `1`. |
| `float twistDistribution` | How much of a limb's twist its helper bones take, from 0 to 1. Default: `1`. |

| Method | What it does |
|---|---|
| `static Result<RetargetMap, RetargetError> Create(Skeleton source, HumanoidRig sourceRig, HumanoidRig targetRig)` | Creates a map from the skeleton of `sourceRig` to the one of `targetRig`. |
| `Result<Animation, IOError> Bake(Animation source, Skeleton target, float sampleRate = 60)` | Converts a clip to the target skeleton, at `sampleRate` samples per second. Fails with [`IOError.InvalidData`](data.md#ioerror). |
| `Result<AnimationCatalog, IOError> Bake(AnimationCatalog source, Skeleton target, float sampleRate = 60)` | Converts every clip to the target skeleton. |

## Skeleton

`struct Skeleton`

A model's bones, with lookup by name.

| Property | What it is |
|---|---|
| `Bones bones` | The skeleton's bones: `TryGetByName`, `TryGetAt`, `count`. |

| Method | What it does |
|---|---|
| `string NameOf(Bone bone)` | The bone's name, or empty if it isn't from this skeleton. |
| `bool TryGetByName(string name, out Bone result)` | Finds a bone by its exact name. False if there is none or more than one. |
| `Pose RestPose()` | Creates a pose with the skeleton's rest transforms. |

`struct Skeleton<T>`

A skeleton with a struct that names its bones: `skeleton.bones.head`.

| Property | What it is |
|---|---|
| `T bones` | The bones named by `T`'s [`Bone`](#bone) fields: `hero.skeleton.bones.head`. |

| Method | What it does |
|---|---|
| `string NameOf(Bone bone)` | The bone's name, or empty if it isn't from this skeleton. |
| `bool TryGetByName(string name, out Bone result)` | Finds a bone by its exact name. False if there is none or more than one. |
| `Pose RestPose()` | Creates a pose with the skeleton's rest transforms. |

## SkinnedMesh

`struct SkinnedMesh<V>`

An animated mesh with a skeleton.

| Property | What it is |
|---|---|
| `List<V> vertices` | The model's corners, read-only. |
| `List<int> indices` | The model's triangles, as three vertices each. Read-only. |
| `AnimationCatalog animations` | The model's clips: `TryGetByName`, `TryGetAt` and `count`. |
| `Skeleton skeleton` | The model's bones. |
| `Pose defaultPose` | Creates a pose with the model's rest transforms. |
| `BlendShapes blendShapes` | The model's blend shapes, in order. |

| Method | What it does |
|---|---|
| `SkinnedMesh<V> Shaped(List<float> weights)` | Creates a copy of the model with shape `i` at `weights[i]`. Missing weights use the file's default. |
| `static Result<SkinnedMesh<V>, IOError> Decode(List<byte> bytes)` | Reads a model from the bytes of a GLB file. Fails with [`IOError.InvalidData`](data.md#ioerror). |

`struct SkinnedMesh<V, T>`

An animated mesh with a struct that names its animations and bones.

| Property | What it is |
|---|---|
| `List<V> vertices` | The model's corners, read-only. |
| `List<int> indices` | The model's triangles, as three vertices each. Read-only. |
| `T animations` | The clips named by `T`'s [`Animation`](#animation) fields: `hero.animations.idle`. |
| `Skeleton<T> skeleton` | The model's bones. `skeleton.bones` has those named by `T`'s [`Bone`](#bone) fields. |
| `Pose defaultPose` | Creates a pose with the model's rest transforms. |
| `BlendShapes blendShapes` | The model's blend shapes, in order. |

| Method | What it does |
|---|---|
| `SkinnedMesh<V, T> Shaped(List<float> weights)` | Creates a copy of the model with these shape weights. |
| `static Result<SkinnedMesh<V, T>, IOError> Decode(List<byte> bytes)` | Reads a model from the bytes of a GLB file and checks it has what `T` names. Fails with [`IOError.InvalidData`](data.md#ioerror). |
