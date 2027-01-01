---
description: Open the console in your game, look around the match, and write cheats that your released game leaves out.
---

# Cheats and developer tools

While you develop, your game has a console. Use it to look around the match, or to call commands of your own, such as one that gives you ammo. Your released game has neither.

## Open the console

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Press Play, then the **backquote** key (**~** on a US keyboard). Type `help` to see every command, and **Esc** to go back to the game.

**Tab** completes what you type, and **Up** brings back an earlier line.

| Type | What you see |
|---|---|
| `entities` | Every object in the match, and which ones you own |
| `inspect 0` | The fields of the object in row 0 |
| `network` | Your player number, your ping and the latest ticks |
| `hash` | The tick, and a number that is the same for every player with the same world |
| `calc (10 + 5) * 2` | `30` |
{% endtab %}
{% tab title="Unreal" %}
Cheetah's commands are in Unreal's own console. Press Play, open it with the **backquote** key (**~** on a US keyboard), and type `cheetah help` to see every command.

**Tab** completes what you type, and **Up** brings back an earlier line.

| Type | What you see |
|---|---|
| `cheetah.entities` | Every object in the match, and which ones you own |
| `cheetah.inspect 0` | The fields of the object in row 0 |
| `cheetah.network` | Your player number, your ping and the latest ticks |
| `cheetah.hash` | The tick, and a number that is the same for every player with the same world |
| `cheetah.calc (10 + 5) * 2` | `30` |
{% endtab %}
{% endtabs %}

## Write a cheat

{% tabs %}
{% tab title="Unity" %}
Add `[Dev]` to a [command](commands.md):

```csharp
public class Gun : SimulatedIdentity
{
    public int ammo = 6;

    [Dev, Command, WithOwnership]
    public void GiveAmmo(int amount) => ammo += amount;
}
```

Type `GiveAmmo 30` in the console to give your gun 30 rounds.
{% endtab %}
{% tab title="Godot" %}
Add `@dev` to a [command](commands.md):

{% code title="gun.gd" %}
```gdscript
class_name Gun
extends SimulatedIdentity

var ammo := 6


#@command @with_ownership @dev
func give_ammo(amount: int) -> void:
	ammo += amount
```
{% endcode %}

Type `give_ammo 30` in the console to give your gun 30 rounds.
{% endtab %}
{% tab title="Godot C#" %}
Add `[Dev]` to a [command](commands.md):

{% code title="Gun.cs" %}
```csharp
public partial class Gun : SimulatedIdentity
{
    public int Ammo = 6;

    [Dev, Command, WithOwnership]
    public void GiveAmmo(int amount) => Ammo += amount;
}
```
{% endcode %}

Type `GiveAmmo 30` in the console to give your gun 30 rounds.
{% endtab %}
{% tab title="Three.js" %}
Add `@dev` to a [command](commands.md):

{% code title="gun.ts" %}
```ts
import { command, dev, Simulated, withOwnership, type i32 } from "@purrnet/cheetah";

export class Gun extends Simulated {
    ammo: i32 = 6;

    @dev @command @withOwnership giveAmmo(amount: i32) {
        this.ammo += amount;
    }
}
```
{% endcode %}

Type `giveAmmo 30` in the console to give your gun 30 rounds.
{% endtab %}
{% tab title="Unreal" %}
Add `Dev` to a [command](commands.md):

{% code title="Gun.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Gun.generated.h"

UCLASS()
class AGun : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Ammo = 6;

	COMMAND(WithOwnership, Dev) void GiveAmmo(int32 Amount) { Ammo += Amount; }
};
```
{% endcode %}

Type `cheetah.GiveAmmo 30` in the console to give your gun 30 rounds.

In a Blueprint, tick **Dev** in the Details of the **Match Command** node.
{% endtab %}
{% endtabs %}

It's a real command, as if a button had sent it. The match runs it on a tick, and only the gun's owner can use it.

## Write a tool that only you see

A camera or a debug overlay isn't part of the match. Add **Local**, and the console calls the method on your computer only:

{% tabs %}
{% tab title="Unity" %}
{% code title="CameraTools.cs" %}
```csharp
public class CameraTools : MonoBehaviour
{
    [Dev, Command, Local]
    void SetFov(float degrees) => Camera.main.fieldOfView = degrees;
}
```
{% endcode %}

Put it on one object in your scene, and type `SetFov 75`.
{% endtab %}
{% tab title="Godot" %}
{% code title="camera_tools.gd" %}
```gdscript
extends Camera3D


