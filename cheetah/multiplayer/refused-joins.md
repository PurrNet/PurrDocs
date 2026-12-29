---
description: Show players why a join was refused, and find what to do about each message.
---

# Fix a refused join

Everyone in a match needs the same build of the game: the same simulated code, scenes, settings and assets. If a joiner's build differs, the host refuses the join, and the joiner reads a message that starts with `Different simulation:`.

**The usual fix:** build the game again, and run that build on every machine. Most of the time, you changed a script and pressed Play on one machine while the other still runs an older build.

If that doesn't help, read the message. It names what differs, and [Find your message](#find-your-message) says what to do.

## Show the message to players

A refused join is a disconnect with the reason "wrong build". Show its message in your join panel. If you wait for the join, its result has the same message: [Know how a join went](where-a-match-is-played.md#know-how-a-join-went).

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

`PurrRunner.current.message` holds the same text.

A simulated class hears it in a static method, `[On<Events.Disconnected>, Local] static void Gone(Events.Disconnected gone)`, with `gone.reason` and `gone.message`.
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

A simulated class hears it in a static method, `[On<Events.Disconnected>, Local] static void Gone(Events.Disconnected gone)`, with `gone.Reason` and `gone.Message`.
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
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "PurrMatch.h"
#include "JoinPanel.generated.h"

UCLASS()
class UJoinPanel : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Why;

	virtual void NativeConstruct() override
	{
		Super::NativeConstruct();
		GetGameInstance()->GetSubsystem<UPurrMatch>()->OnDisconnected.AddUniqueDynamic(this, &UJoinPanel::Gone);
	}

	UFUNCTION()
	void Gone(EPurrDisconnectReason Reason, const FString& Message)
	{
		if (Reason == EPurrDisconnectReason::WrongBuild) Why->SetText(FText::FromString(Message));    // "Different simulation: ..."
	}
};
```
{% endtab %}
{% endtabs %}

## Find your message

The joiner reads the first of these that is true. The names and versions in your message will differ.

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

## Check your engine's settings

{% tabs %}
{% tab title="Unity" %}
* **Which purr.** **Project Settings > PurrNet Cheetah** names the one the editor uses.
* **Unsaved scenes.** The editor's Play uses the scenes as the editor shows them. A player build uses them as they are saved. Save the scenes and build the player again, or play both in editors of the same project.
* **Assets.** The editor exports a `MeshCollider`'s mesh and a `TerrainCollider`'s terrain as it builds. On two machines, use the same project and the same Unity version, so each imports the models the same way.
* **`DEBUG`.** The editor's Play and a Development Build are debug builds. A player built without Development Build is a release build. `#if DEBUG` in a simulated script reads it.
* **Development builds.** A game can have simulated `[Dev]` code that a normal player doesn't have ([Cheats and developer tools](../simulated-code/developer-tools.md)). A Development Build and a player built without it then differ. Tick **Development Build** for the player, or build both without it. The joiner reads:
  `Different simulation: the host runs a development build and this machine a release build, and the game has code only a development build has. Build both the same way (Unity's editor always plays a development build).`
* **Dedicated servers.** Only the kind of build picked in the server's build window can join: built players or the editor's Play. The other kind reads:
  `Different simulation: the server's build of the game is not this machine's. Build both from the same sources with the same purr.`
{% endtab %}

{% tab title="Godot / Godot C#" %}
* **`DEBUG`.** The editor's Play is a debug build, and an exported game is a release build.
* **Dedicated servers.** Only the kind of build picked under "Joined by" in the server's build dialog can join. The other kind reads:
  `Different simulation: the server's build of the game is not this machine's. Build both from the same sources with the same purr.`
{% endtab %}

{% tab title="Three.js" %}
* **`DEBUG`.** By default, `vite dev` serves a debug build and `vite build` makes a distribution build.
* **Dedicated servers.** Pages from `vite build` join a server built with `--release`. Pages from `vite dev` join one built without it. The other kind reads:
  `Different simulation: the server's build of the game is not this machine's. Build both from the same sources with the same purr.`
{% endtab %}
{% tab title="Unreal" %}
* **Save the level.** The editor's Play uses the level as it shows it. A packaged game uses it as it was saved. So a level you changed and didn't save counts as a difference.
* **A second machine started with `-game`** runs the build of the level's last Play. Press Play again after a change.
* **[Dev commands](../simulated-code/developer-tools.md).** The editor's Play has them and a packaged game doesn't. If your game has one, the two can't play together, and the joiner reads: `Different simulation: the host runs a development build and this machine a release build, and the game has code only a development build has.`
* **A [dedicated server](where-a-match-is-played/dedicated-servers.md)** takes only the kind of build its menu entry named: packaged games, or Play in the editor.
{% endtab %}
{% endtabs %}

## Other reasons a join is refused

A match can also refuse a joiner whose build is right. Each reason comes with a message to show:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Reason | What happened |
|---|---|
| `Full` | No player's place is left, or a dedicated server has no space left |
| `Closed` | The host closed the match to new players |
| `Denied` | The host didn't accept who this player is. See [Choose who can join](who-may-join.md) |

A build that differs is `WrongBuild`.
{% endtab %}

{% tab title="Godot" %}
| Reason | What happened |
|---|---|
| `FULL` | No player's place is left, or a dedicated server has no space left |
| `CLOSED` | The host closed the match to new players |
| `DENIED` | The host didn't accept who this player is. See [Choose who can join](who-may-join.md) |

A build that differs is `WRONG_BUILD`.
{% endtab %}

{% tab title="Three.js" %}
| Reason | What happened |
|---|---|
| `"full"` | No player's place is left, or a dedicated server has no space left |
| `"closed"` | The host closed the match to new players |
| `"denied"` | The host didn't accept who this player is. See [Choose who can join](who-may-join.md) |

A build that differs is `"wrong-build"`.
{% endtab %}
{% tab title="Unreal" %}
| Reason | What happened |
|---|---|
| `Full` | No player's place is left, or a dedicated server has no room |
| `Closed` | The host closed the match to new players |
| `Denied` | The host didn't accept who this player is. See [Choose who can join](who-may-join.md) |
{% endtab %}
{% endtabs %}

[Show why a join failed](who-may-join.md#show-why-a-join-failed) lists every reason a player can be disconnected.

## Details

**What the host sees.** The host's match goes on. Its log has one warning for each machine it turned away:

```
purr: a join was refused: the joiner's build of the game is not this one
```

**Debug and release builds can play together.** The build mode isn't part of what a match checks, unless simulated code reads `DEBUG`.

**Differences no build check can find.** If two builds ever compute something differently, the check of the world every tick finds it.
