---
description: Show an explosion or a muzzle flash, and play its sound, when something happens in the match.
---

# Effects and sounds

Explosions, muzzle flashes and sounds aren't part of the match. Each machine creates its own, with your engine's usual code.

## Spawn an effect

This barrel explodes when it gets hit. The hit is an [event](events.md):

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Hit : IEvent
{
    public int damage;
}

public partial class Barrel : SimulatedIdentity
{
    public GameObject explosion;

    [On<Hit>]
    void Explode()
    {
        View(() =>
        {
            var effect = Instantiate(explosion);
            effect.transform.position = transform.position;
            Destroy(effect, 3f);
        });
        Destroy(gameObject);
    }
}
```

`explosion` is an ordinary prefab with particles and a sound. `View(...)` spawns it once on each screen, and removes it after 3 seconds.
{% endtab %}
{% tab title="Godot" %}
{% code title="barrel.gd" %}
```gdscript
class_name Barrel
extends SimulatedIdentity

signal hit(damage: int)

@export var _explosion: PackedScene


#@on(hit)
func _explode(_damage: int) -> void:
	var at := global_position
	Simulated.view(func():
		var effect := _explosion.instantiate() as Node3D
		get_tree().current_scene.add_child(effect)
		effect.global_position = at
	)
	queue_free()
```
{% endcode %}

`_explosion` is an ordinary scene with particles and a sound. Its name starts with `_` because it isn't part of the match. `Simulated.view(...)` spawns it once on each screen.

* Add it to the current scene, not to the barrel. Otherwise, it disappears with the barrel.
* Let it remove itself: in the explosion's own script, call `queue_free()` when the particles emit `finished`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Barrel.cs" %}
```csharp
public struct Hit : IEvent
{
    public int Damage;
}

public partial class Barrel : SimulatedIdentity
{
    [Export] public PackedScene Explosion;

    [On<Hit>]
    void Explode()
    {
        Vector3 at = GlobalPosition;
        View(() =>
        {
            var effect = Explosion.Instantiate<Node3D>();
            GetTree().CurrentScene.AddChild(effect);
            effect.GlobalPosition = at;
        });
        QueueFree();
    }
}
```
{% endcode %}

`Explosion` is an ordinary scene with particles and a sound. `View(...)` spawns it once on each screen.

* Add it to the current scene, not to the barrel. Otherwise, it disappears with the barrel.
* Let it remove itself: in the explosion's own script, call `QueueFree()` when the particles emit `Finished`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="barrel.ts" %}
```ts
import { MatchEvent, on, Simulated, View, type i32 } from "@purrnet/cheetah";
import { playExplosion } from "./effects.js";

export class Hit extends MatchEvent {
    damage: i32 = 1;
}

export class Barrel extends Simulated {
    @on(Hit) explode() {
        const at = this.position;
        View(() => playExplosion(at));
        this.destroy();
    }
}
```
{% endcode %}

`playExplosion` is your page's own function. It adds the particles to your Three.js scene and plays the sound. `View(...)` calls it once on each screen.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Barrel.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Barrel.generated.h"

USTRUCT()
struct FStruck : public FMatchEvent
{
	GENERATED_BODY()

	UPROPERTY() int32 Damage = 1;
};

UCLASS()
class ABarrel : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<UParticleSystem> Explosion;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Boom;

	ON(Struck) void Explode()
	{
		ShowExplosion(GetActorLocation());
		Destroy();
	}

	VIEW_CALL() UFUNCTION() void ShowExplosion(FVector At)
	{
		UGameplayStatics::SpawnEmitterAtLocation(this, Explosion, At);
		UGameplayStatics::PlaySoundAtLocation(this, Boom, At);
	}
};
```
{% endcode %}

`VIEW_CALL()` runs the method once on each screen. For a Niagara system, use `UNiagaraFunctionLibrary::SpawnSystemAtLocation`.

In a Blueprint, use a Custom Event with a **Match View Call** node right after it.
{% endtab %}
{% endtabs %}

The barrel is destroyed on the next line, but the explosion still plays where the barrel was.

To play a sound on an object that stays, see [Play a sound or an effect](events.md#play-a-sound-or-an-effect).

## Good to know

* **An effect can't change the match.** If the explosion also hurts players, do that in your simulated code, next to the effect.
* **You don't have to send an effect to other players.** The same code runs on their machines.
* **Using the same effect in several places?** Give it a name. See [Reuse an effect](views/reuse-an-effect.md).

{% tabs %}
{% tab title="Unity" %}
* **Don't forget the `View`.** Without it, `Instantiate` can spawn an object in the match instead. [Spawn or effect?](effects/spawn-or-effect.md) explains how Cheetah tells them apart.
* **An effect with a `Rigidbody` uses Unity's own physics,** so debris lands on the level's colliders as usual.
{% endtab %}
{% tab title="Unreal" %}
* **`SpawnActor` in a `VIEW_CALL()` method** creates an ordinary Actor on this screen only, such as a decal or an empty shell. For an Actor in the match, use `Match::Spawn` in your simulated code.
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](views.md): UI, animations, and effects that wait for the server.
* [Make a small arena shooter](../getting-started/arena-shooter.md): use all of this in one game.
* [Physics](../world/physics/README.md): make objects fall, bounce and push each other.
