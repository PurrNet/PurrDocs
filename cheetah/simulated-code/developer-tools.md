---
description: Open the in-game console, add your own cheat commands, and keep them out of release builds.
---

# Cheats and developer tools

Development builds of your game have a console. Use it to look at the match while it runs, and to call your own commands, such as one that gives you ammo. Release builds leave out the console and your cheats.

## Open the console

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
While you play a development build, press the **backquote** key, the one with **~** on a US keyboard. Type `help` and press **Enter** to see the commands in your game. The match keeps running while you type.

| Key | Action |
|---|---|
| **Tab** / **Shift+Tab** | Cycle forward or back through matches at the caret. Later arguments stay in place. |
| **Up** / **Down** | Browse successful commands. Go past the newest one to get your draft back. |
| **Enter** | Run the line. If it fails, the line stays in the field so you can correct it. |
| **Ctrl+L** | Clear the output and keep the history. |
| **Esc** | Return to the game. |
{% endtab %}
{% tab title="Unreal" %}
Cheetah's commands are in Unreal's own console, with its history, focus and completion. Open it as usual in Play, and start each line with `cheetah`:

* `cheetah help` lists the commands in your game.
* `cheetah <line>` runs any line of this page, such as `cheetah hash` or `cheetah inspect 0`.
* `cheetah.<command>` also works, and Unreal's completion finds it: `cheetah.GiveAmmo 30`.

The answers show in the console. The commands appear once a match is running, and go when it stops. See [The console and dev commands](../unreal/console.md).
{% endtab %}
{% endtabs %}

## Look at the match

These commands are built in:

| Type | What you get |
|---|---|
| `help inspect` | How to call one command |
| `calc (10 + 5) * 2` | A live preview of the result, `30` |
| `entities` | The current rows, stable IDs, components, and which entities you own |
| `inspect 0` | The fields of the entity in row 0. You can also use its `@` ID. |
| `network` | Your player number, ping, verified and predicted ticks, and resync count |
| `hash` | The current tick and world hash |

## Add your own command

Mark a [command](commands.md) for development, and the console has it. This one gives the owner of a gun more ammo. The *owner* is the player whose input moves an object.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Gun : SimulatedIdentity
{
    public int ammo = 6;

    // The server of a normal build doesn't know this command. In a development one, only the gun's owner may send it
    [Dev, Command, WithOwnership]
    public void GiveAmmo(int amount) => ammo += amount;

    [Dev, View]
    void DrawAmmo() => Debug.DrawRay(transform.position, Vector3.up * ammo, Color.yellow);
}
```

`[Dev]` is what keeps a method out of release builds. It works on a `[View]` method too, as `DrawAmmo` shows.

Type `GiveAmmo 5*6` to give yourself 30 rounds.
{% endtab %}

{% tab title="Godot" %}
{% code title="gun.gd" %}
```gdscript
class_name Gun
extends SimulatedIdentity

var ammo := 6


func _ready() -> void:
	Simulated.command(give_ammo).with_ownership().dev()


func give_ammo(amount: int) -> void:
	ammo += amount
