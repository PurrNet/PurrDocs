---
description: Use the in-game developer console, add your own cheat commands, and keep development-only code out of release builds.
---

# Cheats and developer tools

Development builds of a Cheetah game come with a console. You can use it to look around the match while it runs, and to call commands of your own, such as giving yourself ammo or changing the camera's field of view. Commands you mark for development show up in the console automatically, and they're left out of release builds.

## Opening the console

Press the **backquote** key (the one with **~** on a US keyboard) while playing a development build. Type `help` and press **Enter** to see the commands in this game. The match keeps running while you type.

| Key | Action |
|---|---|
| **Tab** / **Shift+Tab** | Cycle forward or back through matches at the caret. Later arguments stay in place. |
| **Up** / **Down** | Browse successful commands. Go past the newest one to get your draft back. |
| **Enter** | Run the line. If it fails, the line stays in the field so you can correct it. |
| **Ctrl+L** | Clear the output and keep the history. |
| **Esc** | Return to the game. |

{% tabs %}
{% tab title="Unreal" %}
In Unreal, Cheetah has no console of its own: its commands are in Unreal's console, which keeps Unreal's history, focus and completion. Open it as usual in Play, and start each line with `cheetah`:

* `cheetah help` lists the commands in this game.
* `cheetah <line>` runs any line of this page, such as `cheetah hash` or `cheetah inspect 0`.
* Each command also has a name of its own, `cheetah.<command>`, which Unreal's completion finds: `cheetah.GiveAmmo 30`.

The answers show in the console. The commands appear once a match is running, and go when it stops. [The console and dev commands](../unreal/console.md) has the details for Unreal.
{% endtab %}
{% endtabs %}

## Looking around

These built-in commands show you what's going on:

| Type | What you get |
|---|---|
| `help inspect` | How to call one command |
| `calc (10 + 5) * 2` | A live preview of the result, `30` |
| `entities` | The current rows, stable IDs, components, and which entities you own |
| `inspect 0` | The fields of the entity in row 0. You can also use its `@` ID. |
| `network` | Your player number, ping, verified and predicted ticks, and resync count |
| `hash` | The current tick and world hash |

## Adding a command

Mark a [command](commands.md) for development and it appears in `help` automatically. This one gives the owner of a gun more ammo:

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
{% endtab %}

{% tab title="Unreal" %}
Add `Dev` to the command's mark:

```cpp
COMMAND(WithOwnership, Dev) void GiveAmmo(int32 Amount);
```

In a Blueprint, tick **Dev** in the Details of the **Match Command** node after the Custom Event ([Blueprints](../unreal/blueprints.md)).
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
Type `GiveAmmo 5*6` to give yourself 30 rounds. To put that on a key, enter `bind F6 GiveAmmo 30`.
{% endtab %}

{% tab title="Godot" %}
Type `give_ammo 5*6` to give yourself 30 rounds. To put that on a key, enter `bind F6 give_ammo 30`.
{% endtab %}

{% tab title="Three.js" %}
Type `giveAmmo 5*6` to give yourself 30 rounds. To put that on a key, enter `bind F6 giveAmmo 30`.
{% endtab %}

{% tab title="Unreal" %}
Type `cheetah.GiveAmmo 5*6` to give yourself 30 rounds. To put that on a key, enter `cheetah.bind F6 GiveAmmo 30`.
{% endtab %}
{% endtabs %}

The command is a real match command. The game supplies the sender, and the command goes through the same ownership checks and runs on a match tick, just like a command sent by a button.

### Choosing the object

If you own two guns, press **Space** after the amount, then **Tab** to cycle through their `@` IDs. Press **Enter** when the right one is in the field. Prefer the `@` ID over a row number: a row number can change as entities come and go, but the ID stays with that gun.

If two commands share a name, use the full name printed by `help`.

### Entering arguments

Supply each argument in order:

- Quote text that has spaces: `"red team"`.
- Use `true` or `false` for a boolean.
- Use a member name for an enum.
- Use commas for a vector: `1,2,3`.

The hint below the field shows the current argument's name and type, and **Tab** offers matching enum values and booleans.

Numbers, and each component of a vector, accept `+`, `-`, `*`, `/` and parentheses. Group an expression that contains spaces in parentheses, as in `(10 + 5)`. An integer argument needs a whole-number result. If a calculation fails, nothing is sent.

## Running a command on this machine only

Some tools only affect this player: a camera, a HUD, a debug overlay. Mark those **Dev + Command + Local**. The console calls the method immediately. It needs no sender, ownership or entity ID, it sends nothing to the server, and replays never call it. Keep changes to gameplay in a match command.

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

A local command takes numbers, `bool`, `FString`, vectors, rotations and enums, by value or `const` reference. It has no sender and no ownership: `COMMAND(Local)` without `Dev`, `COMMAND(Dev, Local, WithOwnership)`, one without `UFUNCTION()` and one that takes an `FPlayerID` are refused, with the mark to write. It returns nothing: unlike the other engines, it can't show a reply in the console.

