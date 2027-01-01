---
description: Every call and event of the session. Join by address, kick players, and show who joins, why a match ended and the ping.
---

# Session: all calls and events

Start with [Host, join and leave](../where-a-match-is-played.md), which shows how to write a menu. This page is for looking things up.

## Calls

{% tabs %}
{% tab title="Unity" %}
| Write | What it does |
|---|---|
| `Session.OpenAsync()` | Opens a room that others can join with its code |
| `Session.JoinAsync(code)` | Joins the room with that code |
| `Session.ConnectAsync(address)` | Joins a machine by its address, such as `192.168.1.20`. See [Play on a local network](your-own-network.md) |
| `Session.Start()` | Starts a match for one player |
| `Session.Leave()` | Leaves the match |
| `PurrRunner.current.room` | The code of the room you are in, for example to show it as an invite |

`PurrRunner.current` is `null` when no match is running. `Session.Open()`, `Session.Join(code)` and `Session.Connect(address)` do the same without waiting.
{% endtab %}
{% tab title="Godot" %}
| Write | What it does |
|---|---|
| `Session.open_async()` | Opens a room that others can join with its code |
| `Session.join_async(code)` | Joins the room with that code |
| `Session.connect_to_async(address)` | Joins a machine by its address, such as `192.168.1.20`. See [Play on a local network](your-own-network.md) |
| `Session.start()` | Starts a match for one player |
| `Session.leave()` | Leaves the match |
| `Session.room` | The code of the room you are in, for example to show it as an invite |

`Session.open()`, `Session.join(code)` and `Session.connect_to(address, port)` do the same without waiting.
{% endtab %}
{% tab title="Godot C#" %}
| Write | What it does |
|---|---|
| `Session.OpenAsync()` | Opens a room that others can join with its code |
| `Session.JoinAsync(code)` | Joins the room with that code |
| `Session.ConnectToAsync(address)` | Joins a machine by its address, such as `192.168.1.20`. See [Play on a local network](your-own-network.md) |
| `Session.Start()` | Starts a match for one player |
| `Session.Leave()` | Leaves the match |
| `Session.Room` | The code of the room you are in, for example to show it as an invite |

`Session.Open()`, `Session.Join(code)` and `Session.ConnectTo(address, port)` do the same without waiting.
{% endtab %}
{% tab title="Three.js" %}
| Write | What it does |
|---|---|
| `Session.open()` | Opens a room that others can join with its code |
| `Session.join(code)` | Joins the room with that code |
| `Session.start()` | Starts a match for one player |
| `Session.leave()` | Leaves the match |
| `Session.room` | The code of the room you are in, for example to show it as an invite |
{% endtab %}
{% tab title="Unreal" %}
| Write | What it does |
|---|---|
| `Open(Done)` | Opens a room that others can join with its code |
| `Join(Code, Done)` | Joins the room with that code |
| `ConnectTo(Address, 7777, Done)` | Joins a machine by its address, such as `192.168.1.20`. See [Play on a local network](your-own-network.md) |
| `Start(FString())` | Starts a match for one player |
| `Leave()` | Leaves the match |
| `GetRoom()` | The code of the room you are in, for example to show it as an invite |

They are on `UPurrMatch`, a subsystem of the Game Instance. `Done` is optional. In a Blueprint, use the nodes of the **Purr Match** subsystem.
{% endtab %}
{% endtabs %}

If the player presses Join again before the first join is done, the first one ends with the reason "left".

## The result