```
{% endcode %}

Type `give_ammo 5*6` to give yourself 30 rounds.
{% endtab %}

{% tab title="Godot C#" %}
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

Type `GiveAmmo 5*6` to give yourself 30 rounds.
{% endtab %}

{% tab title="Three.js" %}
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

Type `giveAmmo 5*6` to give yourself 30 rounds.
{% endtab %}

{% tab title="Unreal" %}
Add `Dev` to the command's mark:

```cpp
COMMAND(WithOwnership, Dev) void GiveAmmo(int32 Amount);
```

In a Blueprint, tick **Dev** in the Details of the **Match Command** node after the Custom Event. See [Blueprints](../unreal/blueprints.md).

Type `cheetah.GiveAmmo 5*6` to give yourself 30 rounds.
{% endtab %}
{% endtabs %}

It works like a command sent by a button. The game fills in the sender, checks the ownership, and runs it on a tick of the match.

## Put a command on a key

`bind` saves a line on a function key, **F1** to **F12**. Close the console and press the key to run it.

{% tabs %}
{% tab title="Unity / Godot C#" %}
* `bind F6 GiveAmmo 30` puts that command on F6. It replaces what F6 did before.
* `binds` lists your shortcuts.
* `unbind F6` removes one.
{% endtab %}
{% tab title="Godot" %}
* `bind F6 give_ammo 30` puts that command on F6. It replaces what F6 did before.
* `binds` lists your shortcuts.
* `unbind F6` removes one.
{% endtab %}
{% tab title="Three.js" %}
* `bind F6 giveAmmo 30` puts that command on F6. It replaces what F6 did before.
* `binds` lists your shortcuts.
* `unbind F6` removes one.
{% endtab %}
{% tab title="Unreal" %}
* `cheetah.bind F6 GiveAmmo 30` puts that command on F6. It replaces what F6 did before.
* `cheetah binds` lists your shortcuts.
* `cheetah unbind F6` removes one.

Press the key with no **Shift**, **Ctrl**, **Alt** or **Cmd** held. The screen shows what it did for a moment. While a key is bound, the match doesn't see it as the player's input.

The shortcuts are saved in `Saved/CheetahConsole.txt` in your project's folder.
{% endtab %}
{% endtabs %}

The line can be a built-in command too, such as `network`. Shortcuts are saved on this machine for this game, and stay after a restart. The command history lasts only for this play session.

If the key does nothing, the editor, the browser or the operating system may use it. Choose another.

## Run a command only on this machine

Some tools affect only you, such as a camera or a debug overlay. Mark those **Dev + Command + Local**. The console then calls the method at once and sends nothing to the server. Replays never call it.

Don't change gameplay in a local command. Use a match command for that.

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

Attach `CameraTools` to one active object and tag your camera **MainCamera**. Try `SetFov 30*2` or `bind F7 SetFov 75`. A static method works without a scene object.
{% endtab %}

{% tab title="Godot" %}
{% code title="camera_tools.gd" %}
```gdscript
extends Camera3D

func _ready() -> void:
	Simulated.command(set_fov).dev().local()

func set_fov(degrees: float) -> void:
	fov = degrees
```
{% endcode %}

Attach this script to the camera. Try `set_fov 30*2` or `bind F7 set_fov 75`.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="CameraTools.cs" %}
```csharp
public partial class CameraTools : Godot.Camera3D
{
    [Dev, Command, Local]
    void SetFov(float degrees) => Fov = degrees;
}
```
{% endcode %}

Attach `CameraTools` to the camera. Try `SetFov 30*2` or `bind F7 SetFov 75`. A static method works without a scene object.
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

Create and keep one `new CameraTools(camera)` on the page. Try `setFov 30*2` or `bind F7 setFov 75`. A static method works without an instance.
{% endtab %}

{% tab title="Unreal" %}
Mark the method `COMMAND(Dev, Local)` and `UFUNCTION()`, and write it in ordinary C++. It can be on any class, simulated or not:

```cpp
COMMAND(Dev, Local) UFUNCTION() void SetFov(float Value);
```

A static one needs no object in the world:

```cpp
UCLASS()
class ALocalHud : public AActor
{
	GENERATED_BODY()
public:
	COMMAND(Dev, Local) UFUNCTION() static void SetLabel(const FString& Text, bool bOn);
	static FString LastLabel;
};
```

Try `cheetah.SetFov 30*2`, `cheetah.SetLabel "ready now" true` or `cheetah.bind F7 SetFov 75`.

In a Blueprint, put a **Match Command** node right after a Custom Event that isn't replicated. Tick **Dev** and **Local** in its Details. Leave **With Ownership** off and **Sender** disconnected. The node's output then says **On this machine**.
{% endtab %}
{% endtabs %}

A command that isn't static needs exactly one live object of its class. If several objects have the command, put it on one controller that chooses the object. `help` marks local commands with `[local]`.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
The method can return a string, to show a reply in the console.
{% endtab %}
{% tab title="Unreal" %}
The console says `No live receiver for` the command when there is no such object, and `Several live receivers` when there is more than one. Make the method static, or keep one object.

A local command takes numbers, `bool`, `FString`, vectors, rotations and enums, by value or `const` reference. It returns nothing, so it can't show a reply in the console.

It also has no sender and no ownership. These give an error that says which mark to write:

* `COMMAND(Local)` without `Dev`
* `COMMAND(Dev, Local, WithOwnership)`
* a local command without `UFUNCTION()`
* one that takes an `FPlayerID`
{% endtab %}
{% endtabs %}

## Which builds have the console

{% tabs %}
{% tab title="Unity" %}
Play in the editor, and players built with **Development Build** ticked. A normal player leaves out the console and the simulated dev commands.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Play in the editor, and debug exports. Release exports leave out the console and the simulated dev commands.
{% endtab %}

{% tab title="Three.js" %}
Vite's dev server has the console. By default, `vite build` makes a distribution build, which leaves out the console and the simulated `@dev` commands. To [test a built page](../testing/setting-up.md#2-build-and-serve-it) with them, set `mode: "debug"` in the Cheetah plugin options for that build.
{% endtab %}

{% tab title="Unreal" %}
Play in the editor, and any build that isn't Shipping. A Shipping build has no `cheetah` console commands and no shortcuts.
{% endtab %}
{% endtabs %}

If your game has simulated dev commands, run the server and the players with the same dev setting.

A development dedicated server reads some commands from standard input: `help`, `calc`, `matches`, `network`, `inspect <match>` and `hash <match>`. They only read the matches. Send player commands from a connected game.

{% tabs %}
{% tab title="Unity" %}
### Which builds have `[Dev]` code

| Where | Has `[Dev]` code |
|---|---|
| Play in the editor | Yes |
| A player with **Development Build** ticked | Yes |
| A player without it | No |
| A dedicated server built for **Editor Play and Development Builds** | Yes |
| A dedicated server built for **Built players (release)** | No |

{% hint style="warning" %}
Once your game has simulated `[Dev]` code, the editor can't join a normal build, because they no longer run the same game. The player that can't join is told so. To test against the editor, tick **Development Build**.
{% endhint %}

## Make a whole script for development

`[Dev]` also works on a class. This debug menu calls the same command as the console:

```csharp
// A whole script: your own debug menu
[Dev]
public class CheatMenu : MonoBehaviour
{
    public Gun gun;

