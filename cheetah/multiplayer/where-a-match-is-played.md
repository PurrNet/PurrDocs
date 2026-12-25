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
    public void Alone() => Session.Start();                // a match of this machine's own again, as Play starts one

    void Update()
    {
        if (PurrRunner.current != null) room.text = PurrRunner.current.room;   // what others join with
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
extends Control


func _on_host_pressed() -> void:
	Session.open(7777)                              # others can join, by its code or on UDP port 7777


func _on_join_pressed() -> void:
	Session.join(($Code as LineEdit).text)          # join the match with that code


func _on_direct_pressed() -> void:
	Session.connect_to(($Code as LineEdit).text, 7777)   # join a machine at that address, like "192.168.1.20"


func _on_leave_pressed() -> void:
	Session.leave()                                 # leave it


func _on_alone_pressed() -> void:
	Session.start()                                 # a match of this machine's own again, as Play starts one


func _process(_delta: float) -> void:
	($Room as Label).text = Session.room            # what others join with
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
    public void Alone() => Session.Start();                     // a match of this machine's own again, as Play starts one

    public override void _Process(double delta) => GetNode<Label>("Room").Text = Session.Room;   // what others join with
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
document.querySelector("#alone")!.addEventListener("click", () => Session.start());        // a match of this page's own again

function show() {
    room.textContent = Session.room;               // what others join with
    requestAnimationFrame(show);
}
requestAnimationFrame(show);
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

public:
	UFUNCTION(BlueprintCallable) void Host() { Match()->Open(); }                                // others can join, by the room code shown below
	UFUNCTION(BlueprintCallable) void JoinRoom(const FString& Code) { Match()->Join(Code); }     // join the match with that code
	UFUNCTION(BlueprintCallable) void Direct(const FString& Address) { Match()->ConnectTo(Address); }    // join a machine at that address, like "192.168.1.20"
	UFUNCTION(BlueprintCallable) void Leave() { Match()->Leave(); }                              // leave it
	UFUNCTION(BlueprintCallable) void Alone() { Match()->Start(FString()); }                     // a match of this machine's own again, as Play starts one

	virtual void NativeTick(const FGeometry& Geometry, float DeltaTime) override
	{
		Super::NativeTick(Geometry, DeltaTime);
		Room->SetText(FText::FromString(Match()->GetRoom()));    // what others join with
	}
};
```

* The calls are on `UPurrMatch`, a subsystem of the Game Instance. In a Blueprint, they are the **Purr Match** subsystem's nodes **Open**, **Join**, **Connect To**, **Leave** and **Start**.
* A C++ widget needs Unreal's UI module. Add `PublicDependencyModuleNames.Add("UMG");` to your game module's `Build.cs`.
{% endtab %}
{% endtabs %}

To try it, run the same build of the game twice:

1. In the first game, press the host button. The label shows the room code.
2. In the second game, type that code and press the join button. Both players are now in one match.

Good to know about these calls:

* **The room is empty until the match is open.** Read it every frame, as the example does, not on the line after the call.
* **Rooms are on PurrNet's relay by default.** Players can be anywhere, and nobody forwards a port. [Ways to connect players](README.md) lists the other choices.
* **You start in a match of your own.** When you press Play, nobody else is in it yet. The "alone" button starts one like that again.

{% tabs %}
{% tab title="Unity" %}
In plain C#, the room is `PurrRunner.current.room`. In a `[View]` method or an `[On<T>, Local]` handler, it is `Session.room`.

### A ready-made menu

The package's **Host and Join** sample is a menu with a Host button, a box for the code or address, a Join button and a Leave button. It uses Unity UI. In a minimal Unity 6 project, install **Unity UI** (`com.unity.ugui` 2.0.0) by package name first.

1. In the Package Manager, select **PurrNet Cheetah**, open **Samples** and import **Host and Join**.
2. Open the sample's `HostAndJoin` scene, select its `Menu` object and copy it (Ctrl+C).
3. Open your own scene, paste the menu (Ctrl+V) and save. A built player starts with your scene alone, so the menu has to be in it.
4. On your `PurrRunner`, set **Start Server Flags** and **Start Client Flags** to **None**. The game then starts alone and the menu decides.
5. Make a build, press Play in the editor and press **Host**. The menu shows the room code.
6. Start the built player, on this computer or another. Type the code and press **Join**.

Until you link a PurrNet project (**Project Settings > PurrNet Cheetah**), rooms are on PurrNet's shared test relay. It is not for a released game.

### Start flags, for testing

A `PurrRunner` can host or join when the game starts, so you can test two players with no menu. Add one with **GameObject > PurrNet Cheetah > Runner**. A new runner already works: the editor hosts, and clones and built players join it.

Two fields decide this:

* **Start Server Flags** says where the game hosts and plays. It starts with **Editor** and **Server Build**.
* **Start Client Flags** says where the game joins. It starts with **Editor**, **Clone** and **Client Build**. If both fields name the same place, the game hosts there.

| Flag | Where it applies |
| --- | --- |
| **Editor** | The editor, when you press Play |
| **Clone** | Another editor on a copy of the project (ParrelSync, Multiplayer Play Mode) |
| **Client Build** | A built player with a window |
| **Server Build** | A server build, or a built player run with `-batchmode` |

They work like the start flags of Lion's `NetworkManager`. `Session.Open`, `Session.Join` and `Session.Connect` work whatever the flags say.

{% hint style="warning" %}
Before you release, set both fields to **None** or remove the runner. Every player's build has the same Room Name, so with the flags on they would all go to one room. Without them, `Session.Open()` gives each game its own code.
{% endhint %}

[Start flags in detail](#start-flags-in-detail) explains how the games find each other.

### See what the match is doing

* **The runner's Inspector** says how this editor starts when you press Play: as a **HOST**, a **CLIENT**, in **CONSENSUS** or **ALONE**. In Play, it shows the room's code and buttons to host, join and leave.
* **The editor's main toolbar** shows the same, with **S** to host and **C** to join.
* **Any object of the match** shows its **Owner** under its name when you select it in Play.
* **Cheetah Statistics** (**Add Component > PurrNet Cheetah**) shows ping, upload and download, ticks simulated again and desyncs on the screen. It works in builds too.
{% endtab %}

{% tab title="Godot / Godot C#" %}
A guest can read the code it joined in `Session.room` (C# `Session.Room`) once it is connected, so the same label works on both sides. A solo match can have an empty code.

A join call that succeeded can still be waiting for the host. See [Following the connection](#following-the-connection).
{% endtab %}

{% tab title="Three.js" %}
A page joins by room code. If you start a join yourself, call `await Simulation.load(game)` before `Session.join(code)`.
{% endtab %}
{% tab title="Unreal" %}
**From a menu level.** `Open` and `Join` also work in a level with no simulated Actors. They wait for the level your menu opens next, and its match starts in that room:

1. Call `Match()->Open()`.
2. Call `UGameplayStatics::OpenLevel(this, TEXT("Arena"))`.

`Leave` takes the first call back.

**To test without a menu:** in **Project Settings > Plugins > PurrNet Cheetah**, under **Testing**, tick **Editor** in **Start Server Flags** and **Standalone Game** in **Start Client Flags**. Press Play, then pick **Standalone Game** in the menu beside it. Both windows are in one match. Clear the flags before you release.
{% endtab %}
{% endtabs %}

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

`running` tells you the game has started. `state` tells you about the connection. Read `status` once for each sample. To see whether the server has confirmed more ticks, wait a frame and read it again. [Status fields](#status-fields) lists what it holds.

After a refused join, read `(PurrDisconnect)status.reason` and `runner.message`.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Read `Purr.status` every frame. In C#, that is `GetNode<Node>("/root/Purr").Get("status").AsGodotDictionary()`.

| Who | `state` | `server` |
|---|---|---|
| Offline | 0 | |
| Connecting | 1 | |
| A guest who is playing | 2 | false |
| A solo player | 2 | true |

On a host, `open` tells you whether it accepts new players.

**Show an invite.** Wait until `open` is true and `Session.room` (C# `Session.Room`) is not empty, because the host can be open before the room is ready. Hide the invite when the host closes the room. The address can stay visible until the last guest leaves.

**Go back to solo.** `Session.leave()` (C# `Session.Leave()`) starts a new solo match for you, with you as host and the tick back at 0. Don't call start as well. The old room clears at once. Wait for `state` 2 and a nonzero `player` before you use the new player, because the new match can briefly show `state` 1.

**Handle a refused join.** You are then offline (`state` 0), and your old solo match is gone.

* Keep the menu outside the match, so it can still show the message and let the player try again.
* Handle `Session.disconnected` (C# `Session.Disconnected`) to get the reason and the message. By a later frame, the status may already describe another match.
* To play solo again after a refusal such as Full or Closed, call `Session.start()` (C# `Session.Start()`) from that handler. Skip the call when the reason is Left, because leaving already starts a match.
* Wait for `state` 2 before you look for the new match's objects.

**Leave after an important action.** An action can show on this machine while it is still on its way to the host. If a player's last action matters, wait for its verified result before you leave. Allow for a timeout or a lost connection.
{% endtab %}

{% tab title="Three.js" %}
Read `sim.status.state` to know whether the page is connected.

| Who | `sim.status.state` | `sim.status.server` |
|---|---|---|
| Connecting | `"connecting"` | |
| Playing solo | `"connected"` | `true` |
| A guest who is playing | `"connected"` | `false` |

During [host migration](where-a-match-is-played/when-the-host-leaves.md), the new host can briefly be `"connecting"` again.

**When the page goes offline.** This happens after `Session.leave()` or a refused join. `sim.status.room` and `Session.room` both clear.

* Stop drawing the match. The last entities you displayed can still be there for a frame or more.
* Keep calling `sim.frame()`, and show the reason from `Session.onDisconnected`.
* Read `sim.status.reason` only once the page is offline. It is `"left"` by default, even while connected.
* Call `Session.start()` to play solo again.

**To test this cleanup,** wait, with a deadline, for the callback and for the old player to disappear from `sim.entities(...)`. To check that the match itself processed the departure, watch for the player's removal on another connected page before you close the first browser.
{% endtab %}
{% tab title="Unreal" %}
* `GetState()` is `Offline`, `Connecting` or `Connected`.
* `IsServer()` says whether this machine runs the match. A guest is `Connected`, with `IsServer()` false.

After `Leave` or a refused join, this machine is `Offline` and the Actors stay where they were. Keep the menu outside the match, so it can show the message and let the player try again. To play alone again, call `Start(FString())`.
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

**A scene with no runner** gets one from Cheetah, with neither flag set, so it starts alone. To add that runner to the scene, select it while you play and press **Add Runner to Scene**. It is there when you stop.

**Room Name** is how the games find each other. A new runner has one filled in, and it is the same in every copy and every build of the project. So a build finds your editor, on this computer or someone else's. With no name, games only meet on this computer.

What happens next depends on **Hosting Mode**:

* **Player Hosted**: a game that joins looks on this computer first, and connects directly with no relay. If nobody hosts here, it joins the room of that name on PurrNet's relay. One player can host the name at a time. If someone else has it, the Console tells you, and you still host for this computer.
* **Consensus**: nobody hosts. Whoever starts first opens the room, and everyone else joins it, in any order. If the room is running another build of the game, yours meets in a room of its own, and the Console tells you to rebuild.

Teammates who test at the same time share the name too. To stay apart, give your runner another name.

**Hosting Mode**, the relay's **Region** and the linked PurrNet project are set once for the project, in **Project Settings > PurrNet Cheetah**. Start flags and Player Hosted rooms work without a linked project. Consensus rooms work without one in the editor, but a build needs one, and tells you if it was made without it.

With Lion's `NetworkManager` in the scene, its own start flags apply and the runner's aren't used.

### Status fields

These are the fields of `PurrEmbedStatus`, in `PurrNet.Cheetah.Unity`:

| Field | What it measures |
|---|---|
| `player` | This machine's player number in the match, zero if none is assigned yet |
| `server`, `open` | Nonzero when this machine runs the server, and when the match accepts joins. Solo play has `server != 0` and `open == 0` |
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
