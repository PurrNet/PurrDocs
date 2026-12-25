---
description: Show explosions, muzzle flashes, sparks and their sounds when something happens in the match.
---

# Effects and sounds

Show an explosion, a muzzle flash or a hit's sparks when something happens in the match.

An effect is *local*: each machine makes its own copy, only for its own player. So you make it from a View, right where its cause is. ([Showing the match on screen](views.md) explains Views.)

## Show a muzzle flash

This cannon fires every 30 *ticks* (fixed steps of the match's time). Each machine shows a flash when it does:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Cannon : SimulatedIdentity
{
    public GameObject muzzleFlash;   // a prefab of particles and a sound, set in the Inspector
    public int ticks;

    [Simulate]
    void Fire()
    {
        ticks += 1;
        if (ticks % 30 != 0) return;
        View(() =>
        {
            if (muzzleFlash != null)
            {
                var fx = Instantiate(muzzleFlash, transform.position, transform.rotation);
                fx.transform.localScale = Vector3.one * 2f;
                Destroy(fx, 3f);
            }
        });
    }
}
```

* `Fire` runs in the match. It decides when the cannon fires.
* `View(() => ...)` runs once on each machine, after the tick has run there.
* Inside it, you use Unity's own `Instantiate` and `Destroy`.
* The class is `partial` because it uses `View(...)`.
{% endtab %}

{% tab title="Godot" %}
{% code title="cannon.gd" %}
```gdscript
class_name Cannon
extends SimulatedIdentity

@export var _muzzle_flash: PackedScene   # particles and a sound: this machine's, so its name starts with _
var ticks := 0


func _ready() -> void:
	Simulated.on(tick, _fire)


func _fire(_delta: float) -> void:
	ticks += 1
	if ticks % 30 != 0:
		return
	var at := global_position
	Simulated.view(func():
		var fx := _muzzle_flash.instantiate() as Node3D
		get_tree().current_scene.add_child(fx)
		fx.global_position = at
	)
```
{% endcode %}

* `_fire` runs in the match. It decides when the cannon fires.
* `Simulated.view(...)` runs once on each machine, after the tick has run there.
* `_muzzle_flash` starts with `_`, so the field is local.
* The flash is added to the current scene, not to the cannon. It stays where it was made and plays to its end.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Cannon.cs" %}
```csharp
public partial class Cannon : SimulatedIdentity
{
    [Export] public PackedScene MuzzleFlash;   // particles and a sound
    public int Ticks;

    [Simulate]
    void Fire()
    {
        Ticks += 1;
        if (Ticks % 30 != 0) return;
        Vector3 at = GlobalPosition;
        View(() =>
        {
            var fx = MuzzleFlash.Instantiate<Node3D>();
            GetTree().CurrentScene.AddChild(fx);
            fx.GlobalPosition = at;
        });
    }
}
```
{% endcode %}

* `Fire` runs in the match. It decides when the cannon fires.
* `View(() => ...)` runs once on each machine, after the tick has run there.
* The class is `partial` because it uses `View(...)`.
{% endtab %}

{% tab title="Three.js" %}
```ts
import { simulate, Simulated, View, type i32 } from "@purrnet/cheetah";
import { muzzleFlash } from "./effects.js";

export class Cannon extends Simulated {
    ticks: i32 = 0;

    @simulate fire() {
        this.ticks += 1;
        if (this.ticks % 30 !== 0) return;
        const at = this.position;
        View(() => muzzleFlash(at));
    }
}
```

* `fire` runs in the match. It decides when the cannon fires.
* `View(() => ...)` runs once on each machine, after the tick has run there.
* `muzzleFlash` is your page's own function.
{% endtab %}

{% tab title="Unreal" %}
{% code title="Cannon.h" %}
```cpp
UCLASS()
class ACannon : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<UParticleSystem> MuzzleFlash;   // particles: Unreal's, this machine's
	UPROPERTY() int32 Ticks = 0;

	SIMULATE() void Fire();
	VIEW_CALL() UFUNCTION() void ShowFlash(FVector At, FRotator Facing);
};
```
{% endcode %}

{% code title="Cannon.cpp" %}
```cpp
void ACannon::Fire()
{
	Ticks += 1;
	if (Ticks % 30 != 0) return;
	ShowFlash(GetActorLocation(), GetActorRotation());
}

