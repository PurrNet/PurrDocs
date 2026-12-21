---
description: Why a host turns a joiner away, the sentence the joiner reads, and what to do about each one.
---

# When a join is refused

Two machines can only play one match when their builds of the game are the same simulation: the same simulated code,
scenes, settings and assets, built the same way. When they aren't, the host turns the joiner away, and the joiner reads
one sentence that names what differs and what to do about it.

Most of the time, this happens because you changed a script and pressed Play on one machine while the other still runs
the build you made before. Building again fixes it.

## Show the message

The game hears a refused join as a disconnect with the reason "wrong build", and the message is that sentence. A join
panel can show it:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class JoinPanel : MonoBehaviour
{
    public UnityEngine.UI.Text why;

    void OnEnable() => Session.Disconnected += Gone;
    void OnDisable() => Session.Disconnected -= Gone;

    void Gone(DisconnectReason reason, string message)
    {
        if (reason == DisconnectReason.WrongBuild) why.text = message;    // "Different simulation: ..."
    }
}
```

`PurrRunner.current.message` says it too (the demo's panel shows it). A simulated class hears it in a static method,
`[On<Events.Disconnected>, Local] static void Gone(Events.Disconnected gone)`, with `gone.reason` and `gone.message`.
{% endtab %}

{% tab title="Godot" %}
{% code title="join_panel.gd" %}
```gdscript
extends Control


func _ready() -> void:
	Session.disconnected.connect(func(reason: Session.Reason, message: String) -> void:
		if reason == Session.Reason.WRONG_BUILD:
			($Why as Label).text = message)    # "Different simulation: ..."
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class JoinPanel : Control
{
    public override void _Ready() => Session.Disconnected += Gone;
    public override void _ExitTree() => Session.Disconnected -= Gone;

    void Gone(DisconnectReason reason, string message)
    {
        if (reason == DisconnectReason.WrongBuild) GetNode<Label>("Why").Text = message;    // "Different simulation: ..."
    }
}
```

A simulated class hears it in a static method,
`[On<Events.Disconnected>, Local] static void Gone(Events.Disconnected gone)`, with `gone.Reason` and `gone.Message`.
{% endtab %}

{% tab title="Three.js" %}
{% code title="join_panel.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

Session.onDisconnected(({ reason, message }) => {
    if (reason === "wrong-build") document.querySelector("#why")!.textContent = message;    // "Different simulation: ..."
});
```
{% endcode %}
{% endtab %}
{% endtabs %}

The host's log mentions it once for each machine it turned away. It is a warning, not an error: the joiner's build is
no fault of the host's, and the host's match goes on.

```
purr: a join was refused: the joiner's build of the game is not this one
```

## Other reasons a join is refused

A match also turns a joiner away for reasons that have nothing to do with the build. Each comes with a message to
show:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Reason | What happened |
|---|---|
| `WrongBuild` | The builds differ: the rest of this page |
| `Full` | No player's place is left, or a dedicated server has no space left |
| `Closed` | The host closed the match to new players |
| `Denied` | The host didn't accept who this player is: see [Who may join a match](who-may-join.md) |
{% endtab %}

{% tab title="Godot" %}
| Reason | What happened |
|---|---|
| `WRONG_BUILD` | The builds differ: the rest of this page |
| `FULL` | No player's place is left, or a dedicated server has no space left |
| `CLOSED` | The host closed the match to new players |
| `DENIED` | The host didn't accept who this player is: see [Who may join a match](who-may-join.md) |
{% endtab %}

{% tab title="Three.js" %}
| Reason | What happened |
|---|---|
| `"wrong-build"` | The builds differ: the rest of this page |
| `"full"` | No player's place is left, or a dedicated server has no space left |
| `"closed"` | The host closed the match to new players |
| `"denied"` | The host didn't accept who this player is: see [Who may join a match](who-may-join.md) |
{% endtab %}
{% endtabs %}

## What the joiner reads

The joiner reads the first of these that is true:

