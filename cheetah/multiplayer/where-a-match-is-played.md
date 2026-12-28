---
description: Open a room, let other players join with its code, and leave it, with a few calls from your menu.
---

# Host, join and leave

One player opens a room. The game shows a room code. Other players type that code and join the same match. You do all of this from your menu's buttons.

{% tabs %}
{% tab title="Unity" %}
This page is for a **standalone** game, with no Lion `NetworkManager` and no transport in the scene. If your scene has a `NetworkManager`, your menu keeps calling `StartHost()` and `StartClient()` instead. See [With Lion's NetworkManager](where-a-match-is-played/with-networkmanager.md).
{% endtab %}
{% endtabs %}

Here is a whole menu. Each method is for one button:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.UI;

public class Lobby : MonoBehaviour
{
    public Text room;

    public void Host() => Session.Open();                  // others can join the match this machine plays
    public void JoinRoom(string code) => Session.Join(code);       // join the match with that code
    public void Direct(string address) => Session.Connect(address); // join a machine at that address, like "192.168.1.20"
    public void Leave() => Session.Leave();                // leave it
    public void Alone() => Session.Start();                // a match of this machine's own

    void OnEnable()
    {
        Session.RoomChanged += Show;
        Show(PurrRunner.current != null ? PurrRunner.current.room : "");   // it may be in a room already
    }

    void OnDisable() => Session.RoomChanged -= Show;

    void Show(string code) => room.text = code;            // what others join with
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
extends Control


func _ready() -> void:
	Session.room_changed.connect(func(room: String) -> void:
		($Room as Label).text = room)               # what others join with


func _on_host_pressed() -> void:
	Session.open(7777)                              # others can join, by its code or on UDP port 7777


func _on_join_pressed() -> void:
	Session.join(($Code as LineEdit).text)          # join the match with that code


func _on_direct_pressed() -> void:
	Session.connect_to(($Code as LineEdit).text, 7777)   # join a machine at that address, like "192.168.1.20"


func _on_leave_pressed() -> void:
	Session.leave()                                 # leave it


func _on_alone_pressed() -> void:
	Session.start()                                 # a match of this machine's own
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Lobby.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Lobby : Control
{
    LineEdit Code => GetNode<LineEdit>("Code");

    public void Host() => Session.Open(7777);                   // others can join, by its code or on UDP port 7777
    public void JoinRoom() => Session.Join(Code.Text);          // join the match with that code
    public void Direct() => Session.ConnectTo(Code.Text, 7777); // join a machine at that address, like "192.168.1.20"
    public void Leave() => Session.Leave();                     // leave it
    public void Alone() => Session.Start();                     // a match of this machine's own

    public override void _Ready() => Session.RoomChanged += Show;
    public override void _ExitTree() => Session.RoomChanged -= Show;

    void Show(string room) => GetNode<Label>("Room").Text = room;   // what others join with
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="lobby.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const code = document.querySelector<HTMLInputElement>("#code")!;
const room = document.querySelector("#room")!;

document.querySelector("#host")!.addEventListener("click", () => Session.open());          // others can join
document.querySelector("#join")!.addEventListener("click", () => Session.join(code.value)); // join the match with that code
document.querySelector("#leave")!.addEventListener("click", () => Session.leave());        // leave it
document.querySelector("#alone")!.addEventListener("click", () => Session.start());        // a match of this page's own

Session.onRoomChanged(code => { room.textContent = code; });   // what others join with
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
#include "LobbyWidget.generated.h"

UCLASS()
class ULobbyWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Room;

	UPurrMatch* Match() const { return GetGameInstance()->GetSubsystem<UPurrMatch>(); }

	virtual void NativeConstruct() override
	{
		Super::NativeConstruct();
		Match()->OnRoomChanged.AddUniqueDynamic(this, &ULobbyWidget::Show);
		Show(Match()->GetRoom());    // it may be in a room already
	}

	UFUNCTION() void Show(const FString& Code) { Room->SetText(FText::FromString(Code)); }    // what others join with

public:
	UFUNCTION(BlueprintCallable) void Host() { Match()->Open(); }                                // others can join, by the room code shown below
	UFUNCTION(BlueprintCallable) void JoinRoom(const FString& Code) { Match()->Join(Code); }     // join the match with that code
	UFUNCTION(BlueprintCallable) void Direct(const FString& Address) { Match()->ConnectTo(Address); }    // join a machine at that address, like "192.168.1.20"
	UFUNCTION(BlueprintCallable) void Leave() { Match()->Leave(); }                              // leave it
	UFUNCTION(BlueprintCallable) void Alone() { Match()->Start(FString()); }                     // a match of this machine's own
};
```

* The calls are on `UPurrMatch`, a subsystem of the Game Instance. In a Blueprint, they are the **Purr Match** subsystem's nodes **Open**, **Join**, **Connect To**, **Leave** and **Start**.
* A C++ widget needs Unreal's UI module. Add `PublicDependencyModuleNames.Add("UMG");` to your game module's `Build.cs`.
{% endtab %}
{% endtabs %}

To try it, make sure nothing else [starts a match](#what-starts-a-match), and run the same build of the game twice:

1. In the first game, press the host button. The label shows the room code.
2. In the second game, type that code and press the join button. Both players are now in one match.

Good to know about these calls:

* **The room is empty until the match is open.** Show it when it changes, as the example does, not on the line after the call.
* **Rooms are on PurrNet's relay by default.** Players can be anywhere, and nobody forwards a port. [Ways to connect players](README.md) lists the other choices.
* **The game is in no match until something starts one.** Each button does: the host button opens a new match, and the "alone" button starts one with nobody else in it. While you test, pressing Play can start one for you ([What starts a match](#what-starts-a-match)).
* **Leaving puts you in no match.** So does a join that fails. Your menu then shows its buttons again.

{% tabs %}
{% tab title="Unity" %}
In plain C#, the room is `PurrRunner.current.room`. In a `[View]` method or an `[On<T>, Local]` handler, it is `Session.room`.

### A ready-made menu

The package's **Host and Join** sample is a menu with a Host button, a box for the code or address, a Join button and a Leave button. It uses Unity UI. In a minimal Unity 6 project, install **Unity UI** (`com.unity.ugui` 2.0.0) by package name first.

1. In the Package Manager, select **PurrNet Cheetah**, open **Samples** and import **Host and Join**.
2. Open the sample's `HostAndJoin` scene, select its **Host and Join** object and copy it (Ctrl+C).
3. Open your own scene, paste the menu (Ctrl+V) and save. A built player starts with your scene alone, so the menu has to be in it.
4. On your `PurrRunner`, set **Auto Start** to **Nothing**. With **Hosting Mode** on Player Hosted or Dedicated Server, there are two fields instead: set **Start Server Flags** and **Start Client Flags** to **None**. The game then waits for the menu.
5. [Link a free PurrNet project](where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release). The editor opens rooms without one, but a build can't.
6. Make a build, press Play in the editor and press **Host**. The menu shows the room code.
7. Start the built player, on this computer or another. Type the code and press **Join**.

### See what the match is doing

* **The runner's Inspector** says what pressing Play does in this editor. In Play, it says whether you host, joined, are alone or are in no match. It also has the room's **Join Code**, and buttons to start, host, join and leave.
* **The editor's main toolbar** shows the same, with the same buttons.
* **Any object of the match** shows its **Owner** under its name when you select it in Play.
* **Cheetah Statistics** (**Add Component > PurrNet Cheetah**) shows ping, upload and download, ticks simulated again and desyncs on the screen. It works in builds too.
{% endtab %}

{% tab title="Godot / Godot C#" %}
A guest can read the code it joined in `Session.room` (C# `Session.Room`) once it is connected, so the same label works on both sides. A solo match can have an empty code.

`Session.join` returns `true` once the join is asked for, not once it worked. To wait for that, see [Know how a join went](#know-how-a-join-went).
{% endtab %}

{% tab title="Three.js" %}
A page joins by room code. If you start a join yourself, call `await Simulation.load(game)` before `Session.join(code)`. Without `start: true`, the page is in no match until then.
{% endtab %}
{% tab title="Unreal" %}
**From a menu level.** `Open` and `Join` also work in a level with no simulated Actors. They wait for the level your menu opens next, and its match starts in that room:

1. Call `Match()->Open()`.
2. Call `UGameplayStatics::OpenLevel(this, TEXT("Arena"))`.

`Leave` takes the first call back. To stay in the menu until this machine is in the match, name the level in the call instead: [Open a level from a menu](../world/scenes.md#open-a-level-from-a-menu).
{% endtab %}
{% endtabs %}

## What starts a match

A match starts when something starts it: your code, or a setting that starts one for you while you test. Without either, pressing Play starts no match, and no player is spawned.

{% tabs %}
{% tab title="Unity" %}
### Start flags, for testing

A `PurrRunner` can start or join a match as the scene loads, so you can test two players with no menu. Add one with **GameObject > PurrNet Cheetah > Runner**. A new runner already works: press Play, and your editor, its clones and the builds you run on this computer meet in one match. In Consensus, a build needs a [linked project](where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release) for that.

The runner's *start flags* say where it does that:

| Flag | Where it applies |
| --- | --- |
| **Editor** | The editor, when you press Play |
| **Clone** | Another editor on a copy of the project (ParrelSync, Multiplayer Play Mode) |
| **Client Build** | A built player with a window |
| **Server Build** | A server build, or a built player run with `-batchmode` |

What they do depends on the [Hosting Mode](README.md#hosting-mode):

| Hosting Mode | Fields on the runner | What they do |
| --- | --- | --- |
| **Consensus**, the default | **Auto Start** | Opens your test room, or joins it if it is open |
| **Player Hosted** | **Start Server Flags** | Hosts the match, and plays in it if the client flag is on too. Without the client flag, this machine has no player in it |
| | **Start Client Flags** | Joins the match on this computer, or in your test room |
| **Dedicated Server** | **Start Server Flags** | In the editor, builds your server and runs it while you play |
| | **Start Client Flags** | Joins the server at **Address** and **Port** |
| **Single Player** | **Auto Start** | Starts a match of this machine's own, with no network |

**Start Server Flags** begins with **Editor** and **Server Build**. **Start Client Flags** begins with **Editor**, **Clone** and **Client Build**. So with Player Hosted, the editor hosts, and clones and built players join it.

`Session.Start`, `Session.Open`, `Session.Join` and `Session.Connect` work whatever the flags say.

{% hint style="warning" %}
Before you release, turn all the flags off, so that your menu decides. With them on, a released game starts in a test match before the player has pressed anything.
{% endhint %}

[Start flags in detail](#start-flags-in-detail) explains how the games find each other.
{% endtab %}

{% tab title="Godot / Godot C#" %}
The project has *start flags*, in **Project Settings > Cheetah > Testing**. They start a match for you, and they are on to begin with. So a game you run from the editor starts in a match, and another copy you run on this computer joins it.

| Flag | Where it applies |
|---|---|
| **Editor** | A game you run from the editor |
| **Client Build** | An exported game with a window |
| **Server Build** | An exported game run with `--headless`, or exported as a dedicated server |

**Start Server Flags** begins with **Editor** and **Server Build**. **Start Client Flags** begins with **Editor** and **Client Build**. What they do depends on the [Hosting Mode](README.md#hosting-mode):

| Hosting Mode | Start Server Flags | Start Client Flags |
|---|---|---|
| **Consensus**, the default | Opens this computer's test room, or joins it if it is open | The same |
| **Player Hosted** | Hosts the match, or joins the one another game on this computer hosts. Without the client flag, this machine has no player in it | Joins that match |
| **Dedicated Server** | In the editor, builds your server and runs it while you play | Joins the server at **Server Address** and **Server Port** |
| **Single Player** | Starts a match of this machine's own, with no network | The same |

**To test two players without a menu:** open **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2. Press Play. Both windows are in one match.

**If your menu decides,** untick all the flags. Do it before you release too: with them on, an exported game starts in a test match before the player has pressed anything.

A test you run with `--script` ignores the flags. It calls `Session.start()` itself.
{% endtab %}

{% tab title="Three.js" %}
`Simulation.load` starts a match of the page's own if you ask it to:

```ts
const sim = await Simulation.load(game, { start: true });
```

Without `start`, the page is in no match until your code calls `Session.start()`, `Session.open()` or `Session.join(code)`. Leave it out if your menu decides.
{% endtab %}

{% tab title="Unreal" %}
The project has *start flags*, in **Project Settings > Plugins > PurrNet Cheetah**, under **Testing**. They start a match for you, and they are on to begin with. So a level you play starts in a match, and another copy you run on this computer joins it.

| Flag | Where it applies |
|---|---|
| **Editor** | Play in the editor |
| **Standalone Game** | The project run as a game: **Standalone Game** in the menu beside Play |
| **Client Build** | A packaged game with a window |
| **Server Build** | A packaged server, or a packaged game that draws nothing |

**Start Server Flags** begins with **Editor** and **Server Build**. **Start Client Flags** begins with **Editor**, **Standalone Game** and **Client Build**. What they do depends on the [Hosting Mode](README.md#hosting-mode):

| Hosting Mode | Start Server Flags | Start Client Flags |
|---|---|---|
| **Consensus**, the default | Opens this computer's test room, or joins it if it is open | The same |
| **Player Hosted** | Hosts the match. Without the client flag, this machine has no player in it | Joins the match on this computer, or in this computer's test room |
| **Dedicated Server** | In the editor, builds the level's server and runs it while you play | Joins the server at **Server Address** and **Server Port** |
| **Single Player** | Starts a match of this machine's own, with no network | The same |

They also apply to each level your own code opens, unless it asked for a match first.

**To test two players without a menu:** press Play, then pick **Standalone Game** in the menu beside it. Both windows are in one match.

**If your menu decides,** clear all the flags. Do it before you release too: with them on, a packaged game starts in a test match before the player has pressed anything.
{% endtab %}
{% endtabs %}

## Know how a join went

Joining takes a moment, and can fail: the code has a typing mistake, or the match is full. To know how it went, wait for the call. Opening a match works the same way, and is done once others can join.

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;
using UnityEngine.UI;

public class JoinMenu : MonoBehaviour
{
    public InputField code;
    public Text line;

    public async void Join()
    {
        line.text = "Joining...";
        var result = await Session.JoinAsync(code.text);
        if (!result.ok) line.text = result.message;      // "No room with the code K7QF2M is running..."
    }

    public async void Host()
    {
        line.text = "Opening a room...";
        var result = await Session.OpenAsync();
        line.text = result.ok ? "Room: " + result.room : result.message;
    }
}
```

`Session.ConnectAsync(address)` does the same for an address. `Session.OpenAsync(7777)` opens a match on a port.

In a menu scene of its own, name the level too: [Open the game in a menu](../world/scenes.md#open-the-game-in-a-menu). If the menu is in the match's own scene, a join that works loads that scene again, with a new menu in it. So write to the label only after a failure, as `Join` does here, or keep the menu with `DontDestroyOnLoad`.
{% endtab %}

{% tab title="Godot" %}
{% code title="join_menu.gd" %}
```gdscript
extends Control


func _on_join_pressed() -> void:
	($Line as Label).text = "Joining..."
	var result := await Session.join_async(($Code as LineEdit).text)
	($Line as Label).text = "" if result.ok else result.message    # "No room with the code K7QF2M is running..."


func _on_host_pressed() -> void:
	($Line as Label).text = "Opening a room..."
	var result := await Session.open_async()
	($Line as Label).text = "Room: " + result.room if result.ok else result.message
```
{% endcode %}

`Session.connect_to_async(address)` does the same for an address. `Session.open_async(7777)` opens a match on a port.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="JoinMenu.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class JoinMenu : Control
{
    LineEdit Code => GetNode<LineEdit>("Code");
    Label Line => GetNode<Label>("Line");

    public async void Join()
    {
        Line.Text = "Joining...";
        var result = await Session.JoinAsync(Code.Text);
        Line.Text = result.Ok ? "" : result.Message;     // "No room with the code K7QF2M is running..."
    }

    public async void Host()
    {
        Line.Text = "Opening a room...";
        var result = await Session.OpenAsync();
        Line.Text = result.Ok ? "Room: " + result.Room : result.Message;
    }
}
```
{% endcode %}

`Session.ConnectToAsync(address)` does the same for an address. `Session.OpenAsync(7777)` opens a match on a port.
{% endtab %}

{% tab title="Three.js" %}
{% code title="join_menu.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const code = document.querySelector<HTMLInputElement>("#code")!;
const line = document.querySelector("#line")!;

document.querySelector("#join")!.addEventListener("click", async () => {
    line.textContent = "Joining...";
    const result = await Session.join(code.value);
    line.textContent = result.ok ? "" : result.message;     // "No room with the code K7QF2M is running..."
});

document.querySelector("#host")!.addEventListener("click", async () => {
    line.textContent = "Opening a room...";
    const result = await Session.open();
    line.textContent = result.ok ? "Room: " + result.room : result.message;
});
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="JoinWidget.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "PurrMatch.h"
#include "JoinWidget.generated.h"

UCLASS()
class UJoinWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	UPurrMatch* Match() const { return GetGameInstance()->GetSubsystem<UPurrMatch>(); }
	void Say(const FString& Text) { Line->SetText(FText::FromString(Text)); }

public:
	UFUNCTION(BlueprintCallable) void Join(const FString& Code)
	{
		Say(TEXT("Joining..."));
		Match()->Join(Code, FPurrSessionDone::CreateWeakLambda(this, [this](const FPurrSessionResult& Result)
		{
			Say(Result.bOk ? FString() : Result.Message);     // "No room with the code K7QF2M is running..."
		}));
	}

	UFUNCTION(BlueprintCallable) void Host()
	{
		Say(TEXT("Opening a room..."));
		Match()->Open(FPurrSessionDone::CreateWeakLambda(this, [this](const FPurrSessionResult& Result)
		{
			Say(Result.bOk ? TEXT("Room: ") + Result.Room : Result.Message);
		}));
	}
};
```
{% endcode %}

`ConnectTo` takes a callback too. In a Blueprint, use the nodes **Join Match**, **Open Match** and **Connect To Match**. They go on from **On Joined** (or **On Opened**) with the **Room**, or from **On Failed** with the **Message** and the **Reason**.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
| In the result | What it says |
|---|---|
| `ok` | `true` once this machine is in the match, or once others can join the one it opened |
| `message` | Why it failed, in words to show the player |
| `reason` | Why it failed, for code that acts on it: [the reasons](who-may-join.md#show-why-a-join-failed) |
| `room` | The code others join with. Empty for a match without one |

In Godot C#, they start with a capital: `result.Ok`.
{% endtab %}

{% tab title="Unreal" %}
| In `FPurrSessionResult` | What it says |
|---|---|
| `bOk` | True once this machine is in the match, or once others can join the one it opened |
| `Message` | Why it failed, in words to show the player |
| `Reason` | Why it failed, for code that acts on it: [the reasons](who-may-join.md#show-why-a-join-failed) |
| `Room` | The code others join with. Empty for a match without one |
{% endtab %}
{% endtabs %}

* **A failed join is a result, not an exception.** So is an empty code.
* **The last call wins.** If the player presses **Join** again before the first join is done, the first one ends with the reason "left".

## Show who is in the match

A menu or a HUD is a plain script, so the match's own [events](../simulated-code/events.md) don't reach it. `Session` tells it who joins and leaves, and lists who is there:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;
using PurrNet.Cheetah;
using UnityEngine;
using UnityEngine.UI;

public class PlayerList : MonoBehaviour
{
    public Text line;

    void OnEnable()
    {
        Session.Connected += Count;
        Session.PlayerJoined += Joined;
        Session.PlayerLeft += Left;
        Count();
    }

    void OnDisable()
    {
        Session.Connected -= Count;
        Session.PlayerJoined -= Joined;
        Session.PlayerLeft -= Left;
    }

    void Count() => line.text = $"{Session.players.Count} playing";
    void Joined(PlayerID player) => line.text = $"Player {player} joined, {Session.players.Count} playing";
    void Left(PlayerID player) => line.text = $"Player {player} left, {Session.players.Count} playing";
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="player_list.gd" %}
```gdscript
extends Label


func _ready() -> void:
	Session.connected.connect(func() -> void:
		text = "%d playing" % Session.players.size())
	Session.player_joined.connect(func(player: int) -> void:
		text = "Player %d joined, %d playing" % [player, Session.players.size()])
	Session.player_left.connect(func(player: int) -> void:
		text = "Player %d left, %d playing" % [player, Session.players.size()])
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="PlayerList.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class PlayerList : Label
{
    public override void _Ready()
    {
        Session.Connected += Count;
        Session.PlayerJoined += Joined;
        Session.PlayerLeft += Left;
    }

    public override void _ExitTree()
    {
        Session.Connected -= Count;
        Session.PlayerJoined -= Joined;
        Session.PlayerLeft -= Left;
    }

    void Count() => Text = $"{Session.Players.Count} playing";
    void Joined(PlayerID player) => Text = $"Player {player} joined, {Session.Players.Count} playing";
    void Left(PlayerID player) => Text = $"Player {player} left, {Session.Players.Count} playing";
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="player_list.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const line = document.querySelector("#players")!;

Session.onConnected(() => { line.textContent = `${Session.players.length} playing`; });
Session.onPlayerJoined(player => { line.textContent = `Player ${player} joined, ${Session.players.length} playing`; });
Session.onPlayerLeft(player => { line.textContent = `Player ${player} left, ${Session.players.length} playing`; });
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="PlayerListWidget.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "PurrMatch.h"
#include "PlayerListWidget.generated.h"

UCLASS()
class UPlayerListWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	UPurrMatch* Match() const { return GetGameInstance()->GetSubsystem<UPurrMatch>(); }

	virtual void NativeConstruct() override
	{
		Super::NativeConstruct();
		Match()->OnConnected.AddUniqueDynamic(this, &UPlayerListWidget::Count);
		Match()->OnPlayerJoined.AddUniqueDynamic(this, &UPlayerListWidget::Changed);
		Match()->OnPlayerLeft.AddUniqueDynamic(this, &UPlayerListWidget::Changed);
		Count();
	}

	UFUNCTION() void Changed(FPlayerID Player) { Count(); }
	UFUNCTION() void Count()
	{
		Line->SetText(FText::FromString(FString::Printf(TEXT("%d playing"), Match()->GetPlayers().Num())));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

`Session` tells a plain script all of this:

{% tabs %}
{% tab title="Unity" %}
| Event | When |
|---|---|
| `Session.Connected` | This machine is in a match, one of its own too. Everyone there is in the list already |
| `Session.PlayerJoined` | Another player joined, after this machine |
| `Session.PlayerLeft` | Another player left |
| `Session.RoomChanged` | The room's code came, or is empty because nobody can join any more |
| `Session.HostChanged` | The host left, and another player's machine runs the match: `true` if it is this one |
| `Session.Disconnected` | This machine left the match, was removed or couldn't join, and [why](who-may-join.md#show-why-a-join-failed) |
| `Session.players` | The players in the match, this machine's too. Empty when it is in none |
{% endtab %}

{% tab title="Godot" %}
| Event | When |
|---|---|
| `Session.connected` | This machine is in a match, one of its own too. Everyone there is in the list already |
| `Session.player_joined` | Another player joined, after this machine |
| `Session.player_left` | Another player left |
| `Session.room_changed` | The room's code came, or is empty because nobody can join any more |
| `Session.host_changed` | The host left, and another player's machine runs the match: `true` if it is this one |
| `Session.disconnected` | This machine left the match, was removed or couldn't join, and [why](who-may-join.md#show-why-a-join-failed) |
| `Session.players` | The players in the match, this machine's too. Empty when it is in none |
{% endtab %}

{% tab title="Godot C#" %}
| Event | When |
|---|---|
| `Session.Connected` | This machine is in a match, one of its own too. Everyone there is in the list already |
| `Session.PlayerJoined` | Another player joined, after this machine |
| `Session.PlayerLeft` | Another player left |
| `Session.RoomChanged` | The room's code came, or is empty because nobody can join any more |
| `Session.HostChanged` | The host left, and another player's machine runs the match: `true` if it is this one |
| `Session.Disconnected` | This machine left the match, was removed or couldn't join, and [why](who-may-join.md#show-why-a-join-failed) |
| `Session.Players` | The players in the match, this machine's too. Empty when it is in none |
{% endtab %}

{% tab title="Three.js" %}
| Event | When |
|---|---|
| `Session.onConnected(f)` | This machine is in a match, one of its own too. Everyone there is in the list already |
| `Session.onPlayerJoined(f)` | Another player joined, after this machine |
| `Session.onPlayerLeft(f)` | Another player left |
| `Session.onRoomChanged(f)` | The room's code came, or is empty because nobody can join any more |
| `Session.onHostChanged(f)` | The host left, and another player's machine runs the match: `true` if it is this one |
| `Session.onDisconnected(f)` | This machine left the match, was removed or couldn't join, and [why](who-may-join.md#show-why-a-join-failed) |
| `Session.players` | The players in the match, this machine's too. Empty when it is in none |

Each `on...` returns a function that takes the listener off again.
{% endtab %}

{% tab title="Unreal" %}
| Event | When |
|---|---|
| `OnConnected` | This machine is in a match, one of its own too. Everyone there is in the list already |
| `OnPlayerJoined` | Another player joined, after this machine |
| `OnPlayerLeft` | Another player left |
| `OnRoomChanged` | The room's code came, or is empty because nobody can join any more |
| `OnHostChanged` | The host left, and another player's machine runs the match: `true` if it is this one |
| `OnDisconnected` | This machine left the match, was removed or couldn't join, and [why](who-may-join.md#show-why-a-join-failed) |
| `GetPlayers()` | The players in the match, this machine's too. Empty when it is in none |

They are on `UPurrMatch`. In a Blueprint, get the **Purr Match** subsystem and use **Bind Event to On Player Joined** and the others.
{% endtab %}
{% endtabs %}

* **A player is told once the host has them,** so nobody is listed and taken back a moment later.
* **A Consensus room has no host,** so nothing says that its host changed.

## Following the connection

A menu often needs to show whether this machine is connecting or playing, and why it went offline.

{% tabs %}
{% tab title="Unity" %}
In plain C# or a [Play Mode test](../testing/README.md), read `PurrRunner.current.status`:

```csharp
var runner = PurrRunner.current;
if (runner == null || !runner.running || runner.state != PurrSessionState.Connected) return;
var status = runner.status;
label.text = $"Player {status.player}  {status.pingMs} ms  " +
             $"Verified {status.verifiedTick}  Predicted {status.predictedTick}";
```

`running` tells you the game is loaded and can play a match. `state` tells you whether this machine is in one. Read `status` once for each sample. To see whether the server has confirmed more ticks, wait a frame and read it again. [Status fields](#status-fields) lists what it holds.

After a refused join, read `(PurrDisconnect)status.reason` and `runner.message`.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Read `Purr.status` every frame. In C#, that is `GetNode<Node>("/root/Purr").Get("status").AsGodotDictionary()`.

| Who | `state` | `server` |
|---|---|---|
| In no match | 0 | |
| Connecting | 1 | |
| A guest who is playing | 2 | false |
| A player in a match of their own | 2 | true |

On a host, `open` tells you whether it accepts new players.

**Show an invite** when `Session.room_changed` (C# `Session.RoomChanged`) brings a code, because the host can be open before the room is ready. Hide the invite when the host closes the room. The address can stay visible until the last guest leaves.

**After you leave, or a join is refused,** you are in no match (`state` 0). The room clears, and the match's nodes go.

* Keep the menu outside the match, so it can still show the message and let the player try again.
* Handle `Session.disconnected` (C# `Session.Disconnected`) to get the reason and the message. By a later frame, the status may already describe another match.
* To let the player go on alone, call `Session.start()` (C# `Session.Start()`). The new match begins at tick 0.
* Wait for `state` 2 and a nonzero `player` before you look for the new match's objects. The new match can briefly show `state` 1.

**Leave after an important action.** An action can show on this machine while it is still on its way to the host. If a player's last action matters, wait for its verified result before you leave. Allow for a timeout or a lost connection.
{% endtab %}

{% tab title="Three.js" %}
Read `sim.status.state` to know whether the page is in a match.

| Who | `sim.status.state` | `sim.status.server` |
|---|---|---|
| In no match | `"offline"` | |
| Connecting | `"connecting"` | |
| Playing alone | `"connected"` | `true` |
| A guest who is playing | `"connected"` | `false` |

During [host migration](where-a-match-is-played/when-the-host-leaves.md), the new host can briefly be `"connecting"` again.

**When the page goes offline.** This happens after `Session.leave()` or a refused join, and leaves the page in no match. `sim.status.room` and `Session.room` both clear.

* Stop drawing the match. The last entities you displayed can still be there for a frame or more.
* Keep calling `sim.frame()`, and show the reason from `Session.onDisconnected`.
* Read `sim.status.reason` only once the page is offline. It is `"left"` by default, even while connected.
* Call `Session.start()` to play alone.

**To test this cleanup,** wait, with a deadline, for the callback and for the old player to disappear from `sim.entities(...)`. To check that the match itself processed the departure, watch for the player's removal on another connected page before you close the first browser.
{% endtab %}
{% tab title="Unreal" %}
* `GetState()` is `Offline`, `Connecting` or `Connected`.
* `IsServer()` says whether this machine runs the match. A guest is `Connected`, with `IsServer()` false.

After `Leave` or a refused join, this machine is `Offline` and the Actors stay where they were. Keep the menu outside the match, so it can show the message and let the player try again. To play alone, call `Start(FString())`.
{% endtab %}
{% endtabs %}

To show players why they were disconnected, see [Show why a join failed](who-may-join.md#show-why-a-join-failed).

## Remove players and close the match

These calls are made on the host. In a [Consensus](consensus.md) room, no player is the host.

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Call | What it does |
|---|---|
| `Session.Kick(player, message)` | Removes a player. They hear `Kicked` and your message |
| `Session.KickAll(message)` | Removes every player on another machine |
| `Session.Ban(player, message)` | Removes a player and keeps them out for the rest of the match |
| `Session.Unban(player)` | Lets a banned player join again |
| `Session.Close()` | Nobody new can join. Players already in the match stay |
| `Session.End()` | Ends the match for everyone |
{% endtab %}

{% tab title="Godot" %}
| Call | What it does |
|---|---|
| `Session.kick(player, message)` | Removes a player. They hear `KICKED` and your message |
| `Session.kick_all(message)` | Removes every player on another machine |
| `Session.ban(player, message)` | Removes a player and keeps them out for the rest of the match |
| `Session.unban(player)` | Lets a banned player join again |
| `Session.close()` | Nobody new can join. Players already in the match stay |
| `Session.end()` | Ends the match for everyone |
{% endtab %}

{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `Session.kick(player, message)` | Removes a player. They hear `"kicked"` and your message |
| `Session.kickAll(message)` | Removes every player on another machine |
| `Session.ban(player, message)` | Removes a player and keeps them out for the rest of the match |
| `Session.unban(player)` | Lets a banned player join again |
| `Session.close()` | Nobody new can join. Players already in the match stay |
| `Session.end()` | Ends the match for everyone |
{% endtab %}
{% tab title="Unreal" %}
| On `UPurrMatch` | What it does |
|---|---|
| `KickPlayer(Player, Reason)` | Removes a player. They hear `Kicked` and your reason |
| `KickAll(Reason)` | Removes every player on another machine |
| `BanPlayer(Player, Reason)` | Removes a player and keeps them out for the rest of the match |
| `UnbanPlayer(Player)` | Lets a banned player join again |
| `Close()` | Nobody new can join. Players already in the match stay |
| `EndMatch()` | Ends the match for everyone |

`Player` is an `FPlayerID`, such as an Actor's `OwnerId`.

On a machine that doesn't run the match, these do nothing. They return `false`, and the Output Log says why.
{% endtab %}
{% endtabs %}

## Set how many can play

{% tabs %}
{% tab title="Unity" %}
Write `[assembly: Settings(maxPlayers = 8)]` once, in any script. Without it, the limit is 16.
{% endtab %}

{% tab title="Godot" %}
Set **Project Settings > Cheetah > Max Players**. It is 16 unless you change it.
{% endtab %}

{% tab title="Godot C#" %}
Set **Project Settings > Cheetah > Max Players**. It is 16 unless you change it.

If the game has an assembly `Settings` attribute, set `maxPlayers` there instead. The attribute replaces the project settings, and its own default is 16. So `[assembly: Settings(tickRate = 30)]` gives you 16 players.
{% endtab %}

{% tab title="Three.js" %}
Set `purr({ maxPlayers: 8 })` in `vite.config.ts`.
{% endtab %}
{% tab title="Unreal" %}
Set **Project Settings > Plugins > PurrNet Cheetah > Max Players**. The default is 16.
{% endtab %}
{% endtabs %}

Every machine in a match needs a build with the same number. [Match settings](settings.md) has the others.

## Details

### Everyone needs the same build

A match can only be joined by a build of the same scripts and scenes. After you change something, build the game again. A refused join tells you why: see [Fix a refused join](refused-joins.md).

### Joining late

Someone who joins in the middle gets the match as it is right now. Events from before they arrived don't run on their machine. So draw anything that lasts, like an open door, from a field and not from the event that opened it.

### Level changes and returning players

Keep the current level and each player's inventory in simulated state, so they are part of the match. A scene change made outside the match affects only that machine.

{% tabs %}
{% tab title="Unity" %}
For example, `SceneManager.LoadScene` in a plain menu script loads a scene on this machine only. In a simulated command, the same call changes the scene on every machine at the end of the tick. See [Load, restart and change levels](../world/scene-loads.md).
{% endtab %}
{% endtabs %}

A new account can be given the player number of someone who left. Clear a player's personal state when they leave, and check the account before you restore saved progress. See [When a player number is reused](who-may-join.md#when-a-player-number-is-reused).

{% tabs %}
{% tab title="Three.js" %}
A dedicated server can keep the same room open after the last player leaves. Clear private grants and anything a player carried when they leave, before their seat is used again.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
### Start flags in detail

**A scene with no runner** gets one from Cheetah as you play, with no flags set. So no match starts until your code starts one. To add a runner to the scene, select that one while you play and press **Add Runner to Scene**. It is there when you stop.

**Your test room** is where the games that the flags start find each other. You set nothing. These share one:

* your editor, its clones, and the builds you run on the same computer
* a **development build** you made, on any device. Phone and web builds must be development builds, even on the same computer

The room opens in about a second, and the match starts then.

**A teammate's editor has a test room of its own,** so you can both press Play without ending up in one match. To play together, copy the **Join Code** from your runner while you play (like `K7QF2M`) and send it. They press **Leave** (or **Stop Hosting**) on their runner, paste the code in **Join Code** and press **Join**. You both need the same version of the game.

How your games meet depends on **Hosting Mode**:

* **Consensus**: nobody hosts. Whoever starts first opens the room, and everyone else joins it, in any order. If the room is running another build of the game, yours meets in a room of its own, and the Console tells you to rebuild. If the room can't open, you play alone, and the Console says why.
* **Player Hosted**: a game that joins looks on this computer first, and connects directly with no relay. If nobody hosts here, it looks for your test room on PurrNet's relay. A match with no player of the host's own waits for the first player who joins before its first tick.
* **Single Player**: no room, and no network.

**Hosting Mode**, the relay's **Region** and the linked PurrNet project are set once for the project, on the runner's Inspector or in **Project Settings > PurrNet Cheetah**. One runner can have a mode of its own, under **Advanced Settings**. Start flags and Player Hosted rooms work without a linked project. Consensus rooms work without one in the editor, but a build needs one, and tells you if it was made without it.

With Lion's `NetworkManager` in the scene, its own start flags apply and the runner's aren't used.

### Status fields

These are the fields of `PurrEmbedStatus`, in `PurrNet.Cheetah.Unity`:

| Field | What it measures |
|---|---|
| `player` | This machine's player number in the match, zero if none is assigned yet |
| `server`, `open` | Nonzero when this machine runs the server, and when the match accepts joins. A match you play alone has `server != 0` and `open == 0` |
| `verifiedTick`, `predictedTick` | Ticks confirmed by the server, and ticks run locally including prediction |
| `delayTicks`, `pingMs` | Local input delay in ticks, and the network round trip in milliseconds |
| `sentBytes`, `receivedBytes` | Bytes sent and received by the session |
| `againTicks` | Predicted ticks run again after a correction or a wrong guess |
| `repairs` | Corrections applied to the part of the world this player can see |
| `worldResends` | Replacement worlds after the first one, not counting those in `resyncs` |
| `resyncs` | Recoveries after a confirmed tick disagreed with the server, in a match where every machine holds the whole world |

In a [match with hidden state](hiding-state.md#predicting-without-a-secret), `resyncs` stays zero. If a player's machine seems to stall, compare `verifiedTick` and `worldResends` over several samples. A rise in `repairs` on its own can be normal.
{% endtab %}
{% endtabs %}

## Next

* [Relay rooms](where-a-match-is-played/relay-rooms.md): send friends a link, and link your project before you release.
* [Match settings](settings.md): the tick rate, the player limit and host migration.
* [Choose who can join](who-may-join.md): check accounts or a password.
