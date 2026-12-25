---
description: Read the match's 3D bodies from a HUD, a camera or a view, and use your engine's own physics beside the match.
---

# Physics outside simulated code

Show a ball's speed on a HUD, follow a crate with a camera, or drop debris that only this machine sees. This code isn't part of the match: it is ordinary code that runs only on this machine. This page calls it *plain code*.

**Plain code can read the match's bodies, but it can't change them.** A change would happen on one machine only, and the match must be the same on all of them. Change bodies in simulated code, from an input or a command.

{% tabs %}
{% tab title="Unity" %}
## Read a body from a plain script

Read the `PurrRigidbody`'s members as usual. This HUD shows the ball's speed:

```csharp
public class Speedometer : MonoBehaviour
{
    public PurrRigidbody body;   // set in the Inspector
    public UnityEngine.UI.Text speed;

    void Update() => speed.text = body.linearVelocity.magnitude.ToString("0.0");
}
```

You get the match's values as the frame shows them, between two ticks, the same as the object's Transform. A *tick* is a fixed step of the match's time. This works in any script that isn't simulated, and in a `[View]` method.

These members show the match's values:

* **Speed and place:** `linearVelocity` (and `velocity`), `angularVelocity`, `position`, `rotation`
* **Mass:** `mass`, `automaticCenterOfMass`, `centerOfMass`
* **Settings:** `isKinematic`, `useGravity`, `linearDamping` (`drag`), `angularDamping` (`angularDrag`)
* **Sleep:** `IsSleeping()`

With no game running, each reads what the Inspector has. The members the match has nothing for (`interpolation`, the inertia, the speed limits) read Unity's default.

## Find a simulated body with a mouse ray

A plain `Physics.Raycast` asks Unity's own physics. By default, that finds the level but not the bodies the match moves. To find those too, set **Physics Mirror** on the `PurrRunner` to **When Asked**.

| Physics Mirror | What Unity's own physics sees | Use it for |
|---|---|---|
| **Off** (the default) | Only scenery: colliders with no body. The colliders of what the match moves are turned off, and cost nothing | Most games |
| **When Asked** | Every collider. Unity is told where the moved ones are when a plain query or Unity's own step asks. A frame that asks nothing pays nothing | A cursor's ray onto a unit, a hover outline |
| **Every Frame** | Every collider, updated in each frame that moved one. Each such frame has a cost | The Physics Debugger |

You can also set it from code:

```csharp
runner.physicsMirror = PhysicsMirror.Off;        // the default
runner.physicsMirror = PhysicsMirror.WhenAsked;  // a plain Physics.Raycast finds the match's bodies where they are
runner.physicsMirror = PhysicsMirror.EveryFrame; // ...and the Physics Debugger, in every frame
```

Simulated code doesn't need this. Its queries ask the match's own physics.

## Unity's own physics

Cheetah does nothing to Unity's own physics. It steps as your project has it, and a Unity `Rigidbody` falls, bounces and sends its messages as in any Unity project.

Use it for things only this machine shows, such as debris, a ragdoll or an effect. Give them a Unity `Rigidbody`. They land on the level with nothing to set up. With the mirror off, they pass through what the match moves.

A simulated object has no Unity `Rigidbody`, so Unity's physics never moves it.

## Read a joint from a plain script

* On a 3D `PurrJoint`, `currentForce` and `currentTorque` read the match's live values, as the frame shows them.
* On a `PurrHingeJoint`, so do `angle` and `velocity`.
* Settings your code changed during the match, such as `motor`, still read what the Inspector has.

## Details

### Physics Mirror

* **Off is for a whole game.** It is read when each object first shows. A change while the game runs only reaches objects shown after it, and colliders it turned off stay off when the game ends.
* **What Off turns off:** the colliders of an object with a `PurrRigidbody` or a `CharacterController`, on it or above it.
* **Under Off, a simulated body's Unity colliders tell plain code nothing.** `collider.bounds` is empty, and `body.ClosestPointOnBounds(p)` gives back `p`. In simulated code they work as usual.
* **Scenery that your simulated code turns off stays on for Unity.** After `GetComponent<Collider>().enabled = false;`, it still stops a Unity `Rigidbody`.
* **With the mirror on, a simulated body's colliders are static to Unity.** Their Transform moves them each frame. A Unity `Rigidbody` resting on one isn't woken or carried along as it moves. This costs Unity's physics more than a kinematic body would.
* **An object that stays Unity's isn't touched.** With `UnityOnlyPhysics` or a Unity `Rigidbody`, on it or above it, its colliders stay as they are, whatever the mirror says.

Cheetah never sets `Physics.simulationMode` and never calls `Physics.Simulate`.

## If you get an error

### Plain code changed a body

Setting a member does nothing from plain code. Neither do `AddForce` and the other pushes, `MovePosition`, `MoveRotation`, `Move`, `Sleep` and `WakeUp`. The Console shows an error that points at the object, once for each member:

> Plain C# called AddForce on Ball's PurrRigidbody, which the simulation's physics moves: it is left as the match has it, here and on every machine. Change it in a [Simulate] method of a simulated class on the object (`GetComponent<PurrRigidbody>()` there), from what an input or a [Command] tells it. Said once