void ACannon::ShowFlash(FVector At, FRotator Facing)      // any Unreal C++
{
	if (MuzzleFlash) UGameplayStatics::SpawnEmitterAtLocation(this, MuzzleFlash, At, Facing);
}
```
{% endcode %}

* `Fire` runs in the match. It decides when the cannon fires.
* `ShowFlash` is marked `VIEW_CALL()`. It runs once on each machine, after the tick has run there.
* The place and the rotation are worked out in the match, at the call.
* Simulated code can't spawn an emitter itself: `MuzzleFlash` and `UGameplayStatics` are local.
{% endtab %}
{% endtabs %}

## How effects behave

* **The effect appears where the match has the object.** Values from the match are copied at the line where you start the effect.
* **In a loop, you get one effect per pass**, each with that pass's values.
* **The match doesn't know about the effect.** It isn't an entity, and it is never rolled back, sent or checked. That makes effects cheap. It also means that simulated code can't ask anything about one later.
* **Your local scripts can make any effect they like.** A HUD, a camera or a plain script isn't part of the match, so it needs no View.

{% tabs %}
{% tab title="Unity" %}
* **You can destroy the object right after.** A View written before `Destroy(gameObject)` still runs. A barrel that destroys itself still shows its explosion where it stood.
* **`Invoke` works.** In a method that runs later through `Invoke("Explode", fuse)`, the View runs when that method does.
* **An effect with Unity's own `Rigidbody` uses Unity's physics.** It lands on the level's colliders, as in any Unity project. See "What Unity sees of the simulation's objects" in [Physics](../world/physics/README.md).
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
Unreal has no View lambda, because C++ can't run one from simulated code. Start an effect from a `VIEW_CALL()` method or a [local handler](views.md#hear-an-event-on-this-machine). In a Blueprint, use a Custom Event with a **Match View Call** node right after it.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## If you forget the View

An `Instantiate` that is only for showing, written in a simulated method without a View, gives an error. Your IDE's fix and **Make Simulated** wrap it for you, together with the test that the field is set.

Cheetah takes a line for an effect when all of these are true:

* **You instantiate a field of the class** (or of a base class) that you set in the Inspector. Its type is `GameObject` or a Unity component: `ParticleSystem`, `AudioSource`, `Light`, or a plain `MonoBehaviour` of yours.
* **You use only Unity's things on the result**, or nothing at all.
* **No other simulated line uses the field**, except to test that it is set: `if (hitEffect != null) Instantiate(hitEffect, ...);`.

For example, `Instantiate(hitEffect, transform.position, Quaternion.identity);` uses nothing of the result. These lines on the result are fine too, and move into the View with it:

* `fx.transform.localScale = ...`
* `fx.transform.SetParent(...)`
* `Destroy(fx, 2f)`
* `fx.GetComponent<ParticleSystem>().Play()`
* `Instantiate(shotSound, transform).Play()`

## When the Inspector decides

A `GameObject` field can hold an enemy's prefab or a puff of smoke. If the code does nothing special with the result, it doesn't say which. Then the prefab in the Inspector decides, object by object:

```csharp
public partial class Gun : SimulatedIdentity
{
    public GameObject shot;   // a bullet's prefab on one gun, a muzzle flash's on another
    public int ticks;

    [Simulate]
    void Fire()
    {
        ticks += 1;
        if (ticks % 30 != 0 || shot == null) return;
        var made = Instantiate(shot, transform.position, transform.rotation);
        Destroy(made, 1f);
    }
}
```

| `shot` holds | What the line does |
|---|---|
| A simulated prefab: a simulated class at its root, or simulated objects under it | Spawns an entity in the match. `Destroy(made, 1f)` destroys it after one second of the match's time. |
| A prefab with nothing simulated: particles, a sound, a light | Makes an effect, once on each machine. Unity's own `Destroy` removes it. |
| Nothing | `shot == null` is true, as in Unity. |

Two Guns of one class can hold different kinds. The IDE points this out at the line (PCS0924). Until it is decided how such a line should be written, it stays where you wrote it, without a View.

The Inspector can decide only when the code does things that work for both kinds:

* `Instantiate(shot);`, `Instantiate(shot, p, r);`, or under the object's own Transform: `Instantiate(shot, transform)`.
* `Destroy` of the result, now or after a time. Write it on the lines right after (`Destroy(made, 1f);`) or around it (`Destroy(Instantiate(shot, p, r), 1f);`).
* A test that the field is set, anywhere: `if (shot == null) return;`. This works for an effect too: the build marks the field as set, without keeping Unity's object in the match.

It costs the match one comparison where the line runs. The entity also keeps the field's prefab, as a spawner does.

## When the code decides

Some lines can only be a spawn in the match:

* The field's type is a simulated class: `public Bullet shot;`.
* You keep the result in a field or pass it on: `lastShot = Instantiate(shot, ...);`.
* You use something simulated on the result: `Instantiate(shot).GetComponent<Bullet>()`.
* You make it under another object's Transform: `Instantiate(crate, hold)`.
* Another line uses the field: `other = shot;`.
* The class isn't `partial`. An effect needs the generated part.

Some lines can only be an effect:

* The field's type is a Unity component: `public ParticleSystem shot;`.
* You use Unity's things on the result: `made.transform.localScale = ...`, `made.GetComponent<ParticleSystem>().Play()`.

## If you get an error

The build compares the prefab in the Inspector with what the code makes:

* **An effect's field holds a simulated prefab, or a simulated object of the scene.** The error names the object and the field. It gives the line to write, with the class on the prefab's root: `public Enemy enemyPrefab;`.
* **A spawn's field holds a prefab with no simulated class.** The error says how to make it an effect.
* **A field that the Inspector decides holds a simulated object of the scene.** Set it to a prefab.

These lines give an error too:

* **`if (hitEffect == null) return;` before an effect.** The match doesn't keep the field, so it can't test it. Test it in the View: `View(() => { if (hitEffect != null) Instantiate(hitEffect, ...); });`.
* **A Unity component made where it can't be an effect.** Another line uses the field, or you use something simulated on the result. The message names that line.
* **An element of a list or an array** (`Instantiate(hitEffects[i], ...)`), a local variable or another object's field. Keep the prefab in a field of the class.
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](views.md): animations, UI and the other ways to show things.
* [Events](events.md): hear the match's events on this machine.
