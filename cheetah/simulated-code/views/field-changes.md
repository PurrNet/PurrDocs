---
description: Run code when a field of a simulated object changes, in the match or only on this machine.
---

# When a field changes

A field-change handler runs when a simulated field gets a new value. You don't compare it with the last value yourself.

This forge counts how often it heats up, which is part of the match. It also plays a sound when it overheats, which is local and waits for the server:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Forge : SimulatedIdentity
{
    public float heat;
    public int transitions;
    public AudioSource overheatSound;

    [OnChanged(nameof(heat))]
    void OnHeatChanged(float oldHeat, float newHeat)
    {
        if (newHeat > oldHeat) transitions++;
    }

    [OnChanged(nameof(heat)), Local, Verified]
    void OnHeatVerified(float oldHeat, float newHeat)
    {
        if (newHeat >= 100f && oldHeat < 100f) overheatSound.Play();
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="forge.gd" %}
```gdscript
class_name Forge
extends SimulatedIdentity

var heat := 0.0
var transitions := 0


func _ready() -> void:
	Simulated.changed(heat, _on_heat_changed)
	Simulated.changed_verified("heat", _on_heat_verified)


func _on_heat_changed(old_heat: float, new_heat: float) -> void:
	if new_heat > old_heat:
		transitions += 1


func _on_heat_verified(old_heat: float, new_heat: float) -> void:
	if new_heat >= 100.0 and old_heat < 100.0:
		(get_node("OverheatSound") as AudioStreamPlayer3D).play()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Forge.cs" %}
```csharp
public partial class Forge : SimulatedIdentity
{
    public float Heat;
    public int Transitions;
    [Export] public AudioStreamPlayer3D OverheatSound;

    [OnChanged(nameof(Heat))]
    void OnHeatChanged(float oldHeat, float newHeat)
    {
        if (newHeat > oldHeat) Transitions++;
    }

    [OnChanged(nameof(Heat)), Local, Verified]
    void OnHeatVerified(float oldHeat, float newHeat)
    {
        if (newHeat >= 100f && oldHeat < 100f) OverheatSound.Play();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
```ts
import { local, onChanged, Simulated, verified, type f32, type i32 } from "@purrnet/cheetah";
import { hitSound } from "./ui.js";

export class Forge extends Simulated {
    heat: f32 = 0;
    transitions: i32 = 0;

    @onChanged("heat")
    onHeatChanged(oldHeat: f32, newHeat: f32) {
        if (newHeat > oldHeat) this.transitions += 1;
    }

    @onChanged("heat") @local @verified
    onHeatVerified(oldHeat: f32, newHeat: f32) {
        if (newHeat >= 100 && oldHeat < 100) hitSound.play();
    }
}
```
{% endtab %}
{% tab title="Unreal" %}
{% code title="Forge.h" %}
```cpp
UCLASS()
class AForge : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() float Heat = 0;
	UPROPERTY() int32 Transitions = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> OverheatSound;

	ON_CHANGED(Heat) void Count(float Was)
	{
		if (Heat > Was) Transitions++;
	}

	ON_CHANGED(Heat, Local, Verified) UFUNCTION() void Warn(float Was, float Now)
	{
		if (Now >= 100 && Was < 100) UGameplayStatics::PlaySoundAtLocation(this, OverheatSound, GetActorLocation());
	}
};
```
{% endcode %}

In a Blueprint, use **On Heat Changed (Simulated)** or **(Local)**. There is one for each variable.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
| Mark | Runs |
|---|---|
| `[OnChanged(nameof(heat))]` | In the match |
| `[OnChanged(nameof(heat)), Local]` | On this machine, at once |
| `[OnChanged(nameof(heat)), Local, Verified]` | On this machine, once the server has confirmed it |
{% endtab %}
{% tab title="Godot" %}
| Register with | Runs |
|---|---|
| `Simulated.changed(heat, fn)` | In the match |
| `Simulated.changed_local("heat", fn)` | On this machine, at once |
| `Simulated.changed_verified("heat", fn)` | On this machine, once the server has confirmed it |
{% endtab %}
{% tab title="Godot C#" %}
| Mark | Runs |
|---|---|
| `[OnChanged(nameof(Heat))]` | In the match |
| `[OnChanged(nameof(Heat)), Local]` | On this machine, at once |
| `[OnChanged(nameof(Heat)), Local, Verified]` | On this machine, once the server has confirmed it |
{% endtab %}
{% tab title="Three.js" %}
| Mark | Runs |
|---|---|
| `@onChanged("heat")` | In the match |
| `@onChanged("heat") @local` | On this machine, at once |
| `@onChanged("heat") @local @verified` | On this machine, once the server has confirmed it |
{% endtab %}
{% tab title="Unreal" %}
| Mark | Runs |
|---|---|
| `ON_CHANGED(Heat)` | In the match |
| `ON_CHANGED(Heat, Local) UFUNCTION()` | On this machine, at once |
| `ON_CHANGED(Heat, Local, Verified) UFUNCTION()` | On this machine, once the server has confirmed it |
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* **The handler takes** nothing, the new value, or the old value and the new one.
* **The field can hold** a number, a bool, an enum, a vector, a rotation, a color, an entity or a plain struct.
{% endtab %}
{% tab title="Unreal" %}
* **The handler takes** nothing, the old value, or the old value and the new one.
* **The field can hold** a number, a `bool`, an enum, a vector, a rotation, a color, an `FPlayerID`, a pointer to a simulated Actor, or a `USTRUCT` of those.
{% endtab %}
{% endtabs %}

* **It doesn't run for the value an object spawns with.** Nothing changed.

{% tabs %}
{% tab title="Unity" %}
## Watch a static field

A static field of a simulated class is one value for the whole match. A static `[OnChanged]` method watches it, with the same three forms:

```csharp
public class Convoy : SimulatedIdentity
{
    // The match's: every machine has the same
    public static int scrap;
    // This machine's own
    [Local] public static int shown;

    [OnChanged(nameof(scrap))]
    static void ScrapMatch(int now)
    {
        if (now >= 10) scrap = 0;
    }

    [OnChanged(nameof(scrap)), Local]
    static void ScrapHere(int now) => shown = now;
}
```

* The method is static when the field is static. A mix is an error that says which one to change (PCS0555).
* **An instance `[OnChanged, Local]` method** is ordinary C# on the object that shows the entity. It can use Unity's objects and plain C#.
* **A static `[OnChanged, Local]` method** has no object, so it can't use Unity's objects or plain C# (PCS0510). It can only change `[Local]` static fields, as above. For a sound, a HUD or a log, read the static field in a `[View]` method.
{% endtab %}
{% tab title="Godot C#" %}
## Watch a static field

A static field of a simulated class is one value for the whole match. A static `[OnChanged]` method watches it, with the same three forms:

```csharp
public partial class Convoy : SimulatedIdentity
{
    // The match's: every machine has the same
    public static int Scrap;
    // This machine's own
    [Local] public static int Shown;

    [OnChanged(nameof(Scrap))]
    static void ScrapMatch(int now)
    {
        if (now >= 10) Scrap = 0;
    }

    [OnChanged(nameof(Scrap)), Local]
    static void ScrapHere(int now) => Shown = now;
}
```

* The method is static when the field is static. A mix is an error that says which one to change (PCS0555).
* **An instance `[OnChanged, Local]` method** is ordinary C# on the node that shows the entity. It can use Godot's nodes and plain C#.
* **A static `[OnChanged, Local]` method** has no object, so it can't use Godot's nodes or plain C# (PCS0510). It can only change `[Local]` static fields, as above. For a sound, a HUD or a log, read the static field in a `[View]` method or `_Process`.
{% endtab %}
{% endtabs %}

## Next

* [Events](../events.md): tell other objects that something happened.
* [State machines](../../world/state-machines.md): react when a state changes.