func _ready() -> void:
	Simulated.command(zoom).dev().local()


func zoom(degrees: float) -> void:
	fov = degrees
```
{% endcode %}

Attach it to your camera, and type `zoom 75`.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="CameraTools.cs" %}
```csharp
public partial class CameraTools : Godot.Camera3D
{
    [Dev, Command, Local]
    void Zoom(float degrees) => Fov = degrees;
}
```
{% endcode %}

Attach it to your camera, and type `Zoom 75`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="camera-tools.ts" %}
```ts
import { command, dev, local } from "@purrnet/cheetah";
import type { PerspectiveCamera } from "three";

export class CameraTools {
    constructor(private camera: PerspectiveCamera) {}

    @dev @command @local setFov(degrees: number) {
        this.camera.fov = degrees;
        this.camera.updateProjectionMatrix();
    }
}
```
{% endcode %}

Create one with `new CameraTools(camera)` and keep it. Then type `setFov 75`.
{% endtab %}
{% tab title="Unreal" %}
{% code title="CameraTools.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Camera/PlayerCameraManager.h"
#include "GameFramework/Actor.h"
#include "Kismet/GameplayStatics.h"
#include "Simulated.h"
#include "CameraTools.generated.h"

UCLASS()
class ACameraTools : public AActor
{
	GENERATED_BODY()

public:
	COMMAND(Dev, Local) UFUNCTION() void SetFov(float Degrees)
	{
		UGameplayStatics::GetPlayerCameraManager(this, 0)->SetFOV(Degrees);
	}
};
```
{% endcode %}

Put one in your level, and type `cheetah.SetFov 75`.

In a Blueprint, put a **Match Command** node after a Custom Event that isn't replicated. Tick **Dev** and **Local** in its Details.
{% endtab %}
{% endtabs %}

Keep one such object in the scene. If the method is static, it needs none.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Return a string to show an answer in the console.
{% endtab %}
{% endtabs %}

## Put a command on a key

{% tabs %}
{% tab title="Unity / Godot C#" %}
`bind F6 GiveAmmo 30` puts that line on **F6**. `binds` lists your keys, and `unbind F6` frees one.
{% endtab %}
{% tab title="Godot" %}
`bind F6 give_ammo 30` puts that line on **F6**. `binds` lists your keys, and `unbind F6` frees one.
{% endtab %}
{% tab title="Three.js" %}
`bind F6 giveAmmo 30` puts that line on **F6**. `binds` lists your keys, and `unbind F6` frees one.
{% endtab %}
{% tab title="Unreal" %}
`cheetah.bind F6 GiveAmmo 30` puts that line on **F6**. `cheetah.binds` lists your keys, and `cheetah.unbind F6` frees one.
{% endtab %}
{% endtabs %}

You can use **F1** to **F12**, with the console closed. Your keys stay after a restart, on your computer only.

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **You have the console in the editor and in a development build.** See [how to make one](developer-tools/details.md#make-a-development-build).
* **The editor can't join a normal build once your game has a cheat.** They don't run the same match any more. Test the editor against a development build.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **You have the console in the editor and in a debug export.** A release export leaves it out, with your cheats.
{% endtab %}
{% tab title="Three.js" %}
* **You have the console on the pages of `npm run dev`.** `vite build` leaves it out, with your cheats. To test a built page with them, set `purr({ mode: "debug" })` for that build.
{% endtab %}
{% tab title="Unreal" %}
* **You have the commands when you play in the editor.** A packaged game leaves them out, with your cheats, also in a Development build.
{% endtab %}
{% endtabs %}
* **Every player and the server need the same kind of build** once your game has a cheat.

## Next

* [More about the console](developer-tools/details.md): values you can type, two guns, and development-only scripts.
* [Commands](commands.md): send a single request to the match.
* [Change the game while you play](../testing/while-you-play.md): edit objects and values while the match runs.
