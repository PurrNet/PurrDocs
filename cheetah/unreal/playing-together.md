---
description: Host, join and leave a Cheetah match in Unreal, from C++ or Blueprint, and check who may join.
---

# Host and join in Unreal

One player opens a match and gets a room code. Friends type the code to join. You call this from your menu or HUD:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Open();               // lets others in: show them Match->GetRoom()
Match->Join(TEXT("CODE"));   // on a friend's machine
```

The **PurrMatch** subsystem (`UPurrMatch`) has the calls. `Open` starts a match if this machine is in none. In a Blueprint, get it with the **Get Game Instance Subsystem** node.

All of this is local code: a button, a widget, a HUD. It isn't simulated code, and it changes nothing in the match itself.

Both machines need the same build of the game.

**While you test, pressing Play starts a match for you.** It opens in a test room of this computer, which takes about a second, and other copies of the game you run here join it. The project's start flags do this. Clear them if your menu decides, and before you release: [What starts a match](../multiplayer/where-a-match-is-played.md#what-starts-a-match).

## Open, join and leave

| Call | What it does |
|---|---|
| `Open()` | Opens a room on PurrNet's relay, so others can join |
| `GetRoom()` | The room's code, once the relay answers. Show it to the player |
| `Join(Code)` | Leaves this match for the one in that room |
| `Leave()` | Leaves the match this machine is in. It is then in no match, until something starts another |
| `Close()` | Lets no more machines join. Those in the match stay |

`Open`, `Join` and `ConnectTo` can also say how they went, through a callback or the Blueprint nodes **Open Match**, **Join Match** and **Connect To Match**: [Know how a join went](../multiplayer/where-a-match-is-played.md#know-how-a-join-went).

The Arena sample's HUD has a button for each of the main ones. These are its handlers:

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
	if (!bOpened) Problem = TEXT("The match can't be opened. The Output Log says why.");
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

`Open` starts a new match in the room. That match goes on when any player leaves ([Consensus rooms](../multiplayer/consensus.md)). With **Hosting Mode** on **Player Hosted**, `Open` lets others join the match you're already in, or starts one if you're in none.

`Open` returns `false` if it can't open the match, for example because another player runs it. The Output Log says why.

## Show the connection to the player

| Member | What it says |
|---|---|
| `GetState()` | `EPurrSessionState::Offline` (in no match), `Connecting` (waiting for the server, then for its world) or `Connected` (playing) |
| `GetRoom()` | The room's code, empty until there is a room |
| `IsServer()` | Whether this machine runs the match's server |
| `IsRunning()` | Whether this level has a match to start, open or join. `GetState()` says whether this machine is in one |
| `GetTick()` | The ticks the match has run, predicted ones included |
| `OnDisconnected` | An event: this machine left a match, was sent out of it, or failed to join one |
| `OnConnected`, `OnRoomChanged`, `OnHostChanged` | Events: this machine is in a match, the room's code came or went, another machine became the host |
| `OnPlayerJoined`, `OnPlayerLeft`, `GetPlayers()` | Events for the other players, and [the list of everyone in the match](../multiplayer/where-a-match-is-played.md#show-who-is-in-the-match) |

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
	const TCHAR* const Keys = TEXT("WASD to move, Space to shoot");
	const FString Room = Match()->GetRoom();
	if (!Room.IsEmpty()) return FString::Printf(TEXT("Room %s\n%s"), *Room, Keys);
	if (bOpened) return TEXT("Opening a room...");
	switch (Match()->GetState())
	{
	case EPurrSessionState::Connecting: return TEXT("Connecting...");
	case EPurrSessionState::Connected: return Keys;
	default: return TEXT("Not in a match. Open one, or enter a code and Join.");
	}
}
```
{% endcode %}

Bind to `OnDisconnected` in `BeginPlay`, with `Match()->OnDisconnected.AddDynamic(this, &AArenaHud::Disconnected);`. The handler must be a `UFUNCTION()`. In a Blueprint, bind to **On Disconnected** on the subsystem.

