---
description: Read the player's keys, axes and Enhanced Input actions in Unreal simulated code, and send input of your own with Session::SetInput.
---

# Input

Simulated code reads the input of the player who owns the Actor, the same on every machine. Each player's machine samples its keys, mouse, gamepad and Enhanced Input actions once a tick and sends them to the match, so a `SIMULATE(WithOwner)` method sees that player's input wherever it runs. You never send a key press yourself.

There are three ways to read input, and you can mix them:

* **A device's keys and axes**, by Unreal's `EKeys` names: `Input::IsKeyDown(EKeys::W)`.
* **Enhanced Input actions**, by the `UInputAction` asset, with the player's own mappings, modifiers and triggers: `Input::Axis2D(MoveAction)`.
* **Input of your own**: a struct this machine's code fills (the way the camera looks, a smoothed stick) and sets with `Session::SetInput`.

[Input](../world/input/README.md) explains input for every engine. This page is what's specific to Unreal.

## Keys and axes

The `Input::` functions read the devices of the player whose Actor this is. This is the Arena's hero:

{% code title="Hero.cpp" %}
```cpp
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
```
{% endcode %}

`Step` is declared `SIMULATE(WithOwner) void Step();`, so it runs each tick for heroes a player owns, with that player's keys.

| Function | What it gives |
|---|---|
| `Input::IsKeyDown(Key)` | Whether the key or button is held this tick |
| `Input::WasKeyJustPressed(Key)` | Whether it went down this tick |
| `Input::WasKeyJustReleased(Key)` | Whether it went up this tick |
| `Input::Axis(Key)` | An axis: `EKeys::Gamepad_LeftX`, `EKeys::MouseX` and the rest |
| `Input::Axis2D(Key)` | A 2D axis: `EKeys::Gamepad_Left2D`, `EKeys::Gamepad_Right2D`, `EKeys::Mouse2D` |

For the mouse's movement, read `Input::Axis2D(EKeys::Mouse2D)`, which adds up the movement of all the frames in a tick.

## Enhanced Input actions

Read an action through a `UPROPERTY` of the Actor that holds its asset, chosen in the Details panel as for any Unreal character:

{% code title="Pilot.h" %}
```cpp
UCLASS()
class APilot : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere, Category = "Input") TObjectPtr<UInputAction> MoveAction;
	UPROPERTY(EditAnywhere, Category = "Input") UInputAction* JumpAction;
	UPROPERTY() FVector Went;
	UPROPERTY() int32 Jumps = 0;
	UPROPERTY() int32 Held = 0;
	SIMULATE(WithOwner) void Fly();
};
```
{% endcode %}

{% code title="Pilot.cpp" %}
```cpp
void APilot::Fly()
{
	const FVector2D Move = Input::Axis2D(MoveAction);
	Went += FVector(Move.X, Move.Y, 0) * Match::DeltaTime();
	if (Input::Started(JumpAction)) Jumps++;
	if (Input::Triggered(JumpAction) && !Input::IsKeyDown(EKeys::LeftShift)) Held++;
}
```
{% endcode %}

| Function | What it gives |
|---|---|
| `Input::Triggered(Action)` | Whether the action is triggered this tick |
| `Input::Started(Action)` | The first tick it is triggered |
| `Input::Completed(Action)` | The tick after the last one it was triggered |
| `Input::Axis(Action)`, `Input::Axis2D(Action)`, `Input::Axis3D(Action)` | The value of an Axis1D, Axis2D or Axis3D action |

The player's machine works the actions out with Enhanced Input, so mappings, modifiers, triggers and rebinding are Unreal's own. Add your Input Mapping Context as always, with `AddMappingContext` in your Player Controller.

* An action triggered for less than a tick still counts for one tick.
* A property's asset is the one on the player's own Actor, so two Blueprints of one class can each have their own. If a player owns several Actors of one class with different assets, the first one's counts.
* A property left empty is a warning in the Output Log, and reads as never pressed.
* An action's value is the one of the frame it was sampled in. For the mouse's movement, read `EKeys::Mouse2D` instead of an action mapped to the mouse, which would lose the movement of some frames.
* Input actions need **Project Settings > Engine > Input > Default Player Input Class** set to **EnhancedPlayerInput**. If it isn't, the Output Log says so.
* An action must be a property of this Actor. Another Actor's, or one held in a local variable, is an error at its line.

In a Blueprint, the nodes are **Match Action Started**, **Match Action Triggered**, **Match Action Completed**, **Match Action Axis**, **Match Action Axis 2D** and **Match Action Axis 3D**, under **Cheetah > Input**. Choose the asset on the node, or wire it from a variable. The keys have **Match Is Key Down**, **Match Was Key Just Pressed**, **Match Was Key Just Released**, **Match Input Axis** and **Match Input Axis 2D**.

## Input of your own

Some input isn't a key: the way the camera looks, a stick you smooth, a target the player picked on screen. This machine's code works it out, and sets it as its player's input with `Session::SetInput`. Simulated code then takes it as a parameter.

