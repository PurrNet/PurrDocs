---
description: Choose the scene a match starts in, and open your game in a menu.
---

# Scenes in a match

A match plays the scenes that have simulated objects in them. Every player's game loads the same scenes, with the objects where you placed them and the values you gave them in the editor.

{% tabs %}
{% tab title="Three.js" %}
{% hint style="info" %}
This page is for the other engines. A Three.js game has no scenes made in an editor. It [spawns its objects in code](../simulated-code/spawning.md).
{% endhint %}
{% endtab %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/InfAW1-Hwjg" when="available" %}

## Choose the scene the match starts in

* **In a build**, it is the first enabled scene in the **Scene List** of **File > Build Profiles**.
* **In the editor**, it is the scene you have open. Press **Play** in any scene with simulated objects.

Add every scene your game loads to the **Scene List**, or players can't load it.

## Open the game in a menu

A menu is a scene with no simulated objects. Its buttons name the level to play:

{% code title="TitleMenu.cs" %}
```csharp
using UnityEngine.SceneManagement;

public class TitleMenu : MonoBehaviour
{
    public Text line;

    public void PlayAlone()
    {
        Session.Start();
        SceneManager.LoadScene("Race");
    }

    public async void Host()
    {
        var result = await Session.OpenAsync(scene: "Race");
        if (!result.ok) line.text = result.message;
    }

    public async void Join(string code)
    {
        var result = await Session.JoinAsync(code, scene: "Race");
        if (!result.ok) line.text = result.message;
    }
}
```
{% endcode %}

1. Put the menu first in the **Scene List**, and your levels after it.
2. Press **Play** in the menu, and press your Host button. The menu stays on screen until the room is open. Then the level loads.
3. To go back to the menu, leave the match first:

```csharp
Session.Leave();
SceneManager.LoadScene("Menu");
```

If a player can't join, they stay in the menu, and `result.message` says why. [Host, join and leave](../multiplayer/where-a-match-is-played.md) explains the calls.

## Good to know

* **Everyone plays the level that the room was opened with,** whichever one their own menu names.
* **You can still press Play in a level.** Its runner starts a match for you, as set in [Start without a menu](../multiplayer/where-a-match-is-played/start-without-a-menu.md).
* **Would you rather show the menu over the level?** Then players see the match behind it. See [Show a menu over the match](scenes/details.md#show-a-menu-over-the-match).
* **Do you use Lion's `NetworkManager`?** The match starts when the manager does. In Player Hosted mode, load the level on the server with `networkManager.sceneModule`.
* **A dedicated server has no menu.** It starts in the first scene of the list, so [build it](../multiplayer/where-a-match-is-played/dedicated-servers.md) with a level there.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Choose the scene the match starts in

The match plays your project's main scene. To set it, right-click a scene in the FileSystem dock and choose **Set as Main Scene**.

These nodes of the scene are part of the match:

* Your simulated nodes, and all physics bodies and joints.
* `StaticBody3D`, `StaticBody2D` and `TileMapLayer` nodes. Walls and floors need no script.

## Show a menu over the level

Put the menu in the level itself, so that the level can be the main scene:

1. Add a `CanvasLayer` to the level, with your buttons under it.
2. Give the `CanvasLayer` the script below, and connect the buttons to it.
3. In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**. Now no match runs until the player presses a button.
{% endtab %}
{% tab title="Unreal" %}
## Choose the level the match starts in

The match plays the level you press **Play** in. In a packaged game, it plays the first level you open that has a simulated Actor in it.

The match also has the plain collision of that level: static meshes, brushes and a Landscape need no class of yours.

## Open a level from a menu

A menu is a level with no simulated Actor. Its buttons name the level to play:

{% code title="TitleWidget.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "Kismet/GameplayStatics.h"
#include "PurrMatch.h"
#include "TitleWidget.generated.h"

UCLASS()
class UTitleWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	UPurrMatch* Match() const
	{
		return GetGameInstance()->GetSubsystem<UPurrMatch>();
	}

	FPurrSessionDone ShowProblem()
	{
		return FPurrSessionDone::CreateWeakLambda(this,
			[this](const FPurrSessionResult& Result)
		{
			if (Result.bOk) return;
			Line->SetText(FText::FromString(Result.Message));
		});
	}

public:
	UFUNCTION(BlueprintCallable) void PlayAlone()
	{
		Match()->Start();
		UGameplayStatics::OpenLevel(this, TEXT("Race"));
	}

	UFUNCTION(BlueprintCallable) void Host()
	{
		Match()->Open(TEXT("Race"), ShowProblem());
	}

	UFUNCTION(BlueprintCallable) void Join(const FString& Code)
	{
		Match()->Join(Code, TEXT("Race"), ShowProblem());
	}
};
```
{% endcode %}

In a Blueprint, set the **Level** pin of **Open Match**, **Join Match** or **Connect To Match**.

The menu stays on screen until the player is in the match. Then the level opens. If a player can't join, they stay in the menu, and `Message` says why.

To go back to the menu, call `Match()->Leave()`, then open the menu's level.

## Good to know

* **Everyone plays the level that the room was opened with,** whichever one their own menu names.
* **You can still press Play in a level.** The start flags in **Project Settings > Plugins > PurrNet Cheetah > Testing** [start a match for you](../multiplayer/where-a-match-is-played/start-without-a-menu.md).
* **An Actor that a simulated one points at is in the match too,** such as a Target Point set in a `UPROPERTY`. So is what's attached to it.
* **World Partition:** the whole level is in the match, whatever Unreal has streamed in.
* **A Data Layer that isn't activated when the level opens is left out.** A warning lists its Actors. Spawn those with `Match::Spawn` instead.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
{% code title="title_menu.gd" %}
```gdscript
extends CanvasLayer

@onready var line := $Line as Label


func _ready() -> void:
	# After a kick, or when the host leaves
	Session.disconnected.connect(
		func(_reason: Session.Reason, _message: String) -> void: show())


func play_alone() -> void:
	visible = not Session.start()


func host() -> void:
	var result := await Session.open_async()
	line.text = result.message
	visible = not result.ok


func join(code: String) -> void:
	var result := await Session.join_async(code)
	line.text = result.message
	visible = not result.ok
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="TitleMenu.cs" %}
```csharp
public partial class TitleMenu : CanvasLayer
{
    Label Line => GetNode<Label>("Line");

    public override void _EnterTree() => Session.Disconnected += Ended;
    public override void _ExitTree() => Session.Disconnected -= Ended;

    // After a kick, or when the host leaves
    void Ended(DisconnectReason reason, string message) => Show();

    public void PlayAlone() => Visible = !Session.Start();

    public async void Host()
    {
        var result = await Session.OpenAsync();
        Line.Text = result.Message;
        Visible = !result.Ok;
    }

    public async void Join(string code)
    {
        var result = await Session.JoinAsync(code);
        Line.Text = result.Message;
        Visible = !result.Ok;
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
If a player can't join, the menu stays on screen and says why. [Host, join and leave](../multiplayer/where-a-match-is-played.md) explains the calls.

## Good to know

* **Don't make a plain menu the main scene.** If its button changes to the level, the level opens for this player only: nobody gets a player object, and nothing moves. The Output warns you.
* **Does everyone wait in a lobby first?** Make the lobby the main scene. A simulated node in it can then [change to the level](scene-loads.md) for everyone.
* **Play the main scene while you test.** If you play another scene, the game tells you to run the main one.
{% endtab %}
{% endtabs %}

## Next

* [Load, restart and change levels](scene-loads.md): move everyone to the next level.
* [Reset a round without a reload](scene-loads/reset-objects.md): put some objects back where they were.
* [More about scenes](scenes/details.md): scenes you load yourself, and what happens when a new match starts.