`OnDisconnected` gives a reason, and a message you can show the player as it is. The reasons are [listed below](#why-a-player-was-disconnected).

## Send a command from the HUD

A HUD changes the match with a *command*. The Arena's **Restart** button sends one:

{% code title="ArenaHud.cpp" %}
```cpp
void AArenaHud::Restart()
{
	for (AArena* Arena : TActorRange<AArena>(GetWorld())) Arena->SendCommand<&AArena::Restart>();
}
```
{% endcode %}

`Restart` is declared `COMMAND(WithSender) void Restart(FPlayerID Sender);` in the arena, so any player may send it. The match fills in `Sender`. See [Commands](../simulated-code/commands.md).

## Set your project key

Until you set a key, rooms work only while you play from the editor. A packaged game can't open or join them. With **Hosting Mode** on **Player Hosted**, rooms use PurrNet's shared test relay instead, which isn't for a released game. Set your free PurrNet project's key in **Project Settings > Plugins > PurrNet Cheetah > Project Key**.

## Who may join

By default, anyone who has the game and the room code may join. To check players first, with a Steam ticket, a password or an account of your own:

1. Write a class that derives from `UMatchAuthenticator`, in C++ or as a Blueprint.
2. Name it in **Project Settings > Plugins > PurrNet Cheetah > Authenticator**.

This one asks for a word:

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

It has two events. You answer each by calling a function:

| Event | Runs on | Answer with |
|---|---|---|
| `GetClientPayload` | The machine that joins | `SendPayload(Payload)`: up to 4,096 bytes of text that prove who the player is. Or `FailPayload(Message)`, if there's nothing to send |
| `ValidateClientPayload(Payload, Player)` | The machine that hosts | `Accept(Player, Account)`. Or `Deny(Player, Message)`: the player is shown the message, up to 255 bytes |

* You can answer later, for example from an HTTP request's callback, within 30 seconds.
* The payload comes from another machine, so trust nothing in it.
* `Account` must be unique to the player and never change, like a Steam ID. A player who joins again with the same account gets their place back. `Accept` with no account is an error, and the player is denied.
* The player who opens the match is checked too.
* A player who is turned away hears `OnDisconnected` with `Denied` and your message.
* If the class can't be loaded, or is abstract, nobody can join. The Output Log says so as the match starts.

In a Blueprint:

1. Make a class under **Match Authenticator**.
2. Implement **Get Client Payload** and **Validate Client Payload**.
3. Answer with **Send Payload**, **Fail Payload**, **Accept** and **Deny**.

[Choose who can join](../multiplayer/who-may-join.md) explains how the check works in every engine.

## Join by address, without the relay

Use `ConnectTo` to join a machine directly:

```cpp
Match->ConnectTo(TEXT("192.168.1.20"), 7777);   // a player's own match, opened with Open(7777)
```

* **`Open(Port)`** listens on that port as well as opening a room. 0, or no port, is the default.
* **`ConnectTo(Address, Port)`** leaves this match for the one at that address. The port is 7777 if you leave it out.
* `OnDisconnected` tells you if it fails.

## Run a dedicated server

The match can run on a small server program with no window and no Unreal. Your game joins it.

1. Open the level whose match the server runs.
2. Choose **Tools > PurrNet > Build Dedicated Server**, then **For Packaged Games...** or **For Play in the Editor...**. Each also has an **on Linux** entry.
3. Pick where the program goes. It's named `<project>-server` by default.
4. Start it where players can reach it, with options such as `--port 7777` and `--anonymous`. [Dedicated servers](../multiplayer/where-a-match-is-played/dedicated-servers.md#start-the-server) lists them.
5. Join it from the game. Put `/0` after the address to have the server make a match, or `/` and a match's number to join one:

```cpp
Match->ConnectTo(TEXT("203.0.113.5/0"), 7777);   // match 0: the server makes one
```

* A server is for one level: the one open when you built it. A game joins it while that level plays.
* You can also build it from a command line:

```powershell
UnrealEditor-Cmd.exe <project>.uproject -run=PurrServer -Map=/Game/Maps/Arena -Out=<path/to/server> [-Play] [-Linux]
```

* If your project has an authenticator, the build puts it beside the server, as `<server>.authenticator` and, for packaged games, `<server>.auth`. Copy them along with the server.
* **For Packaged Games** is a release build, and **For Play in the Editor** a development one. Only games built the same way can join. For others, `OnDisconnected` says why.
* A level with no simulated Actor has no match to build a server for. The Output Log says so.

## Details

### Why a player was disconnected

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

### Start and stop the match yourself

`Start(FString())` starts a match of this machine's own, for a menu's Play button or a test. `Stop()` ends it. After `Stop`, the Actors that showed the match stay, and no longer follow it.

### Link your PurrNet project

Linking registers each build you package with your project on purrnet.dev.

1. Extract [the PurrNet plugin's ZIP](https://github.com/PurrNet/Cheetah/releases/latest/download/purrnet-unreal-plugin.zip) into `Plugins`, beside `Plugins/Purr`.
2. Open the editor again.
3. Sign in under **Tools > PurrNet > PurrNet Packages**.

### Change level during a match

Call `UGameplayStatics::OpenLevel` in simulated code, and the match goes on in the new level on every machine. In a menu's own code, it opens a level on that machine only. See [Load, restart and change levels](../world/scene-loads.md).

{% hint style="info" %}
Not available in Unreal yet: a transport of your own for the host, and one dedicated server for several levels.
{% endhint %}

## Next

* [Commands: changing the match from UI](../simulated-code/commands.md): what a player may ask of the match.
* [Host, join and leave](../multiplayer/where-a-match-is-played.md): rooms and hosts, explained for every engine.
* [The console and dev commands](console.md): looking at the network and the match while you play.