A join that fails doesn't throw an exception. You get a result that says why:

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
| Write | What it is |
|---|---|
| `result.ok` | `true` if it worked |
| `result.message` | Why it failed, in words that you can show to the player |
| `result.reason` | Why it failed, for your code. See [all the reasons](#show-why-the-match-ended) |
| `result.room` | The room's code. It is empty for a match without a room |

In Godot C#, they start with a capital: `result.Ok`.
{% endtab %}
{% tab title="Unreal" %}
| Write | What it is |
|---|---|
| `Result.bOk` | True if it worked |
| `Result.Message` | Why it failed, in words that you can show to the player |
| `Result.Reason` | Why it failed, for your code. See [all the reasons](#show-why-the-match-ended) |
| `Result.Room` | The room's code. It is empty for a match without a room |
{% endtab %}
{% endtabs %}

## Events

This label shows a message when someone joins or leaves:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class JoinMessages : MonoBehaviour
{
    public Text line;

    void OnEnable()
    {
        Session.PlayerJoined += Joined;
        Session.PlayerLeft += Left;
    }

    void OnDisable()
    {
        Session.PlayerJoined -= Joined;
        Session.PlayerLeft -= Left;
    }

    void Joined(PlayerID player) => line.text = $"Player {player} joined";
    void Left(PlayerID player) => line.text = $"Player {player} left";
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="join_messages.gd" %}
```gdscript
extends Label


func _ready() -> void:
	Session.player_joined.connect(func(player: int) -> void:
		text = "Player %d joined" % player)
	Session.player_left.connect(func(player: int) -> void:
		text = "Player %d left" % player)
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="JoinMessages.cs" %}
```csharp
public partial class JoinMessages : Label
{
    public override void _Ready()
    {
        Session.PlayerJoined += Joined;
        Session.PlayerLeft += Left;
    }

    public override void _ExitTree()
    {
        Session.PlayerJoined -= Joined;
        Session.PlayerLeft -= Left;
    }

    void Joined(PlayerID player) => Text = $"Player {player} joined";
    void Left(PlayerID player) => Text = $"Player {player} left";
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="join_messages.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const line = document.querySelector("#messages")!;

Session.onPlayerJoined(player => { line.textContent = `Player ${player} joined`; });
Session.onPlayerLeft(player => { line.textContent = `Player ${player} left`; });
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="JoinMessagesWidget.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "PurrMatch.h"
#include "JoinMessagesWidget.generated.h"

UCLASS()
class UJoinMessagesWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	virtual void NativeConstruct() override
	{
		Super::NativeConstruct();
		UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
		Match->OnPlayerJoined.AddUniqueDynamic(this, &UJoinMessagesWidget::Joined);
		Match->OnPlayerLeft.AddUniqueDynamic(this, &UJoinMessagesWidget::Left);
	}

	UFUNCTION() void Joined(FPlayerID Player) { Line->SetText(FText::FromString(TEXT("A player joined"))); }
	UFUNCTION() void Left(FPlayerID Player) { Line->SetText(FText::FromString(TEXT("A player left"))); }
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

You can listen to these from any ordinary script:

{% tabs %}
{% tab title="Unity" %}
| Event | When |
|---|---|
| `Session.Connected` | This machine started or joined a match |
| `Session.PlayerJoined` | Another player joined after you |
| `Session.PlayerLeft` | Another player left |
| `Session.RoomChanged` | The room got its code. The code is empty when nobody can join any more |
| `Session.HostChanged` | The host left, and another player is the host now. The value is `true` if it's you |
| `Session.Disconnected` | This machine left the match, was kicked or couldn't join. See [Show why the match ended](#show-why-the-match-ended) |
{% endtab %}

{% tab title="Godot" %}
| Event | When |
|---|---|
| `Session.connected` | This machine started or joined a match |
| `Session.player_joined` | Another player joined after you |
| `Session.player_left` | Another player left |
| `Session.room_changed` | The room got its code. The code is empty when nobody can join any more |
| `Session.host_changed` | The host left, and another player is the host now. The value is `true` if it's you |
| `Session.disconnected` | This machine left the match, was kicked or couldn't join. See [Show why the match ended](#show-why-the-match-ended) |
{% endtab %}

{% tab title="Godot C#" %}
| Event | When |
|---|---|
| `Session.Connected` | This machine started or joined a match |
| `Session.PlayerJoined` | Another player joined after you |
| `Session.PlayerLeft` | Another player left |
| `Session.RoomChanged` | The room got its code. The code is empty when nobody can join any more |
| `Session.HostChanged` | The host left, and another player is the host now. The value is `true` if it's you |
| `Session.Disconnected` | This machine left the match, was kicked or couldn't join. See [Show why the match ended](#show-why-the-match-ended) |
{% endtab %}

{% tab title="Three.js" %}
| Event | When |
|---|---|
| `Session.onConnected(f)` | This machine started or joined a match |
| `Session.onPlayerJoined(f)` | Another player joined after you |
| `Session.onPlayerLeft(f)` | Another player left |
| `Session.onRoomChanged(f)` | The room got its code. The code is empty when nobody can join any more |
| `Session.onHostChanged(f)` | The host left, and another player is the host now. The value is `true` if it's you |
| `Session.onDisconnected(f)` | This machine left the match, was kicked or couldn't join. See [Show why the match ended](#show-why-the-match-ended) |

Each `on...` returns a function that you can call to stop listening.
{% endtab %}

{% tab title="Unreal" %}
| Event | When |
|---|---|
| `OnConnected` | This machine started or joined a match |
| `OnPlayerJoined` | Another player joined after you |
| `OnPlayerLeft` | Another player left |
| `OnRoomChanged` | The room got its code. The code is empty when nobody can join any more |
| `OnHostChanged` | The host left, and another player is the host now. The value is `true` if it's you |
| `OnDisconnected` | This machine left the match, was kicked or couldn't join. See [Show why the match ended](#show-why-the-match-ended) |

They are on `UPurrMatch`. In a Blueprint, get the **Purr Match** subsystem and use **Bind Event to On Player Joined** and the others.
{% endtab %}
{% endtabs %}

In a [Consensus](../consensus.md) room, nobody is the host, so the host never changes.

In simulated code, use [the match's own events](../../simulated-code/events/built-in-events.md) instead.

## Show why the match ended

When you leave a match, are kicked, or can't join, you can show why:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class WhyItEnded : MonoBehaviour
{
    public Text line;

    void OnEnable() => Session.Disconnected += Ended;
    void OnDisable() => Session.Disconnected -= Ended;

    void Ended(DisconnectReason reason, string message)
    {
        if (reason == DisconnectReason.Left) return;   // the player left
        line.text = string.IsNullOrEmpty(message) ? "The match ended." : message;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="why_it_ended.gd" %}
```gdscript
extends Label


func _ready() -> void:
	Session.disconnected.connect(_on_ended)


func _on_ended(reason: Session.Reason, message: String) -> void:
	if reason == Session.Reason.LEFT:
		return    # the player left
	text = "The match ended." if message == "" else message
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="WhyItEnded.cs" %}
```csharp
public partial class WhyItEnded : Label
{
    public override void _Ready() => Session.Disconnected += Ended;
    public override void _ExitTree() => Session.Disconnected -= Ended;

    void Ended(DisconnectReason reason, string message)
    {
        if (reason == DisconnectReason.Left) return;   // the player left
        Text = string.IsNullOrEmpty(message) ? "The match ended." : message;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="why_it_ended.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const line = document.querySelector("#line")!;

Session.onDisconnected(({ reason, message }) => {
    if (reason === "left") return;   // the player left
    line.textContent = message || "The match ended.";
});
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
Add this to `UJoinMessagesWidget`, and in `NativeConstruct` call `Match->OnDisconnected.AddUniqueDynamic(this, &UJoinMessagesWidget::Ended);`:

```cpp
UFUNCTION() void Ended(EPurrDisconnectReason Reason, const FString& Message)
{
	if (Reason == EPurrDisconnectReason::Left) return;   // the player left
	const FString Text = Message.IsEmpty() ? TEXT("The match ended.") : Message;
	Line->SetText(FText::FromString(Text));
}
```
{% endtab %}
{% endtabs %}

These are all the reasons:

{% tabs %}
{% tab title="Unity / Godot C# / Unreal" %}
| Reason | What happened |
|---|---|
| `Left` | This player left |
| `TimedOut` | The host didn't answer, or stopped answering |
| `WrongBuild` | The host has another build of the game. The message says [what differs](../refused-joins.md#different-simulation) |
| `ServerLeft` | The host left, and the match ended |
| `Failed` | The match couldn't start, or nobody has a room with that code |
| `Ended` | The match ended for everyone |
| `Kicked`, `Banned` | The host removed this player. The message is what the host wrote |
| `Full` | There's no free place |
| `Closed` | The host closed the match to new players |
| `Denied` | The host's [check of who joins](../who-may-join.md) refused this player. The message is what the check answered |
{% endtab %}

{% tab title="Godot" %}
| Reason | What happened |
|---|---|
| `LEFT` | This player left |
| `TIMED_OUT` | The host didn't answer, or stopped answering |
| `WRONG_BUILD` | The host has another build of the game. The message says [what differs](../refused-joins.md#different-simulation) |
| `SERVER_LEFT` | The host left, and the match ended |
| `FAILED` | The match couldn't start, or nobody has a room with that code |
| `ENDED` | The match ended for everyone |
| `KICKED`, `BANNED` | The host removed this player. The message is what the host wrote |
| `FULL` | There's no free place |
| `CLOSED` | The host closed the match to new players |
| `DENIED` | The host's [check of who joins](../who-may-join.md) refused this player. The message is what the check answered |
{% endtab %}

{% tab title="Three.js" %}
| Reason | What happened |
|---|---|
| `"left"` | This player left |
| `"timed-out"` | The host didn't answer, or stopped answering |
| `"wrong-build"` | The host has another build of the game. The message says [what differs](../refused-joins.md#different-simulation) |
| `"server-left"` | The host left, and the match ended |
| `"failed"` | The match couldn't start, or nobody has a room with that code |
| `"ended"` | The match ended for everyone |
| `"kicked"`, `"banned"` | The host removed this player. The message is what the host wrote |
| `"full"` | There's no free place |
| `"closed"` | The host closed the match to new players |
| `"denied"` | The host's [check of who joins](../who-may-join.md) refused this player. The message is what the check answered |
{% endtab %}
{% endtabs %}

* **After a refused join, you're in no match.** To let the player play alone, start one.
* **When you start or join another match,** the old one ends without this event. So your label keeps its text.

## Remove players and close the match

Only the host can call these. In a [Consensus](../consensus.md) room, nobody is the host.

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Write | What it does |
|---|---|
| `Session.Kick(player, message)` | Removes a player. They get your message |
| `Session.KickAll(message)` | Removes everyone except you |
| `Session.Ban(player, message)` | Removes a player, who can't join this match again |
| `Session.Unban(player)` | Lets a banned player join again |
| `Session.Close()` | Stops new players from joining. The others stay |
| `Session.End()` | Ends the match for everyone |
{% endtab %}

{% tab title="Godot" %}
| Write | What it does |
|---|---|
| `Session.kick(player, message)` | Removes a player. They get your message |
| `Session.kick_all(message)` | Removes everyone except you |
| `Session.ban(player, message)` | Removes a player, who can't join this match again |
| `Session.unban(player)` | Lets a banned player join again |
| `Session.close()` | Stops new players from joining. The others stay |
| `Session.end()` | Ends the match for everyone |
{% endtab %}

{% tab title="Three.js" %}
| Write | What it does |
|---|---|
| `Session.kick(player, message)` | Removes a player. They get your message |
| `Session.kickAll(message)` | Removes everyone except you |
| `Session.ban(player, message)` | Removes a player, who can't join this match again |
| `Session.unban(player)` | Lets a banned player join again |
| `Session.close()` | Stops new players from joining. The others stay |
| `Session.end()` | Ends the match for everyone |
{% endtab %}
{% tab title="Unreal" %}
| Write | What it does |
|---|---|
| `KickPlayer(Player, Reason)` | Removes a player. They get your message |
| `KickAll(Reason)` | Removes everyone except you |
| `BanPlayer(Player, Reason)` | Removes a player, who can't join this match again |
| `UnbanPlayer(Player)` | Lets a banned player join again |
| `Close()` | Stops new players from joining. The others stay |
| `EndMatch()` | Ends the match for everyone |

`Player` is an `FPlayerID`, such as an Actor's `OwnerId`.

On a machine that isn't the host, these do nothing. They return `false`, and the Output Log says why.
{% endtab %}
{% endtabs %}

## Connection status

{% tabs %}
{% tab title="Unity" %}
This label shows the ping:

```csharp
public class Ping : MonoBehaviour
{
    public Text line;

    void Update()
    {
        var runner = PurrRunner.current;   // null when no match is running
        if (runner != null) line.text = runner.ping + " ms";
    }
}
```

The ping is 0 on the host, and when you play alone. To see it without code, add **Cheetah Statistics** (**Add Component > PurrNet Cheetah**) to an object in your scene.

For more numbers, read `runner.status`:

| Field | What it is |
|---|---|
| `player` | This player's number, or 0 if they don't have one yet |
| `server`, `open` | Not 0 when this machine is the server, and when others can join |
| `verifiedTick`, `predictedTick` | The last tick that the server confirmed, and the last tick that this machine predicted |
| `delayTicks`, `pingMs` | The input delay in ticks, and the ping in milliseconds |
| `sentBytes`, `receivedBytes` | Bytes sent and received |
| `againTicks` | Ticks simulated again after a wrong guess |
| `repairs` | Corrections of what this player can see |
| `worldResends` | How often this machine got the whole match again, not counting `resyncs` |
| `resyncs` | How often this machine disagreed with the server and was corrected |

In a [match with hidden state](../hiding-state.md), `resyncs` stays zero. If a player's machine seems to stall, compare `verifiedTick` and `worldResends` over several samples. A rise in `repairs` on its own can be normal.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Read `Purr.status` every frame. In C#, that is `GetNode<Node>("/root/Purr").Get("status").AsGodotDictionary()`.

| This machine | `state` | `server` |
|---|---|---|
| Isn't in a match | 0 | |
| Is connecting | 1 | |
| Is a guest in a match | 2 | false |
| Is the host, or plays alone | 2 | true |

`ping_ms` is the ping. On the host, `open` says if new players can join.

**After you leave, or a join is refused,** the match's nodes are removed. Keep your menu outside the match, so that it can show the message and let the player try again.

**If a player's last action matters,** wait until the server confirms it before you call `leave`. Otherwise it can get lost on the way.
{% endtab %}
{% tab title="Three.js" %}
| This page | `sim.status.state` | `sim.status.server` |
|---|---|---|
| Isn't in a match | `"offline"` | |
| Is connecting | `"connecting"` | |
| Is a guest in a match | `"connected"` | `false` |
| Is the host, or plays alone | `"connected"` | `true` |

**When the page goes offline,** stop drawing the match, because the last objects can stay for a frame or more. Keep calling `sim.frame()`, and show the reason that `Session.onDisconnected` gives you. `sim.status.reason` only means something while the page is offline.
{% endtab %}
{% tab title="Unreal" %}
| Write | What it is |
|---|---|
| `GetState()` | `Offline`, `Connecting` or `Connected` |
| `IsServer()` | True if this machine is the host, or plays alone |
| `GetTick()` | How many ticks the match has run |

After you leave, or a join is refused, the Actors stay where they were. Keep your menu outside the match, so that it can show the message and let the player try again.
{% endtab %}
{% endtabs %}

## Good to know

* **A new player can get the number of someone who left.** So clear what you store for a player when they leave. See [When a player number is reused](../who-may-join/details.md#when-a-player-number-is-reused).

{% tabs %}
{% tab title="Unity" %}
* **A menu that loads a scene does it on this machine only.** To change the level for everyone, load the scene in simulated code. See [Load, restart and change levels](../../world/scene-loads.md).
{% endtab %}
{% endtabs %}