    void OnGUI()
    {
        if (GUILayout.Button("Give ammo")) gun.GiveAmmo(30);
    }
}
```

`[Dev]` goes on a method, a class, a struct or an enum, but not on a field. Put a development-only field in a `[Dev]` script on the same object.

{% hint style="danger" %}
Don't put a secret in a `[Dev]` field. Field values stay in a normal build.
{% endhint %}

This is what stays in a normal build:

* An object with a `[Dev]` script keeps the script and its other components. The script does nothing.
* The names of `[Dev]` classes and methods stay, and so do their fields and the values you gave them. Their code is gone, with any text inside it.
{% endtab %}
{% endtabs %}

## Details

### Choose which object gets the command

If you own two guns, press **Space** after the amount, then **Tab** to go through their `@` IDs. Press **Enter** when the right one is in the field.

* Use the `@` ID, not the row number. A row number can change as entities come and go, but the ID stays with that gun.
* In a shortcut, a saved `@` ID may not exist in a new match. Leave it out to use the one gun you own at the time.
* If two commands have the same name, use the full name that `help` shows.

### Enter arguments

Write each argument in order:

* **Text with spaces**: use quotes, `"red team"`.
* **Boolean**: `true` or `false`.
* **Enum**: the name of a member.
* **Vector**: use commas, `1,2,3`.
* **Number**: you can calculate with `+`, `-`, `*`, `/` and parentheses, also in each part of a vector. If the expression has spaces, put parentheses around it: `(10 + 5)`. An integer argument needs a whole number as the result.

If a calculation fails, nothing is sent. The hint below the field shows the current argument's name and type. **Tab** offers matching enum values and booleans.

{% tabs %}
{% tab title="Unity" %}
## If you get an error

`PCS0599` means that code in every build uses `[Dev]` code, which a release build doesn't have:

```
`GiveAmmo` is [Dev], so `OnGUI` can't use it: a release build doesn't have it. Mark `OnGUI` [Dev] too, or put the line in `#if UNITY_EDITOR || DEVELOPMENT_BUILD`.
```

Mark the code that uses it `[Dev]` too. In plain C#, you can also use Unity's own check:

```csharp
#if UNITY_EDITOR || DEVELOPMENT_BUILD
        gun.GiveAmmo(30);
#endif
```

A UnityEvent that simulated code raises gives the same error if you connect it to a `[Dev]` method.
{% endtab %}
{% endtabs %}

## Next

* [Commands](commands.md): how commands and ownership checks work.
* [Test your game](../testing/README.md): check a match with automated tests.
