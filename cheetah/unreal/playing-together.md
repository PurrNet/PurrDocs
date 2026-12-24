---
description: Host, join and leave a Cheetah match in Unreal with the PurrMatch subsystem, from C++ or Blueprint, and check who may join.
---

# Hosting and joining

In Unreal, the match a game runs belongs to its game instance, through the **PurrMatch** subsystem (`UPurrMatch`). When you press Play in a level with simulated Actors, it starts a match on this machine, with you as its host. From there, your menu or HUD calls the subsystem to let others in, to join someone else's match by its room code, or to leave.

All of this is this machine's code: a button, a widget, a HUD. It isn't simulated code, and it changes nothing in the match itself.

[Where a match is played](../multiplayer/where-a-match-is-played.md) explains rooms, hosts and joining for every engine. This page is what's specific to Unreal.

## Open, join and leave

Get the subsystem from the game instance, in C++ or with Blueprint's **Get Game Instance Subsystem** node:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Open();               // lets others in: show them Match->GetRoom()
Match->Join(TEXT("CODE"));   // on a friend's machine
```

* **`Open()`** opens a room on PurrNet's relay and starts a new match in it, which goes on when any player leaves ([Consensus](../multiplayer/consensus.md)). With **Hosting Mode** on **Player Hosted**, it lets others join the match you're in. Once the relay answers, **`GetRoom()`** gives the room's code, which you show to others. `Open` returns `false` where it can't open the match, for example where no match runs on this machine: the Arena takes that to mean another player runs it.
* **`Join(Code)`** leaves this match for the one in the room with that code.
* **`Leave()`** leaves the match this machine is in.
* **`Close()`** lets no more machines join. Those in the match stay.

The Arena sample's HUD is a panel with a button for each. These are its handlers:

{% code title="ArenaHud.cpp" %}
```cpp
UPurrMatch* AArenaHud::Match() const
{
	return GetGameInstance()->GetSubsystem<UPurrMatch>();
}

void AArenaHud::Open()
{
	Problem.Reset();
	bOpened = Match()->Open();
	if (!bOpened) Problem = TEXT("Only the player who runs the match can open it.");
}

void AArenaHud::Join(const FString& Code)
{
	Problem.Reset();
	if (Code.TrimStartAndEnd().IsEmpty()) Problem = TEXT("Paste a friend's room code first.");
	else if (Match()->Join(Code.TrimStartAndEnd())) bOpened = false;
}

void AArenaHud::Leave()
{
	Problem.Reset();
	bOpened = false;
	Match()->Leave();
}
```
{% endcode %}

Both machines need the same build of the game. A join from a different build is refused, with a message that says what differs.

## Following the connection

The subsystem tells you where this machine is:

| Member | What it says |
|---|---|
| `GetState()` | `EPurrSessionState::Offline` (in no match), `Connecting` (waiting for the server, then for its world) or `Connected` (playing) |
| `GetRoom()` | The room's code, empty until there is a room |
| `IsServer()` | Whether this machine runs the match's server |
| `IsRunning()` | Whether a match runs here at all |
| `GetTick()` | The ticks the match has run, predicted ones included |
| `OnDisconnected` | An event: this machine left a match, was sent out of it, or failed to join one |

The Arena shows them in its panel:

{% code title="ArenaHud.cpp" %}
```cpp
void AArenaHud::Disconnected(EPurrDisconnectReason Reason, const FString& Message)
{
	bOpened = false;
	if (Reason != EPurrDisconnectReason::Left) Problem = Message;
}