| It says | What happened | What to do |
|---|---|---|
| `Different simulation: the host runs purr 0.4.1 and this machine 0.4.0. Build both with the same purr.` | Each was built by a different version of purr, the tool that builds Cheetah games | Build both with the same purr |
| `Different simulation: the host's purr and this machine's are different builds of 0.4.0-dev. Build both with the same purr.` | One version, built twice from different sources | The same |
| `Different simulation: the host's game (its simulated code, scenes or settings) is not this machine's. Build both from the same sources.` | A simulated script, a scene or a setting changed after one of the two was built. Typically, you edited a script and pressed Play, and the other machine runs the build made before | Build the game again, or play both from the same project |
| `Different simulation: an asset the host's simulation reads (a file of the game's, or a mesh or terrain its colliders have) is not this machine's. Build both from the same sources.` | The code is the same, but what an asset holds isn't: a model, a terrain or a file of the game's changed after one of the two was built | Build the game again |
| `Different simulation: the C files of package box3d differ from the host's. Build both from the same sources.` | A package's C code differs (3D physics is the `box3d` package's) | Use the same purr and packages for both |
| `Different simulation: the game's own C files differ from the host's. Build both from the same sources.` | The game's own `.c` files differ | Use the same files for both |
| `Different simulation: the game's code reads DEBUG, which the host's build defines and this machine's doesn't (a debug build there and a --release one here). Build both the same way, or keep DEBUG out of simulated code.` | Simulated code reads `DEBUG`, and one machine plays a debug build while the other plays a release one | Build both the same way, or keep `DEBUG` out of simulated code |
| `Different simulation: the game's code reads STEAM, which has a different value in each build. Build both with the same --define symbols.` | A symbol your simulated code reads is defined in one build and not in the other | Use the same symbols for both |
| `Different simulation: the builds were given different --define symbols (here: STEAM). Build both with the same --define symbols.` | A symbol was given to one build's C code and not the other's | Use the same symbols for both |
| `Different simulation: the host's build of the game is not this machine's. Build both from the same sources with the same purr.` | Nothing more specific could be told | Build both from the same sources with one purr |

A debug build and a release build are the same simulation: the build mode isn't part of what a match checks, unless
simulated code reads `DEBUG` (the row above). If the two builds ever compute something differently in a way no build
check can tell, the check of the world every tick finds it.

## In your engine

{% tabs %}
{% tab title="Unity" %}
* **Which purr.** **Project Settings > PurrNet Cheetah** names the editor's.
* **The game's code.** A scene you changed and didn't save counts. The editor's Play uses the scenes as the editor shows
  them, while a player build uses them as they are saved. Save the scenes and build the player again, or play both in
  editors of the same project.
* **An asset.** The editor exports a `MeshCollider`'s mesh and a `TerrainCollider`'s terrain as it builds. On two
  machines, use the same project and the same Unity version, so each imports the models the same way.
* **`DEBUG`.** The editor's Play and a Development Build are debug builds. A player built without Development Build is
  a release build. `#if DEBUG` in a simulated script is what reads it.
* **A development build.** In a game with simulated `[Dev]` code ([Cheats and developer tools](../simulated-code/developer-tools.md)),
  which a normal player doesn't have, a Development Build and a player built without it differ. The joiner reads
  `Different simulation: the host runs a development build and this machine a release build, and the game has code only a development build has. Build both the same way (Unity's editor always plays a development build).`
  Tick **Development Build** for the player, or build both without it.
* **A dedicated server** is only joined by the kind of build picked in its build window (built players or the editor's
  Play). The other kind reads
  `Different simulation: the server's build of the game is not this machine's. Build both from the same sources with the same purr.`
{% endtab %}

{% tab title="Godot / Godot C#" %}
* **`DEBUG`.** The editor's Play is a debug build, and an exported game is a release build.
* **A dedicated server** is only joined by the kind of build picked under "Joined by" in its build dialog. The other
  kind reads
  `Different simulation: the server's build of the game is not this machine's. Build both from the same sources with the same purr.`
{% endtab %}

{% tab title="Three.js" %}
* **`DEBUG`.** By default, `vite dev` serves a debug build and `vite build` makes a distribution build.
* **A dedicated server** built with `--release` is joined by `vite build`'s pages, and one built without it by
  `vite dev`'s. The other kind reads
  `Different simulation: the server's build of the game is not this machine's. Build both from the same sources with the same purr.`
{% endtab %}
{% endtabs %}