Do what it says: make the change in a `[Simulate]` method. Setting a joint's member from plain code while the game runs is also ignored and reported.

### `OnCollisionEnter` never runs in a plain script

On a simulated object, a plain script's touch messages run only when a Unity `Rigidbody` touches the collider. They never run for the match's touches. The editor tells you once for each class, when the object first shows.

Write an `[On<Events.Touched>, Local]` or `[On<Events.Parted>, Local]` method in the object's simulated class instead. See [Collisions and triggers](touches.md).
{% endtab %}
{% tab title="Godot" %}
## Reading physics from a HUD

Some values belong to Godot in plain code, not to the match: a character's floor check and a body's velocity. A character can report that it isn't on the floor while it stands on a platform. A moving ball can report zero speed.

So save the value in a simulated field, and read that field from the HUD once the frame is shown.

**Is the character on the floor?**

1. Declare `var grounded := false` on the character.
2. In the simulated tick, set `grounded = is_on_floor()` right after `move_and_slide()`.
3. In the HUD, read `player.grounded`.

**How fast is the ball?**

1. Declare `var shot_speed := 0.0` on the rigid body.
2. In the simulated tick, set `shot_speed = linear_velocity.length()`.
3. In the HUD, read `ball.shot_speed`.

This is the speed at that line. A later impulse or collision can change it.

## If you get an error

In both 2D and 3D, the build reports a plain read of a character's contacts or velocity, or of a rigid body's velocities (PGD0115). Read a saved field instead, as above.

The build can only report this where it knows the body is simulated, so give HUD parameters the simulated script's type. A dynamic lookup such as `get_node("Player").is_on_floor()` can still return Godot's own result with no error.

## Godot's own physics

Godot's own physics never moves a simulated body. The runner freezes each rigid body it shows and sets its place from the match, with the scale the scene gives it.
{% endtab %}
{% tab title="Godot C#" %}
## Reading physics from a HUD

Some values belong to Godot in plain code, not to the match: a character's floor check and a body's velocity. A character can report that it isn't on the floor while it stands on a platform. A moving ball can report zero speed.

So save the value in a simulated field, and read that field from the HUD once the frame is shown.

**Is the character on the floor?**

1. Declare `public bool Grounded;` on the character.
2. In the simulated tick, set `Grounded = IsOnFloor();` right after `MoveAndSlide();`.
3. In the HUD, read `player.Grounded`.

**How fast is the ball?**

1. Declare `public float ShotSpeed;` on the rigid body.
2. In the simulated tick, set `ShotSpeed = LinearVelocity.Length();`.
3. In the HUD, read `ball.ShotSpeed`.

This is the speed at that line. A later impulse or collision can change it.

## If you get an error

In both 2D and 3D, the build reports a plain read of a character's contacts or velocity, or of a rigid body's velocities (PGC0010). Read a saved field instead, as above.

The build can only report this where it knows the body is simulated, so give HUD parameters the simulated script's type. A dynamic lookup can still return Godot's own result with no error.

## Godot's own physics

Godot's own physics never moves a simulated body. The runner freezes each rigid body it shows and sets its place from the match, with the scale the scene gives it.
{% endtab %}
{% tab title="Three.js" %}
## Show a body in your scene

You don't need to do anything. `@purrnet/three` moves each entity's model from its body every frame, so your Three.js scene always shows where the match's bodies are.

For everything else that runs only on this machine, see [Showing the match on screen](../../simulated-code/views.md).
{% endtab %}
{% tab title="Unreal" %}
## Read a body from a HUD or Tick

Read the Actor's place as usual. You get the match's values as the frame shows them, between two ticks. A *tick* is a fixed step of the match's time.

`Tick` can't ask a Purr Body its speed. Copy the speed into a `UPROPERTY` in simulated code, and read that field.

## Use Unreal's own collision

The match makes its own collision from your components. Unreal's stays on your simulated Actors too, for what isn't part of the match: your own `LineTraceSingleByChannel`, `OnComponentBeginOverlap`, `OnClicked`, a ragdoll, or a Character that isn't simulated.

Unreal moves that collision with each Actor, which costs time. If your game only asks the match, turn it off for all simulated Actors in **Project Settings > Plugins > PurrNet Cheetah > Unreal Collision**. Your own traces, overlaps and clicks then pass through them. The match doesn't change.

To keep one Actor's, turn it on again in its `BeginPlay`:

{% code title="Statue.h" %}
```cpp
UCLASS()
class AStatue : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(VisibleAnywhere) TObjectPtr<UStaticMeshComponent> Mesh;

	AStatue()
	{
		Mesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh"));
		Mesh->SetupAttachment(RootComponent);
	}

	virtual void BeginPlay() override
	{
		Super::BeginPlay();
		Mesh->SetCollisionEnabled(ECollisionEnabled::QueryOnly);      // this machine's clicks and traces meet it
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](../../simulated-code/views.md): views and local code in general.
* [Differences from your engine](differences.md): how the match's physics compares with your engine's.
