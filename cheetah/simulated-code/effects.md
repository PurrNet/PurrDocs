---
description: Make explosions, muzzle flashes and sounds on each machine once the tick has run, without putting them in the match.
---

# Effects

An explosion, a muzzle flash, a hit's sparks: each of these is something only this machine shows. So you make it in a
View, right where its cause is (see [What only this machine shows](views.md)). Each machine makes the effect once,
after the tick has run there, at the place where the match has your object.

The match doesn't keep an effect. It is not an entity, and it isn't rolled back, sent or checked. That is what makes
effects cheap, and also why the match's code can't ask anything of one later.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
Not available in Unreal yet: the View lambda, which C++ can't run, and a Blueprint's own view call. Start an effect
from a `VIEW_CALL()` method or a local handler instead (see [What only this machine shows](views.md)).
{% endhint %}
{% endtab %}
{% endtabs %}

## A cannon's muzzle flash

This cannon fires every 30 ticks, and each machine shows a flash when it does:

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
{% endtab %}

{% tab title="Unreal" %}
The flash is a `VIEW_CALL()` method: the tick sends the call with the place it hands it, and each machine runs the
method once, after the tick has run there.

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

What the call hands the method is worked out in the match, at the call. Simulated code can't spawn an emitter itself:
`MuzzleFlash` and `UGameplayStatics` are this machine's.
{% endtab %}
{% endtabs %}

What a View reads of the match is taken as it is at the View's line. The object's place is where the match has it at
that moment, and a loop's counter is that pass's value. A View inside a loop runs once for each time the loop passes it.

{% tabs %}
{% tab title="Unity" %}
The class is `partial`, as any simulated class with a View is: the lambda becomes a method of a part of the class that
is made for you.

The `muzzleFlash` field stays Unity's, and the build checks what the Inspector put in it (see
[Written in the match](#written-in-the-match) below).

A View in a method that runs later through `Invoke("Explode", fuse)` runs when that method does, as in any other
method. A View written just before `Destroy(gameObject)` still runs: what it reads (`transform.position`, the prefab
field) is copied at its line, so a barrel that destroys itself as it explodes still shows the explosion where it
stood.
{% endtab %}

{% tab title="Godot" %}
The scene is kept in a field whose name starts with `_`, because it is this machine's. The effect is made under the
current scene, so it stays where it was made and plays out on its own.
{% endtab %}

{% tab title="Godot C#" %}
The class is `partial`, as any simulated class with a View is: the lambda becomes a method of a part of the class that
is made for you.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Written in the match

If you leave an `Instantiate` that is only for showing in a simulated method, outside a View, it is an error that says
to wrap it, together with its test that the field is set. Your IDE's fix and **Make Simulated** wrap it for you.

A line is taken for such an effect when all of these hold:

* **What you hand it is a field of the class** (or of a class it derives from) that you set in the Inspector, typed
  `GameObject` or one of Unity's components (`ParticleSystem`, `AudioSource`, `Light`, a plain `MonoBehaviour` of
  yours): `public GameObject hitEffect;`, `public ParticleSystem muzzleFlash;`.
* **What it makes is asked only Unity's things.** Either nothing at all
  (`Instantiate(hitEffect, transform.position, Quaternion.identity);`), or Unity's things on the lines after, in a
  local: `fx.transform.localScale = ...`, `fx.transform.SetParent(...)`, `Destroy(fx, 2f)`,
  `fx.GetComponent<ParticleSystem>().Play()`, `Instantiate(shotSound, transform).Play()`. Those lines go along with it.
* **No other line of your simulated code names the field**, except a test that it is set:
  `if (hitEffect != null) Instantiate(hitEffect, ...);`.

## When the Inspector decides

A `GameObject` field whose `Instantiate` asks nothing of what it makes could hold an enemy's prefab or a puff of
smoke, and the code doesn't say which. In that case the Inspector decides, object by object, as it does in Unity:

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

* Where `shot` holds a prefab of the match's (a simulated class at its root, or the match's objects under it), the line
  makes an entity of the match, and `Destroy(made, 1f)` destroys it a second of the match's time later.
* Where it holds a prefab with none of those (particles, a sound, a light), the line is an effect: made once on each
  machine, as a View is, and Unity's own `Destroy` takes it away.
* Where it holds nothing, `shot == null` is true, as in Unity. It is false for an effect too: the build writes a mark in
  the field for one, so the match knows it is set without keeping Unity's object.

Two Guns of one class may hold different kinds, and each does what Unity would do. The IDE points this out at the line
(PCS0924). Until it is decided how such a line should be written, it stays where you wrote it. These are the things
both kinds can answer, so the Inspector can still decide:

* nothing (`Instantiate(shot);`, `Instantiate(shot, p, r);`), or made under the object's own Transform
  (`Instantiate(shot, transform)`);
* `Destroy` of it, now or after a time, on the lines right after it (`Destroy(made, 1f);`) or around it
  (`Destroy(Instantiate(shot, p, r), 1f);`);
* a test that the field is set, anywhere (`if (shot == null) return;`).

It costs the match one comparison where the line runs, and keeps the field's prefab in the entity, as a spawner does.

## When it can only be one

Some lines can only be a spawn, and some can only be an effect:

* **A spawn**: a field typed by your simulated class (`public Bullet shot;`); what is made kept in a field, handed on,
  or asked something of the match's (`lastShot = Instantiate(shot, ...);`, `Instantiate(shot).GetComponent<Bullet>()`);
  made under another object's Transform (`Instantiate(crate, hold)`); the field named by another line (`other = shot;`);
  or a class that isn't `partial` (an effect needs the part the package writes).
* **An effect**: a field typed by one of Unity's components (`public ParticleSystem shot;`), or what is made asked
  Unity's things (`made.transform.localScale = ...`, `made.GetComponent<ParticleSystem>().Play()`).

The build checks what you set in the Inspector against what the code makes:

* An effect's field set to a prefab with a simulated class (or to one of the scene's simulated objects) is an error
  that says which object, which field, and the line to write: `public Enemy enemyPrefab;`, with the class the prefab's
  root has.
* A spawn's field set to a prefab with no simulated class gives an error that says how to make it an effect.
* A field the Inspector decides, set to one of the scene's simulated objects, gives an error that says to set it to a
  prefab.

## Refused, with what to write

* `if (hitEffect == null) return;` before an effect on its own. The match doesn't keep the field, so it can't ask
  whether it is set. Test it where the effect is made, in the View:
  `View(() => { if (hitEffect != null) Instantiate(hitEffect, ...); });`.
* One of Unity's components made where it can't be an effect (its field named by another line, or what it makes asked
  something of the match's). The message names the line that kept it from being one.
* An element of a list or an array (`Instantiate(hitEffects[i], ...)`), a local, or another object's field. Keep the
  prefab in a field of the class.
{% endtab %}
{% endtabs %}

## Good to know

* This machine's own scripts (a HUD, a camera, a plain script) make whatever they like, as always: they aren't part of
  the match.

{% tabs %}
{% tab title="Unity" %}
* An effect whose objects have a `Rigidbody` of Unity's own moves under Unity's physics, as in any Unity project, and
  lands on the level's colliders. The package leaves Unity's physics as your project has it (see "What Unity sees of
  the simulation's objects" in [Physics](../world/physics/README.md)).
{% endtab %}
{% endtabs %}

## Next

* [What only this machine shows](views.md): Views, local handlers, view methods and view calls.
* [Events](events.md): hearing the match's events on this machine.