Your input is a `USTRUCT` that derives from `FMatchInput`. A game has one.

{% code title="Aimer.h" %}
```cpp
class AAimer;
class UInputAction;

UENUM() enum class EAimStance : uint8 { Stand, Crouch };

USTRUCT() struct FAimLean { GENERATED_BODY()  UPROPERTY() float Left = 0;  UPROPERTY() float Right = 0; };

// The player's input, which plain code sets with Session::SetInput
USTRUCT(BlueprintType)
struct FAimInput : public FMatchInput
{
	GENERATED_BODY()
	UPROPERTY(BlueprintReadWrite, Category = "Aim") float Yaw = 0;
	UPROPERTY() FVector2D Move = FVector2D::ZeroVector;
	UPROPERTY() FRotator View;
	UPROPERTY(BlueprintReadWrite, Category = "Aim", meta = (DontExtrapolate)) bool bFire = false;   // Let go at once in a guess
	UPROPERTY() EAimStance Stance = EAimStance::Stand;
	UPROPERTY() FAimLean Lean;
	UPROPERTY(meta = (Absolute)) TObjectPtr<AAimer> Target;    // Kept while a guess goes on
	float Smoothed = 0;                          // This machine's: no UPROPERTY
};

UCLASS()
class AAimer : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TObjectPtr<UInputAction> JumpAction;
	UPROPERTY() FAimInput Aim;                        // Plain code fills it, so it's this machine's
	UPROPERTY() float Facing = 0;
	UPROPERTY() int32 Shots = 0;

	virtual void Tick(float DeltaSeconds) override;

	SIMULATE(WithOwner) void Walk(const FAimInput& In);
};
```
{% endcode %}

{% code title="Aimer.cpp" %}
```cpp
void AAimer::Tick(float DeltaSeconds)
{
	Super::Tick(DeltaSeconds);
	if (!IsOwner()) return;
	Aim.Yaw += GetWorld()->GetFirstPlayerController()->GetInputAxisValue(TEXT("Turn"));
	Aim.bFire = true;
	Session::SetInput(Aim);
}

void AAimer::Walk(const FAimInput& In)
{
	AddActorWorldOffset(FVector(In.Move.X, In.Move.Y, 0) * Match::DeltaTime());
	if (In.bFire && Input::Started(JumpAction)) Shots++;
}
```
{% endcode %}

* **`Session::SetInput`** sets this machine's player's input from now until the next call. Call it in `Tick`, or wherever the value is known: a component's tick, a Player Controller, a widget. Every tick sends the last one set, and one set before the match starts is its first tick's. A `bool` set to `true` is seen by a tick even if it's `false` again before one runs.
* **A simulated method takes it** as a parameter, `const FAimInput&` or by value: `SIMULATE` methods and the Actor's own `ON` methods.
* **Each `UPROPERTY` of the struct is sent** each tick: numbers, `bool`, enums, vectors, rotators, players, pointers to simulated Actors, and structs of those. A member without one stays on this machine.
* **A field of the struct's type in an Actor**, such as `Aim` above, is this machine's: plain code fills it.
* **While another player's input is late, it is guessed.** A field keeps its last value for a short while. One marked `meta = (Absolute)` keeps it for as long as the guess goes on, and one marked `meta = (DontExtrapolate)` goes back to its default at once, for a trigger you don't want fired twice.

`Session::SetInput` returns `false`, and the Output Log says why, where the struct can't be the match's input: it isn't the one the match takes, it points at an Actor the match doesn't have, or the build is older than the struct.

In a Blueprint, wire your struct into **Set Input** (**Cheetah > Input**) in Event Tick. The simulated graph reads it from **Simulated Tick (Aim)**, listed with your struct's name, which has it on its **Input** pin. The struct is a C++ one, so it's marked the same way.

### What's refused

These are errors at their line, each with what to write instead:

* text or an array in the input struct, or a second input struct,
* input kept, made or changed by simulated code,
* input taken by a `COMMAND` (send the field instead), by a method that waits, or by a handler of an event for the whole match,
* `FAimInput&` without `const`,
* `Session::SetInput` in simulated code,
* reading a member of the struct that has no `UPROPERTY`,
* `Absolute` or `DontExtrapolate` on a field of anything but the input, or both on one field.

In a Blueprint, **Set Input** in a simulated graph is refused, and so is reading Input after a Delay: set a variable to the part you need before the Delay.

## Good to know

* Only what your code reads is sent, so an action you never read costs nothing.
* A function key you bind in the [console](console.md) is the console's from then on, and the match no longer sees it.

{% hint style="info" %}
Not available in Unreal yet: an action's elapsed time, and the actions of a second local player.
{% endhint %}

## Next

* [Physics](physics.md): a character that walks and jumps with the player's input.
* [Commands and ownership](../simulated-code/commands.md): a button that changes the match.
