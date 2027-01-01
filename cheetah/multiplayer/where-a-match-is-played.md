---
description: Let one player open a room, let others join it with a code, and show who is playing.
---

# Host, join and leave

One player opens a room and gets a code. The others type the code to join. Players can be anywhere: the connection goes through PurrNet's relay, so nobody has to open a port on their router.

{% tabs %}
{% tab title="Unity" %}
## Use the ready-made menu

The package has a menu with Host, Join and Leave buttons:

1. In the Package Manager, select **PurrNet Cheetah**, open **Samples** and import **Host and Join**. It uses Unity UI (`com.unity.ugui`).
2. Open its `HostAndJoin` scene, and copy the **Host and Join** object.
3. Paste it into your own scene, and save.

Now [try it with two players](#try-it-with-two-players).
{% endtab %}
{% endtabs %}

## Write your own menu

This menu has a text box for the code, a label, and a method for each button:

{% tabs %}
{% tab title="Unity" %}
{% code title="Menu.cs" %}
```csharp
public class Menu : MonoBehaviour
{
    public InputField code;
    public Text line;

    public async void Host()
    {
        line.text = "Opening a room...";
        var result = await Session.OpenAsync();
        line.text = result.ok ? "Room: " + result.room : result.message;
    }

    public async void Join()
    {
        line.text = "Joining...";
        var result = await Session.JoinAsync(code.text);
        line.text = result.ok ? "Joined" : result.message;
    }

    public void Leave() => Session.Leave();
}
```
{% endcode %}

If something goes wrong, `result.message` says why, in words that you can show to the player.
{% endtab %}
{% tab title="Godot" %}
{% code title="menu.gd" %}
```gdscript
extends Control

@onready var line := $Line as Label
@onready var code := $Code as LineEdit


func _on_host_pressed() -> void:
	line.text = "Opening a room..."
	var result := await Session.open_async()
	line.text = "Room: " + result.room if result.ok else result.message


func _on_join_pressed() -> void:
	line.text = "Joining..."
	var result := await Session.join_async(code.text)
	line.text = "Joined" if result.ok else result.message


func _on_leave_pressed() -> void:
	Session.leave()
```
{% endcode %}

If something goes wrong, `result.message` says why, in words that you can show to the player.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Menu.cs" %}
```csharp
public partial class Menu : Control
{
    LineEdit Code => GetNode<LineEdit>("Code");
    Label Line => GetNode<Label>("Line");

    public async void Host()
    {
        Line.Text = "Opening a room...";
        var result = await Session.OpenAsync();
        Line.Text = result.Ok ? "Room: " + result.Room : result.Message;
    }

    public async void Join()
    {
        Line.Text = "Joining...";
        var result = await Session.JoinAsync(Code.Text);
        Line.Text = result.Ok ? "Joined" : result.Message;
    }

    public void Leave() => Session.Leave();
}
```
{% endcode %}

If something goes wrong, `result.Message` says why, in words that you can show to the player.
{% endtab %}
{% tab title="Three.js" %}
{% code title="menu.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const code = document.querySelector<HTMLInputElement>("#code")!;
const line = document.querySelector<HTMLElement>("#line")!;
const button = (id: string) => document.querySelector<HTMLButtonElement>(id)!;

button("#host").onclick = async () => {
    line.textContent = "Opening a room...";
    const result = await Session.open();
    line.textContent = result.ok ? "Room: " + result.room : result.message;
};

button("#join").onclick = async () => {
    line.textContent = "Joining...";
    const result = await Session.join(code.value);
    line.textContent = result.ok ? "Joined" : result.message;
};

button("#leave").onclick = () => Session.leave();
```
{% endcode %}

If something goes wrong, `result.message` says why, in words that you can show to the player.
{% endtab %}
{% tab title="Unreal" %}
In a Blueprint, use the nodes **Open Match** and **Join Match**. They continue from **On Opened** or **On Joined** with the **Room**, or from **On Failed** with a **Message** that you can show to the player. **Leave** is a node of the **Purr Match** subsystem.

In C++:

{% code title="MenuWidget.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "PurrMatch.h"
#include "MenuWidget.generated.h"

UCLASS()
class UMenuWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	UPurrMatch* Match() const { return GetGameInstance()->GetSubsystem<UPurrMatch>(); }
	void Say(const FString& Text) { Line->SetText(FText::FromString(Text)); }

public:
	UFUNCTION(BlueprintCallable) void Host()
	{
		Say(TEXT("Opening a room..."));
		Match()->Open(FPurrSessionDone::CreateWeakLambda(this, [this](const FPurrSessionResult& Result)
		{
			Say(Result.bOk ? TEXT("Room: ") + Result.Room : Result.Message);
		}));
	}

	UFUNCTION(BlueprintCallable) void Join(const FString& Code)
	{
		Say(TEXT("Joining..."));
		Match()->Join(Code, FPurrSessionDone::CreateWeakLambda(this, [this](const FPurrSessionResult& Result)
		{
			Say(Result.bOk ? FString(TEXT("Joined")) : Result.Message);
		}));
	}

	UFUNCTION(BlueprintCallable) void Leave() { Match()->Leave(); }
};
```
{% endcode %}

A C++ widget needs Unreal's UI module. Add `PublicDependencyModuleNames.Add("UMG");` to your game module's `Build.cs`.
{% endtab %}
{% endtabs %}

## Try it with two players

{% tabs %}
{% tab title="Unity" %}
1. On your runner, set **Auto Start** to **Nothing**. Now the match starts when you press a button, not when you press Play.
2. Open a second editor, as in [Your first game](../getting-started/your-first-game.md#5-add-a-second-player), and press **Play** in both.
3. In the first editor, press your Host button. The label shows the room's code.
4. In the second editor, type the code and press your Join button. Both players are in the same match.

If the runner shows **Start Server Flags** and **Start Client Flags** instead of **Auto Start**, set both to **None**. [Start without a menu](where-a-match-is-played/start-without-a-menu.md) explains what they do.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**. Now the match starts when you press a button, not when you press Play.
2. Open **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2.
3. Press **Play**. Two windows open.
4. In the first window, press your Host button. The label shows the room's code.
5. In the second window, type the code and press your Join button. Both players are in the same match.
{% endtab %}
{% tab title="Three.js" %}
1. If your page calls `Simulation.load(game, { start: true })`, remove `start: true`. Now the match starts when you press a button, not when the page loads.
2. Open the page in two browser windows.
3. In the first window, press your Host button. The label shows the room's code.
4. In the second window, type the code and press your Join button. Both players are in the same match.
{% endtab %}
{% tab title="Unreal" %}
1. In **Project Settings > Plugins > PurrNet Cheetah**, under **Testing**, clear **Start Server Flags** and **Start Client Flags**. Now the match starts when you press a button, not when you press Play.
2. Press **Play**, then pick **Standalone Game** in the menu beside it. You now have two windows.
3. In the first window, press your Host button. The label shows the room's code.
4. In the second window, type the code and press your Join button. Both players are in the same match.
{% endtab %}
{% endtabs %}

## Show who is in the match

{% tabs %}
{% tab title="Unity" %}
`Session.players` lists everyone in the match, this player included:

```csharp
public class PlayerCount : MonoBehaviour
{
    public Text line;

    void Update() => line.text = Session.players.Count + " playing";
}
```
{% endtab %}
{% tab title="Godot" %}
`Session.players` lists everyone in the match, this player included:

{% code title="player_count.gd" %}
```gdscript
extends Label


func _process(_delta: float) -> void:
	text = "%d playing" % Session.players.size()
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
`Session.Players` lists everyone in the match, this player included:

{% code title="PlayerCount.cs" %}
```csharp
public partial class PlayerCount : Label
{
    public override void _Process(double delta) => Text = Session.Players.Count + " playing";
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
`Session.players` lists everyone in the match, this player included:

```ts
import { Session } from "@purrnet/cheetah";

const count = document.querySelector("#count")!;
const show = () => { count.textContent = Session.players.length + " playing"; };

Session.onConnected(show);
Session.onPlayerJoined(show);
Session.onPlayerLeft(show);
```
{% endtab %}
{% tab title="Unreal" %}
`GetPlayers()` lists everyone in the match, this player included. Add this to `UMenuWidget`:

```cpp
UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Count;

virtual void NativeTick(const FGeometry& Geometry, float DeltaTime) override
{
	Super::NativeTick(Geometry, DeltaTime);
	Count->SetText(FText::FromString(FString::Printf(TEXT("%d playing"), Match()->GetPlayers().Num())));
}
```
{% endtab %}
{% endtabs %}

To show a message when someone joins or leaves, use [the events of the session](where-a-match-is-played/session.md#events).

## Good to know

* **Everyone needs the same version of your game.** Build it again after you change a script or a scene. If someone still can't join, see [When you can't join](refused-joins.md).
* **Link your project before you share a build.** It's free. See [Link your project](where-a-match-is-played/link-your-project.md).
* **A match has room for 16 players.** Change the limit in the [match settings](settings.md).
* **A player who joins late sees the match as it is now,** but gets no events from before. Keep things that last, such as an open door, in a field.

{% tabs %}
{% tab title="Unity" %}
* **Is your menu in a scene of its own?** Name the scene to load: `Session.JoinAsync(code, scene: "Race")`. See [Open the game in a menu](../world/scenes.md#open-the-game-in-a-menu).
* **Do you use Lion's `NetworkManager`?** Keep calling its `StartHost()` and `StartClient()` in your menu. See [With Lion's NetworkManager](../unity/with-networkmanager.md).
{% endtab %}
{% tab title="Three.js" %}
* **Load the game before you join:** call `await Simulation.load(game)` when your page starts.
{% endtab %}
{% tab title="Unreal" %}
* **Is your menu in a level of its own?** Name the level to open. See [Open a level from a menu](../world/scenes.md#open-a-level-from-a-menu).
{% endtab %}
{% endtabs %}

## Next

* [Invite friends with a link](where-a-match-is-played/invite-link.md): let friends play in their browser.
* [Session: all calls and events](where-a-match-is-played/session.md): kick players, show why someone left, join by address.
* [Ways to connect players](README.md): use your own network or a dedicated server.
* [Choose who can join](who-may-join.md): check accounts or a password.
