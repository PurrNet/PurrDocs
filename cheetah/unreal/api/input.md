---
description: "API reference of Cheetah for Unreal. A player's keys, buttons, pointer and camera, as the match has them."
---

# Input and camera

To learn how to use this, read [Player input](../../world/input/README.md).

## FMatchInput

`struct FMatchInput`

What the game's own input derives from: what its player does, as this machine's code says it, where devices alone don't, such as the way the camera looks. A game has one.

```cpp
USTRUCT() struct FAim : public FMatchInput { GENERATED_BODY()  UPROPERTY() float Yaw = 0; };
Session::SetInput(Aim);                          // In Tick, or wherever it's known
SIMULATE(WithOwner) void Move(const FAim& In);   // In the match, on every machine
```

Each UPROPERTY is sent each tick: numbers, bool, enums, vectors, rotators, players, pointers to simulated Actors and structs of those. A member without one stays on this machine.

What happened since the last frame, such as how far the mouse moved or a tap, is a UPROPERTY(meta = (Accumulate)): each Session::SetInput adds to it, the next tick takes the sum, and the tick after that has zero. So give only this frame's.

## Input

`namespace Input`

The devices, camera and screen of the player whose Actor this is, for simulated code.

| Method | What it does |
|---|---|
| `float Axis(const FKey& Key)` | EKeys::Gamepad_LeftX, EKeys::MouseX and the rest. |
| `FVector2D Axis2D(const FKey& Key)` | EKeys::Gamepad_Left2D, EKeys::Gamepad_Right2D, EKeys::Mouse2D. |
| `bool DeprojectMousePositionToWorld(FVector& WorldLocation, FVector& WorldDirection)` | Where the pointer is in the world: a place at the camera, and the way from there. |
| `bool GetHitResultUnderCursor(ECollisionChannel Channel, bool bTraceComplex, FHitResult& Hit)` | The first of the match's collision under the pointer that blocks Channel. The match has one collision for each Actor, so bTraceComplex is false. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `void GetInputTouchState(ETouchIndex::Type FingerIndex, float& LocationX, float& LocationY, bool& bIsCurrentlyPressed)` | Where a finger is on the screen, or last was, and whether it's down. Pressed and let go are the keys EKeys::TouchKeys\[ETouchIndex::Touch1\]. |
| `bool GetHitResultUnderFinger(ETouchIndex::Type FingerIndex, ECollisionChannel Channel, bool bTraceComplex, FHitResult& Hit)` | The first of the match's collision under a finger that's down. |
{% endversion %}

| Method | What it does |
|---|---|
| `void GetPlayerViewPoint(FVector& Location, FRotator& Rotation)` | Where the camera is, and the way it looks. |
| `FRotator GetControlRotation()` | The Player Controller's: the way the player aims, whatever the camera does. |

## FPlayerCamera

`struct FPlayerCamera`

What a player sees, as their machine said with its input: FPlayerCamera::Of(Player), in simulated code. An Actor keeps what it needs of one (its Location, a way to look), not the whole.

| Property | What it is |
|---|---|
| `FVector Location` | Where it is in the world. |
| `FRotator Rotation` | The way it looks. |
| `float FOV` | Across, in degrees. |
| `float AspectRatio` | Its width over its height. |
| `float NearClipPlane` | How far ahead of it what it sees begins. |
| `float FarClipPlane` | Of one with perspective, which has none in Unreal, as far as can be said: 2000 km. |
| `bool bOrthographic` | Whether it has no perspective. |
| `float OrthoWidth` | What one with no perspective sees across. |