In a Blueprint, put a **Match Command** node right after a Custom Event that isn't replicated, and tick **Dev** and **Local** in its Details. Leave **With Ownership** off and **Sender** disconnected. The node's output then says **On this machine**.

If there is no live object of the class in the world, the console says `No live receiver for` the command. If there are several, it says `Several live receivers`: make the method static, or keep one object.
{% endtab %}
{% endtabs %}

Local commands are marked `[local]` in `help`. An instance command needs exactly one live receiver, so if several objects share the same command, put it on a single controller that chooses the object. A method can return a string to show a reply in the console.

## Saving a shortcut

`bind` saves a line on a function key. Close the console and press **F6** to run the saved line. You can use any key from **F1** through **F12**. Some keys may already be taken by the editor, the browser or the operating system: choose another if the game doesn't receive it.

- `binds` lists your shortcuts.
- `bind F6 network` replaces the previous F6 shortcut, and shows connection details when pressed.
- `unbind F6` removes it.

Shortcuts are saved locally for this game and survive a restart. They only run on a keypress, and match commands still check ownership. A saved `@` ID may no longer exist in a new match: leave the ID out if you want to use whichever single gun you own at the time. Command history only lasts for this play session.

{% tabs %}
{% tab title="Unreal" %}
Write these with `cheetah.` in front: `cheetah.bind F6 SetFov 75`, `cheetah binds`, `cheetah unbind F6`. The shortcuts are saved in `Saved/CheetahConsole.txt` in your project's folder. A shortcut runs when you press its key with no **Shift**, **Ctrl**, **Alt** or **Cmd** held, and shows what it did on the screen for a moment.

A function key you bind is the console's from then on: the match no longer sees it as the player's input. Unbind it to give it back.
{% endtab %}
{% endtabs %}

## Which builds have the console

{% tabs %}
{% tab title="Unity" %}
Play in the editor, or tick **Development Build**. A normal player leaves out the console and the simulated dev commands.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Use Play in the editor or a debug export. Release exports leave out the console and the simulated dev commands.
{% endtab %}

{% tab title="Three.js" %}
Vite's dev server enables the console. By default, `vite build` creates a distribution build that leaves out the console and simulated `@dev` commands. To [test a built page](../testing/setting-up.md#2-build-and-serve-it) with those commands, set `mode: "debug"` in the Cheetah plugin options for that build.
{% endtab %}

{% tab title="Unreal" %}
Play in the editor, or any build that isn't Shipping. A Shipping build has no `cheetah` console commands and no shortcuts.
{% endtab %}
{% endtabs %}

When the game has simulated dev commands, run the server and the players with the same dev setting.

A development dedicated server also accepts `help`, `calc`, `matches`, `network`, `inspect <match>` and `hash <match>` on standard input. These only read the matches. Send player commands from a connected game.

{% tabs %}
{% tab title="Unity" %}
## Debug views and scripts

You can also mark a whole test script `[Dev]`. This menu uses the same command as the console:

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

`[Dev]` goes on a method, a class, a struct or an enum. Fields can't have it: put a development-only field in a `[Dev]` script on the same object.

## Which builds have dev code

| Where | Has `[Dev]` code |
|---|---|
| Play in the editor | Yes |
| A player with **Development Build** ticked | Yes |
| A player without it | No |
| A dedicated server built for **Editor Play and Development Builds** | Yes |
| A dedicated server built for **Built players (release)** | No |

{% hint style="warning" %}
Once your game has simulated `[Dev]` code, the editor can't join a normal build, because they no longer run the same game. The player that can't join is told so. To test against the editor, tick **Development Build**. A game with no simulated `[Dev]` code isn't affected.
{% endhint %}

## Using dev code from other code

Code that every build has can't use `[Dev]` code. You get an error in the editor (`PCS0599`), rather than a broken build later:

```
`GiveAmmo` is [Dev], so `OnGUI` can't use it: a release build doesn't have it. Mark `OnGUI` [Dev] too, or put the line in `#if UNITY_EDITOR || DEVELOPMENT_BUILD`.
```

Mark the code that uses it `[Dev]` too. In plain C#, you can also use Unity's own check:

```csharp
#if UNITY_EDITOR || DEVELOPMENT_BUILD
        gun.GiveAmmo(30);
#endif
```

Don't connect a UnityEvent that simulated code raises to a `[Dev]` method: that's the same error.

## What stays in a normal build

- An object with a `[Dev]` script on it stays in the scene, with its other components. The script does nothing.
- The names of `[Dev]` classes and methods stay in your C# files, and so do their fields and the values you gave them. Their code, and any text inside it, is gone.

{% hint style="danger" %}
Don't put a secret in a `[Dev]` field. Field values stay in a normal build.
{% endhint %}
{% endtab %}
{% endtabs %}

## Next

- [Commands and ownership](commands.md): how commands and ownership checks work.
- [Testing your game](../testing/README.md): checking a match while it runs.
