---
description: Find every object of a class in simulated code or in a HUD, and remember one of them.
---

# Find other objects

Simulated code can ask for every object of a class. This turret finds the nearest target in reach and hurts it:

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
            float away = Vector3.Distance(t.transform.localPosition, transform.localPosition);
            if (away >= best) continue;
            best = away;
            target = t;
        }
        // Another object's method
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


func _ready() -> void:
	Simulated.on(tick, _shoot)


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
		# Another node's function
		target.hurt(1)
```
{% endcode %}

Give the loop variable its type, as in `for t: Target in ...`.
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
        // Another node's method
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
        // Another object's method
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
		const float Away = FVector::Dist(T->GetActorLocation(), GetActorLocation());
		if (Away >= Best) continue;
		Best = Away;
		Target = T;
	}
	// Another Actor's method
	if (Target) Target->Hurt(1);
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unreal" %}
It finds simulated components too. In a Blueprint, the node is **Match Find All**.
{% endtab %}
{% endtabs %}

## Remember one

Keep it in a field of its class. You can read its fields and call its methods. Test it first, because the object may be gone:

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

## From a HUD

{% tabs %}
{% tab title="Unity" %}
In plain C#, find active Unity objects by their simulated class:

```csharp
var targets = UnityEngine.Object.FindObjectsByType<Target>(FindObjectsSortMode.None);
```
{% endtab %}
{% tab title="Godot" %}
Use `Simulated.find_all(Target)` in a HUD's `_process`.
{% endtab %}
{% tab title="Godot C#" %}
Use `Match.FindAll<Target>()` in `_Process` or a plain script.
{% endtab %}
{% tab title="Three.js" %}
Use `sim.entities(Target)` on the page. It gives you the same object each frame while it lives.
{% endtab %}
{% tab title="Unreal" %}
Find them as you find any Actor. The Unreal sample's HUD sends a command to its arena this way:

```cpp
for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
```
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **`FindObjectsByType`** searches the objects this machine shows. `FindAll<T>()` searches the match, in simulated code.
* **`entity`** is the object as the match knows it. A field of type `Entity` can name any object, and `target.Send(...)` sends it an [event](../events.md).
* **Using an object that is gone** reads zeros and changes nothing. Unity would throw.
{% endtab %}
{% tab title="Godot" %}
* **Count them** with `size()` or `is_empty()`.
* **Keep some of them** in a typed array: `var winners: Array[Target] = []`.
* **The order** can differ from the scene tree. To fill the lowest free seat, compare a seat number.
{% endtab %}
{% tab title="Godot C#" %}
* **`Entity`** is the node as the match knows it. A field of type `Entity` can name any node, and `target.Send(...)` sends it an [event](../events.md).
{% endtab %}
{% tab title="Unreal" %}
* **In simulated code,** a pointer to an Actor that is gone tests as false.
* **In local code,** it is the Actor that shows the object, or null when none does.
{% endtab %}
{% endtabs %}

## Next

* [Many objects and plain data](../many-objects.md): one method over thousands of objects.
* [Events](../events.md): tell another object what happened.
