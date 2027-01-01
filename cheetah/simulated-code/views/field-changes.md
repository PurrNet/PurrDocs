---
description: Play a sound or change the match when a field of a simulated object gets a new value.
---

# When a field changes

You can run a method each time a simulated field gets a new value. You don't have to remember the old value yourself.

## Play a sound when a field changes

This door plays a sound on each player's screen when it opens:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Door : SimulatedIdentity
{
    public bool open;
    public AudioSource creak;

    [OnChanged(nameof(open)), Local]
    void PlayCreak(bool nowOpen)
    {
        if (nowOpen) creak.Play();
    }
}
```

Any simulated code can set `open`. `Local` runs the method on this machine only, so it can use Unity's objects.
{% endtab %}
{% tab title="Godot" %}
{% code title="door.gd" %}
```gdscript
class_name Door
extends SimulatedIdentity

var open := false


#@on_changed(open) @local
func _play_creak(now_open: bool) -> void:
	if now_open:
		($Creak as AudioStreamPlayer3D).play()
```
{% endcode %}

Any simulated code can set `open`. `@local` runs the function on this machine only, so it can use Godot's nodes.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Door.cs" %}
```csharp
public partial class Door : SimulatedIdentity
{
    public bool Open;
    [Export] public AudioStreamPlayer3D Creak;

    [OnChanged(nameof(Open)), Local]
    void PlayCreak(bool nowOpen)
    {
        if (nowOpen) Creak.Play();
    }
}
```
{% endcode %}

Any simulated code can set `Open`. `Local` runs the method on this machine only, so it can use Godot's nodes.
{% endtab %}
{% tab title="Three.js" %}
{% code title="door.ts" %}
```ts
import { local, onChanged, Simulated } from "@purrnet/cheetah";
import { creak } from "./ui.js";

export class Door extends Simulated {
    open = false;

    @onChanged("open") @local
    playCreak(nowOpen: boolean) {
        if (nowOpen) creak.play();
    }
}
```
{% endcode %}

Any simulated code can set `open`. `@local` runs the method on this page only, so it can use the page. `creak` is a sound of your page.
{% endtab %}
{% tab title="Unreal" %}
{% code title="Door.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "Door.generated.h"

UCLASS()
class ADoor : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() bool bOpen = false;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Creak;

	ON_CHANGED(bOpen, Local) UFUNCTION() void PlayCreak(bool bWas, bool bNow)
	{
		if (!bNow) return;
		UGameplayStatics::PlaySoundAtLocation(this, Creak, GetActorLocation());
	}
};
```
{% endcode %}

Any simulated code can set `bOpen`. `Local` runs the method on this machine only, so it can use everything Unreal has.

In a Blueprint, use the event **On Open Changed (Local)**. There is one for each variable.
{% endtab %}
{% endtabs %}

## Choose when it runs

{% tabs %}
{% tab title="Unity" %}
| Write | It runs |
|---|---|
| `[OnChanged(nameof(open)), Local]` | On this machine, instantly |
| `[OnChanged(nameof(open)), Local, Verified]` | On this machine, when the server has confirmed the change |
| `[OnChanged(nameof(open))]` | In the match, so it can change other fields |
{% endtab %}
{% tab title="Godot" %}
| Write | It runs |
|---|---|
| `#@on_changed(open) @local` | On this machine, instantly |
| `#@on_changed(open) @local @verified` | On this machine, when the server has confirmed the change |
| `#@on_changed(open)` | In the match, so it can change other fields |
{% endtab %}
{% tab title="Godot C#" %}
| Write | It runs |
|---|---|
| `[OnChanged(nameof(Open)), Local]` | On this machine, instantly |
| `[OnChanged(nameof(Open)), Local, Verified]` | On this machine, when the server has confirmed the change |
| `[OnChanged(nameof(Open))]` | In the match, so it can change other fields |
{% endtab %}
{% tab title="Three.js" %}
| Write | It runs |
|---|---|
| `@onChanged("open") @local` | On this machine, instantly |
| `@onChanged("open") @local @verified` | On this machine, when the server has confirmed the change |
| `@onChanged("open")` | In the match, so it can change other fields |
{% endtab %}
{% tab title="Unreal" %}
| Write | It runs |
|---|---|
| `ON_CHANGED(bOpen, Local) UFUNCTION()` | On this machine, instantly |
| `ON_CHANGED(bOpen, Local, Verified) UFUNCTION()` | On this machine, when the server has confirmed the change |
| `ON_CHANGED(bOpen)` | In the match, so it can change other fields |

In a Blueprint, **On Open Changed (Simulated)** runs in the match.
{% endtab %}
{% endtabs %}

## Good to know

* **It doesn't run when the object spawns.** The first value isn't a change.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
* **The method can take** nothing, the new value, or the old value and the new value.
* **It works for** numbers, bools, enums, vectors, rotations, colors, entities and plain structs.
{% endtab %}
{% tab title="Unreal" %}
* **The method can take** nothing, the old value, or the old value and the new value.
* **It works for** numbers, `bool`, enums, vectors, rotations, colors, an `FPlayerID`, a pointer to a simulated Actor, and a `USTRUCT` of those.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **For a static field,** make the method static too. With `Local`, it has no object, so it can only change `[Local]` static fields. For a sound or the UI, read the static field in a `[View]` method.
{% endtab %}
{% tab title="Godot C#" %}
* **For a static field,** make the method static too. With `Local`, it has no node, so it can only change `[Local]` static fields. For a sound or the UI, read the static field in a `[View]` method.
{% endtab %}
{% endtabs %}

* **To show a value all the time,** such as a health bar, use [a view](../views.md#update-the-ui-every-frame) instead. A player who joins late then sees it too.

## Next

* [Events](../events.md): tell other objects that something happened.
* [State machines](../../world/state-machines.md): run code when a state changes.
