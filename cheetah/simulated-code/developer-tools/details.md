---
description: What you can type as a value, how to choose one of two objects, which builds have your cheats, and how to keep whole scripts out of a release.
---

# More about the console

[Cheats and developer tools](../developer-tools.md) shows how to open the console and write a cheat.

## Type a value

| For | Type |
|---|---|
| Text with spaces | `"red team"` |
| A yes or no | `true` or `false` |
| An enum | The name of a member |
| A vector | `1,2,3` |
| A number | `30`, or a sum such as `5*6` or `(10 + 5)`. Put it in parentheses if it has spaces |

If a value is wrong, nothing is sent, and the console says why.

## Choose one of two objects

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
Do you own two guns? Type a space after the last value, and press **Tab** to go through them. Each has an ID that starts with `@`.
{% endtab %}
{% tab title="Unreal" %}
Do you own two guns? Add the ID of the one you mean after the last value. `cheetah.entities` lists them, and each starts with `@`.
{% endtab %}
{% endtabs %}

An ID is only for this match, so leave it out when you [put a command on a key](../developer-tools.md#put-a-command-on-a-key).

If two commands have the same name, use the full name that `help` shows.

{% tabs %}
{% tab title="Unity" %}
## Make a development build

* **Unity 6 and older**: tick **Development Build** in the build window.
* **Unity 7**: set **Managed Code Variant** to **Debug** in **Project Settings > Player**. Set it back to **Release** before you ship.

A dedicated server has your cheats if you build it for **Editor Play and Development Builds**.

On Unity 7, the console also needs the built-in module **UIElements Controls**. Turn it on in the Package Manager if there's no console.

## Keep a whole script out of a release

`[Dev]` works on a class too, such as a debug menu:

```csharp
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

You can put it on a method, a class, a struct or an enum. For a field, make a `[Dev]` script and put the field there.

{% hint style="danger" %}
Don't put a secret in a `[Dev]` script. A normal build leaves out the code, but keeps the names and the values of the fields.
{% endhint %}

## Fix `PCS0599`

Ordinary code can't use `[Dev]` code, because a release doesn't have it. Mark that code `[Dev]` too, or put the line in `#if DEBUG`:

```csharp
#if DEBUG
        gun.GiveAmmo(30);
#endif
```

You get the same error for a UnityEvent that calls a `[Dev]` method, when simulated code invokes it.
{% endtab %}
{% tab title="Unreal" %}
## Know what a local command can take

A command with `Dev` and `Local` takes numbers, `bool`, `FString`, vectors, rotations and enums. It needs `UFUNCTION()`, and returns nothing. Show what it did with `UE_LOG`, or with a message on the screen.

| The console says | What to do |
|---|---|
| `No live receiver for` your command | Put one object of its class in the level |
| `Several live receivers` | Keep only one, or make the method `static` |

## Keys

* A key works only without **Shift**, **Ctrl**, **Alt** and **Cmd**.
* The match doesn't see a key that you bound. Free it to use it in your game again.
* Your keys are in `Saved/CheetahConsole.txt`, in your project's folder.
{% endtab %}
{% endtabs %}

## Ask a dedicated server

A development server reads these from its terminal: `help`, `matches`, `network`, `inspect <match>`, `hash <match>` and `calc`. They only look. To change a match, send a command from a game that has joined it.

{% tabs %}
{% tab title="Unreal" %}
A server has your cheats if you build it **For Play in the Editor**.
{% endtab %}
{% endtabs %}

## Next

* [Cheats and developer tools](../developer-tools.md): run Dev commands while you play.
* [Commands](../commands.md): send a single request to the match.
