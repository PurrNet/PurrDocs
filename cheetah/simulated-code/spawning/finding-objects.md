---
description: Loop over every object of a class, keep one in a field, and find objects from a HUD.
---

# Find other objects

## Find the nearest

This turret loops over every `Target` in the match, and hurts the nearest one in reach:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Turret : SimulatedIdentity
{
    public float reach = 8;

    [Simulate]
    void Shoot()
    {
        Target target = null;
        float best = reach;
        foreach (var t in FindAll<Target>())
        {
            var offset = t.transform.localPosition - transform.localPosition;
            if (offset.magnitude >= best) continue;
            best = offset.magnitude;
            target = t;
        }
        if (target != null) target.Hurt(1);
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="turret.gd" %}
```gdscript
class_name Turret
extends SimulatedIdentity

var reach := 8.0


#@simulate
func _shoot(_delta: float) -> void:
	var target: Target = null
	var best := reach
	for t: Target in Simulated.find_all(Target):
		var away := t.position.distance_to(position)
		if away >= best:
			continue
		best = away
		target = t
	if target != null:
		target.hurt(1)
```
{% endcode %}

Write the loop variable's type, as in `for t: Target in ...`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Turret.cs" %}
```csharp
public partial class Turret : SimulatedIdentity
{
    public float Reach = 8f;

    [Simulate]
    void Shoot()
    {
        Target target = null;
        float best = Reach;
        foreach (var t in FindAll<Target>())
        {
            float away = t.Position.DistanceTo(Position);
            if (away >= best) continue;
            best = away;
            target = t;
        }
        if (target != null) target.Hurt(1);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="turret.ts" %}
```ts
import { simulate, Simulated, type i32 } from "@purrnet/cheetah";

export class Target extends Simulated {
    hp: i32 = 10;

    hurt(amount: i32) { this.hp -= amount; }
}

export class Turret extends Simulated {
    reach = 8;

    @simulate shoot() {
        let target: Target | null = null;
        let best = this.reach;
        for (const t of Target.findAll()) {
            const away = t.position.distance(this.position);
            if (away >= best) continue;
            best = away;
            target = t;
        }
        if (target !== null) target.hurt(1);
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Turret.cpp" %}
```cpp
// SIMULATE() void Shoot();
void ATurret::Shoot()
{
	ATarget* Target = nullptr;
	float Best = Reach;
	for (ATarget* T : Match::FindAll<ATarget>())
	{
		const FVector Offset = T->GetActorLocation() - GetActorLocation();
		const float Away = Offset.Size();
		if (Away >= Best) continue;
		Best = Away;
		Target = T;
	}
	if (Target) Target->Hurt(1);
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unreal" %}
It finds simulated components too. In a Blueprint, use **Match Find All**.

Unreal's own names work as well, such as `TActorRange`, `GetActorOfClass` and `GetAllActorsWithTag`. In simulated code, they find what is in the match.
{% endtab %}
{% endtabs %}

To find the object a player owns, see [Get a player's object](../player-objects.md).

## Keep one in a field

Then you don't need to search again. Test it before you use it, because the object can be destroyed:

{% tabs %}
{% tab title="Unity" %}
```csharp
public Target target;

if (target != null) target.Hurt(1);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
var target: Target

if target != null:
	target.hurt(1)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public Target Target;

if (Target != null) Target.Hurt(1);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
target: Target | null = null;

if (this.target !== null) this.target.hurt(1);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
UPROPERTY() TObjectPtr<ATarget> Target;

if (Target) Target->Hurt(1);
```
{% endtab %}
{% endtabs %}

Without the test, reading a destroyed object gives zeros and changing it does nothing. While you develop, the log shows an error for it.

## Find objects from a HUD

{% tabs %}
{% tab title="Unity" %}
In an ordinary script, use Unity's own call:

```csharp
var targets = Object.FindObjectsByType<Target>(FindObjectsSortMode.None);
```

On Unity 6000.5 and newer, leave out `FindObjectsSortMode.None`.
{% endtab %}
{% tab title="Godot" %}
`Simulated.find_all(Target)` works in a HUD's `_process` too.
{% endtab %}
{% tab title="Godot C#" %}
In `_Process` or an ordinary script, use `Match.FindAll<Target>()`.
{% endtab %}
{% tab title="Three.js" %}
On the page, use `sim.entities(Target)`. You get the same object each frame, for as long as it lives.
{% endtab %}
{% tab title="Unreal" %}
Find them as you find any Actor of the level, for example with `TActorRange<ATarget>(GetWorld())`.
{% endtab %}
{% endtabs %}

## Good to know

* **Don't count on the order.** It is the same on every machine, but it can differ from the order in your scene. To fill the lowest free seat, compare a seat number.

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **A field of type `Entity`** can hold any object, whatever its class. You can destroy it, or send it an [event](../events.md).
{% endtab %}
{% tab title="Godot" %}
* **To count them,** use `size()` or `is_empty()`.
* **To keep some of them,** append them to a typed array: `var winners: Array[Target] = []`.
{% endtab %}
{% tab title="Unreal" %}
* **An Actor's tags** are part of the match when your simulated code names them.
{% endtab %}
{% endtabs %}

## Next

* [Events](../events.md): tell another object what happened.
* [Many objects](../many-objects.md): run one method over thousands of objects.