FString AArenaHud::Status() const
{
	if (!Problem.IsEmpty()) return Problem;
	const FString Room = Match()->GetRoom();
	if (!Room.IsEmpty()) return TEXT("Room ") + Room;
	if (bOpened) return TEXT("Opening a room...");
	switch (Match()->GetState())
	{
	case EPurrSessionState::Connecting: return TEXT("Connecting...");
	case EPurrSessionState::Connected: return TEXT("WASD to move, Space to shoot");
	default: return TEXT("In no match. Join a friend, or press Play again.");
	}
}
```
{% endcode %}

It listens in `BeginPlay`, with `Match()->OnDisconnected.AddDynamic(this, &AArenaHud::Disconnected);`. The handler is a `UFUNCTION()`, as a dynamic delegate needs. In a Blueprint, bind to **On Disconnected** on the subsystem.

`OnDisconnected` gives a reason and a message you can show the player as it is:

| Reason | What happened |
|---|---|
| `Left` | This machine left |
| `TimedOut` | The server stopped answering, or never did |
| `WrongBuild` | The server runs another build of the game. The message says what differs |
| `ServerLeft` | The server's machine left, which ended the match |
| `Failed` | It couldn't start: no network, a port in use, an address that isn't one, a room nobody has |
| `Ended` | The match ended |
| `Kicked` | The server sent it away, with a message |
| `Banned` | The same, and it's kept out for the rest of the match |
| `Full` | The match, or the server, has no room left |
| `Closed` | The match takes no new players |
| `Denied` | Who this player is wasn't accepted |

## Sending a command from the HUD

A HUD changes the match the way any of this machine's code does: with a command. The Arena's **Restart** button sends the arena's `Restart` command:

{% code title="ArenaHud.cpp" %}
```cpp
void AArenaHud::Restart()
{
	for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
}
```
{% endcode %}

`Restart` is declared `COMMAND(WithSender) void Restart(FPlayerID Sender);` in the arena, so any player may send it. The match fills in `Sender` itself ([Commands and ownership](../simulated-code/commands.md)).

## Your own network: joining by address

To join a machine directly, without the relay, use `ConnectTo`:

```cpp
Match->ConnectTo(TEXT("192.168.1.20"), 7777);   // a player's own match, opened with Open(7777)
```

* **`Open(Port)`** listens on that port as well as opening a room. 0, or no port, is the default.
* **`ConnectTo(Address, Port)`** leaves this match for the one at that address. The port is 7777 if you leave it out.
* `OnDisconnected` says if it fails.

## A dedicated server

Because the match isn't Unreal's, its server needs no Unreal: Cheetah builds it as a small program of its own that runs with no window, and your Unreal game joins it.

1. Open the level whose match the server runs.
2. Choose **Tools > PurrNet > Build Dedicated Server**, then **For Packaged Games...** or **For Play in the Editor...** (each also has an **on Linux** entry).
3. Pick where the program goes. It's named `<project>-server` by default.

Start it where players can reach it, with the options of [a dedicated server](../multiplayer/where-a-match-is-played/dedicated-servers.md#start-the-server), such as `--port 7777` and `--anonymous`. Then join a match on it from the game, with `/0` after the address to have the server make a match, or `/` and a match's number to join one:

```cpp
Match->ConnectTo(TEXT("203.0.113.5/0"), 7777);   // match 0: the server makes one
```

* A server is of one level: the one open when you built it. A game joins it while that level plays.
* It's joined only by games built the same way: **For Packaged Games** is a release build, **For Play in the Editor** a development one. The other is refused when it joins, and `OnDisconnected` says why.
* A level with no simulated Actor has no match to build a server of, and the Output Log says so.

## Who may join

By default, anyone who has the game may join a match they have the code of. To check who joins (a Steam ticket, a password, an account of your own), write a class that derives from `UMatchAuthenticator`, in C++ or as a Blueprint, and name it in **Project Settings > Plugins > PurrNet Cheetah > Authenticator**.

It has two events, and answers each by calling a function, so it may answer later, from an HTTP request's callback, within 30 seconds:

* **`GetClientPayload`** runs on the machine that joins. Answer with **`SendPayload(Payload)`**, up to 4,096 bytes of text that prove who its player is, or **`FailPayload(Message)`** if there's nothing to send.
* **`ValidateClientPayload(Payload, Player)`** runs on the machine that hosts. Answer with **`Accept(Player, Account)`**, or **`Deny(Player, Message)`** with a message of up to 255 bytes that the player is shown. The payload comes from another machine, so trust nothing in it.

```cpp
UCLASS()
class UWordAuthenticator : public UMatchAuthenticator
{
	GENERATED_BODY()

public:
	virtual void GetClientPayload_Implementation() override;
	virtual void ValidateClientPayload_Implementation(const FString& Payload, FJoiningPlayer Player) override;

	static FString Word;   // What this machine's player says. Empty: it has nothing to say
};
```

```cpp
void UWordAuthenticator::GetClientPayload_Implementation()
{
	if (Word.IsEmpty()) FailPayload(TEXT("Say a word, then join."));
	else SendPayload(Word);
}

void UWordAuthenticator::ValidateClientPayload_Implementation(const FString& Payload, FJoiningPlayer Player)
{
	if (Payload == TEXT("sesame")) Accept(Player, TEXT("player-1"));
	else Deny(Player, Payload + TEXT(" isn't the word."));
}
```

* `Account` must be unique to the player and never change, like a Steam ID. A player who joins again with the same account gets their place back. `Accept` with no account is an error, and the player is denied.
* The player who opens the match is checked too.
* A player who is turned away hears `OnDisconnected` with `Denied` and your message.
* A class that can't be loaded, or is abstract, lets nobody in, rather than anyone. The Output Log says so as the match starts.

In a Blueprint, make a class under **Match Authenticator**, implement **Get Client Payload** and **Validate Client Payload**, and answer with **Send Payload**, **Fail Payload**, **Accept** and **Deny**.

[Who may join a match](../multiplayer/who-may-join.md) explains how the check works in every engine.

## Your project key

Until you set your PurrNet project's key in **Project Settings > Plugins > PurrNet Cheetah > Project Key**, rooms are on PurrNet's shared test relay, which isn't for a released game.

{% hint style="info" %}
Not available in Unreal yet:

* Linking a PurrNet project from the editor: paste its key in Project Settings.
* A transport of your own for the host.
* Your authenticator on a dedicated server, which has no Unreal to run it. Building the server warns of this: start it with `--authenticator "<command>"`, a program of yours that checks who joins, or with `--anonymous`.
* One server for several levels, and building a server from the command line.
* One match that goes on when the level changes: opening another level ends the match.
{% endhint %}

## Good to know

* `Start(Folder)` and `Stop()` start and end the match by hand, for a test or a tool. The editor's Play does this for you. After `Stop`, the Actors that showed the match stay, and follow it no more.

## Next

* [Commands and ownership](../simulated-code/commands.md): what a player may ask of the match.
* [The console and dev commands](console.md): looking at the network and the match while you play.
