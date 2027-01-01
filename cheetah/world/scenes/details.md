---
description: Show a menu over the match, load scenes for one player only, and see what a new match does to your scenes.
---

# More about scenes

Start with [Scenes in a match](../scenes.md). This page has the less common cases.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
This page is for the other engines. A Three.js game has no scenes made in an editor. It [spawns its objects in code](../../simulated-code/spawning.md).
{% endhint %}
{% endtab %}
{% tab title="Unity" %}
## Show a menu over the match

The game opens in the match's scene, with the menu loaded over it. Only this player sees the menu:

{% code title="Lobby.cs" %}
```csharp
using UnityEngine.SceneManagement;

public class Lobby : MonoBehaviour
{
    const string Menu = "Lobby";

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
    static void Show()
    {
        if (!SceneManager.GetSceneByName(Menu).isLoaded)
            SceneManager.LoadScene(Menu, LoadSceneMode.Additive);
    }

    public void Host()
    {
        Session.Open();
        Hide();
    }

    public void Join(string code)
    {
        Session.Join(code);
        Hide();
    }

    static void Hide() => SceneManager.UnloadSceneAsync(Menu);
}
```
{% endcode %}

1. Put the match's scene first in the **Scene List**, and the `Lobby` scene after it. The lobby has no simulated objects.
2. On the runner in the match's scene, set **Auto Start** to **Nothing**. If it shows **Start Server Flags** and **Start Client Flags** instead, set both to **None**.

Players who joined now wait in the match's scene. To start the round, [load the race's scene](../scene-loads.md) from a command.

## Load a scene for one player

* **Simulated code loads for everyone.** `SceneManager.LoadScene` in a `[Simulate]`, `[On<T>]` or `[Command]` method loads the scene on every machine at the same tick.
* **Other scripts load for this player only.** A menu's `LoadScene` during a match doesn't change the other players' scenes. If you load one of the match's scenes this way, the copy shows nothing of the match, and the Console warns you.

Keep a menu on a root GameObject without a `SimulatedIdentity`. Under a simulated object, it's hidden and destroyed with that object.

## When a new match starts

You leave a match and start or join another one. The scenes that both matches have stay loaded:

* **Your ordinary objects stay as they were.** A camera, a HUD or a menu script doesn't run `Awake` or `Start` again.
* **Simulated objects get the new match's values.** They are the same GameObjects.
* **What the old match spawned is destroyed.**

A scene that the new match doesn't have is unloaded, with its ordinary objects. Objects you kept with `DontDestroyOnLoad` stay.

To reset an ordinary script for each match, listen to [`Session.Connected`](../../multiplayer/where-a-match-is-played/session.md#events).

## Good to know

* **In the editor, the match starts with the scenes you have open.** The first scene of the **Scene List** isn't loaded, unless you have it open.
* **A Build Profile with its own Scene List** needs the same scenes in the same order. It can stop sooner, for a demo. Anything else is an error when you press Play, and stops the build.
* **You can leave out the `scene` argument.** Then load the level yourself on the next line: `Session.Join(code); SceneManager.LoadScene("Race");`. If the join fails, the player is in the level by then.
{% endtab %}
{% tab title="Godot" %}
## Which scenes are part of the match

* **The main scene**, and any scene that [simulated code changes to](../scene-loads.md).
* **A scene that simulated code instantiates**, with all its nodes. See [Spawning objects](../../simulated-code/spawning.md).

## Load a scene for one player

An ordinary script that changes the scene changes it for this player only. If you change to one of the match's scenes this way, the copy shows nothing of the match, and the Output warns you.

## Add fields to a simulated node

A `SimulatedComponent` child of a simulated node adds its fields to that node. It works in the main scene and in scenes that code instantiates.
{% endtab %}
{% tab title="Godot C#" %}
## Which scenes are part of the match

* **The main scene**, and any scene that [simulated code changes to](../scene-loads.md).
* **A scene that simulated code instantiates**, with all its nodes. See [Spawning objects](../../simulated-code/spawning.md).

## Load a scene for one player

An ordinary script that changes the scene changes it for this player only. If you change to one of the match's scenes this way, the copy shows nothing of the match, and the Output warns you.

## Add fields to a simulated node

A `SimulatedComponent` child of a simulated node adds its fields to that node. It works in the main scene and in scenes that code instantiates.
{% endtab %}
{% tab title="Unreal" %}
## Open a level for one player

A widget, a Player Controller or a Game Mode that opens a level opens it for this player only, and leaves the match. To move everyone, open the level in [simulated code](../scene-loads.md).

## Good to know

* **You can leave out the level's name.** Then open the level yourself on the next line: `Match()->Join(Code)`, then `OpenLevel`. If the join fails, the player is in the level by then. `Leave` cancels the join.
* **An Actor attached in the Outliner** starts the match attached.
* **Level Instances** can hold simulated Actors. A level that you place twice has two of each.
* **Simulated Actors in a World Partition are always loaded.** Their **Is Spatially Loaded** is off.
{% endtab %}
{% endtabs %}

## Next

* [Load, restart and change levels](../scene-loads.md): move everyone to the next level.
* [Put an object under another](../../simulated-code/spawning/parents.md): change an object's parent.
