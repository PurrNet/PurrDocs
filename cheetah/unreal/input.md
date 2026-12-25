---
description: Read the player's keys, axes and Enhanced Input actions in Unreal simulated code, and send input of your own.
---

# Input in Unreal

Simulated code can read the keys, axes and actions of the player who owns an Actor. Cheetah sends them to the match for you.

This is the Arena sample's hero. It moves with WASD and shoots with Space:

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

`Step` is declared `SIMULATE(WithOwner) void Step();`. It runs once every *tick*, a fixed step of the match's time, for each hero a player owns. The *owner* is the player whose input moves the Actor. `Input::` reads that player's keys, on every machine.

There are three kinds of input, and you can mix them:

| You want | Use |
|---|---|
| A device's keys and axes | `Input::IsKeyDown(EKeys::W)` |
| Enhanced Input actions, with the player's own mappings, modifiers and triggers | `Input::Axis2D(MoveAction)` |
| Something your own code works out, such as the way the camera looks | A struct you set with `Session::SetInput` |

## Read keys and axes

| Function | What it gives |
|---|---|
| `Input::IsKeyDown(Key)` | Whether the key or button is held this tick |
| `Input::WasKeyJustPressed(Key)` | Whether it went down this tick |
| `Input::WasKeyJustReleased(Key)` | Whether it went up this tick |
| `Input::Axis(Key)` | An axis: `EKeys::Gamepad_LeftX`, `EKeys::MouseX` and the rest |
| `Input::Axis2D(Key)` | A 2D axis: `EKeys::Gamepad_Left2D`, `EKeys::Gamepad_Right2D`, `EKeys::Mouse2D` |

For the mouse's movement, read `Input::Axis2D(EKeys::Mouse2D)`. It adds up the movement of all the frames in a tick.

In a Blueprint, the nodes are under **Cheetah > Input**: **Match Is Key Down**, **Match Was Key Just Pressed**, **Match Was Key Just Released**, **Match Input Axis** and **Match Input Axis 2D**.

## Read Enhanced Input actions

1. Check that **Project Settings > Engine > Input > Default Player Input Class** is **EnhancedPlayerInput**. If it isn't, the Output Log says so.
2. Add your Input Mapping Context as always, with `AddMappingContext` in your Player Controller.
3. Give the Actor a `UPROPERTY` for each action, and choose the assets in the Details panel.
4. Read the actions in a `SIMULATE(WithOwner)` method.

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

Enhanced Input runs on the player's machine, so mappings, modifiers, triggers and rebinding work as they do in Unreal.

For the mouse's movement, read `EKeys::Mouse2D`, not an action. An action has the value of one frame, so it would lose the movement of the others.

In a Blueprint, the nodes are **Match Action Started**, **Match Action Triggered**, **Match Action Completed**, **Match Action Axis**, **Match Action Axis 2D** and **Match Action Axis 3D**, under **Cheetah > Input**. Choose the asset on the node, or wire it from a variable.

## Send input of your own

Some input isn't a key: the way the camera looks, a stick you smooth, a target the player picked on screen. Your local code (code that runs only on this machine) works it out, then sends it with `Session::SetInput`.

1. Make a `USTRUCT` that derives from `FMatchInput`. A game has one.
2. Fill it in `Tick` and pass it to `Session::SetInput`.
3. Take it as a parameter in a simulated method.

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

In a Blueprint, wire your struct into **Set Input** (**Cheetah > Input**) in Event Tick. The simulated graph reads it from **Simulated Tick (Aim)**, listed with your struct's name, on its **Input** pin. The struct itself is a C++ one.

### Set it

* You can call `Session::SetInput` wherever the value is known: an Actor's or component's tick, a Player Controller, a widget.
* It sets the input from now until the next call. Every tick sends the last one set.
* Input set before the match starts is used for its first tick.
* If a `bool` was `true` and is `false` again before a tick runs, that tick still sees it as `true`.

### Read it

A simulated method takes it as `const FAimInput&` or by value. `SIMULATE` methods and the Actor's own `ON` methods can.

### Choose what is sent

* Each `UPROPERTY` of the struct is sent every tick. It can be a number, `bool`, enum, vector, rotator, player, pointer to a simulated Actor, or a struct of those.
* A member without `UPROPERTY` stays on this machine.
* A field of the struct's type in an Actor, such as `Aim` above, is local too. Local code fills it.

### When another player's input is late

Cheetah guesses it. By default, a field keeps its last value for a short while. You can change that per field:

* `meta = (Absolute)` keeps the value for as long as the guess goes on.
* `meta = (DontExtrapolate)` goes back to the default at once. Use it for a trigger you don't want fired twice.

## Details

* Only what your code reads is sent, so an action you never read costs nothing.
* An action triggered for less than a tick still counts for one tick.
* An action's asset comes from the player's own Actor, so two Blueprints of one class can each have their own. If a player owns several Actors of one class with different assets, the first one's counts.
* A function key you bind in the [console](console.md) belongs to the console from then on. The match no longer sees it.

{% hint style="info" %}
Not available in Unreal yet: an action's elapsed time, and the actions of a second local player.
{% endhint %}

## If something goes wrong

**An action never fires.** A property with no asset reads as never pressed. The Output Log has a warning.

**`Session::SetInput` returns `false`.** The struct can't be the match's input, and the Output Log says why. It isn't the one the match takes, it points at an Actor the match doesn't have, or the build is older than the struct.

These are errors at their line, each with what to write instead:

* an action that isn't a property of this Actor: another Actor's, or one held in a local variable,
* text or an array in the input struct, or a second input struct,
* input kept, made or changed by simulated code,
* input taken by a `COMMAND` (send the field instead), by a method that waits, or by a handler of an event for the whole match,
* `FAimInput&` without `const`,
* `Session::SetInput` in simulated code,
* reading a member of the struct that has no `UPROPERTY`,
* `Absolute` or `DontExtrapolate` on a field of anything but the input, or both on one field.

In a Blueprint, these give an error too:

* **Set Input** in a simulated graph.
* Reading Input after a Delay. Set a variable to the part you need before the Delay.

## Next

* [Physics in Unreal](physics.md): a character that walks and jumps with the player's input.
* [Commands: changing the match from UI](../simulated-code/commands.md): a button that changes the match.
* [Player input](../world/input/README.md): input explained for every engine.
