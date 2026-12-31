---
description: "API reference of Cheetah for Unreal. Host, join and leave a match, choose who may join, and send packets."
---

# Session, joining and network

To learn how to use this, read [Host, join and leave](../../multiplayer/where-a-match-is-played.md), [Choose who can join](../../multiplayer/who-may-join.md) or [Send packets: voice chat and cursors](../../multiplayer/packets.md).

## EPurrSessionState

`enum EPurrSessionState`

Where this machine is with its match.

| Value | What it means |
|---|---|
| `Offline` | In no match. |
| `Connecting` | Waiting for the server, then for its world. |
| `Connected` | Playing. |

{% version range=">=0.53.0" %}
## FPurrSessionResult

`struct FPurrSessionResult`

How Open, Join or ConnectTo went.

| Property | What it is |
|---|---|
| `bool bOk` | This machine is in the match, or others can join the one it opened. |
| `EPurrDisconnectReason Reason` | Why it failed. Left if another of these calls took its place. |
| `FString Message` | Why it failed, in words to show the player. Empty if there is nothing to add. |
| `FString Room` | The code others join the match with. Empty for a match without one. |
{% endversion %}

## Session

`namespace Session`

This machine's place in the match, for its own code: Tick, an input event, a widget.

| Method | What it does |
|---|---|
| `bool SetInput(const T& What)` | What this machine's player does, from now until the next call: a USTRUCT of yours that derives from FMatchInput. Every tick sends the last one set, and one set before the match starts is its first. A bool set true is seen by a tick even if it's false again before one runs. A member with meta = (Accumulate) is added up instead, and is in one tick. Simulated methods take it: SIMULATE(WithOwner) void Move(const FAim& In). |

## UPurrMatch

`class UPurrMatch : UGameInstanceSubsystem`

The match this game instance runs: started from the build purr made of the project's simulated code, stepped every frame, its entities' places put on the Actors that show them.

{% version range=">=0.56.0" %}
| Method | What it does |
|---|---|
| `bool Start(const FString& Folder = TEXT(""))` | Starts a match of this machine's own, and leaves the one it's in: Open lets others join it. In a menu, a level with no simulated Actors, it waits for the level that Open Level brings, and Leave takes that back. The level's own build is what it plays, or the one in Folder. False where it can't, which the Output Log explains. |
{% endversion %}

| Method | What it does |
|---|---|
| `void Stop()` | Ends the match. The Actors that showed it stay, and follow it no more. |
| `bool IsRunning() const` | Whether this level has a match to start, open or join. GetState says whether this machine is in one. |
| `int32 GetTick() const` | Ticks the match has run, predicted ones included. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `bool Open(int32 Port = 0, const FString& Code = TEXT(""))` | Lets other machines join this match, and starts one first where this machine is in none: in a room, whose code GetRoom says once PurrLay answered, and on a port (0: the default). With Project Settings > Plugins > PurrNet Cheetah > Hosting Mode at Consensus and no port, it opens a Consensus room, and a new match starts there once PurrLay let this player in, in the level this one is in: OnDisconnected says if it didn't. In a menu, a level with no simulated Actors, it waits for the level that Open Level brings, whose match starts with its room. Leave takes that back. False where this machine only joined a match. Code is a room code of your own instead of a random one: 6 letters and digits, without I, O, 0 and 1, like "K7QF2M". If another room has it, the room doesn't open and OnDisconnected says so. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Close()` | No more machines can join. Those in it stay. |
| `bool Join(const FString& Code)` | Leaves this match for the one in the room with this code. OnDisconnected says if that fails. In a menu, it waits for a level as Open does: the one the room was opened from. |

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `static bool HasTestRoom()` | Whether Project Settings' start flags name this game, which then has a room of this computer's to meet others in: Open's, and JoinTestRoom's. |
| `bool JoinTestRoom()` | Leaves this match for the one in that room, as Start Client Flags do: with Player Hosted, straight from a game on this computer that hosts. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool ConnectTo(const FString& Address, int32 Port = 7777)` | Leaves this match for the one at an address. With "/0" after the address, a dedicated server there makes a match, and with "/" and a match's number this machine joins that one. OnDisconnected says if that fails. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `void Open(FPurrSessionDone Done, int32 Port = 0, const FString& Code = FString())` | The same, and Done has how it went: once others can join the match, or this machine is in it, or why not. Level is for a menu: the level the match is played in, as Open Level takes it. The menu stays until this machine is in the match, and then the level opens. If it fails, the menu stays. Without Level, it is this level's match, or the next one's that opens. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Leave()` | Leaves the match this machine is in, for none until Start, Open or a join, and takes back one of those that waits for a level. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `bool KickPlayer(FPlayerID Player, const FString& Reason)` | Sends a player out of the match this machine runs: their OnDisconnected hears Kicked and the reason. They can join again. |
| `bool KickAll(const FString& Reason)` | Sends every player on another machine out of the match this one runs. |
| `bool BanPlayer(FPlayerID Player, const FString& Reason)` | Sends a player out of the match this machine runs and keeps them out of it: their OnDisconnected hears Banned and the reason. |
| `bool UnbanPlayer(FPlayerID Player)` | Lets a player BanPlayer sent out join again. |
| `bool EndMatch()` | Ends the match this machine runs, for everyone in it: their OnDisconnected hears Ended. |
{% endversion %}

| Method | What it does |
|---|---|
| `FString GetRoom() const` | What others join this match by, empty until there is a room. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `FString GetRegion() const` | Where this match's Consensus room is, like "france", for everyone in it. Empty in any other match, and in none. After a join it can take a moment to be known. |
{% endversion %}

| Method | What it does |
|---|---|
| `EPurrSessionState GetState() const` | Whether this machine is in a match, or on its way into one. |

{% version range=">=0.53.0" %}
| Method | What it does |
|---|---|
| `TArray<FPlayerID> GetPlayers() const` | Who is in the match, the lowest number first. Nobody in no match. |
{% endversion %}

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `int32 GetPing() const` | Round trip to the host in milliseconds. 0 on the host and alone. |
{% endversion %}

{% version range=">=0.58.0" %}
| Method | What it does |
|---|---|
| `float GetJoinProgress() const` | How far this machine is on its way into the match, from 0 to 1, for a loading bar: 1 once it's in, and 0 outside a match. It never goes back during a join. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool IsServer() const` | Whether this machine runs the match's server. |

{% version range=">=0.58.0" %}
| Method | What it does |
|---|---|
| `void SetLateJoiners(EPurrLateJoiners LateJoiners)` | How this machine joins a Consensus match that's under way. It applies to the next join, so a game can always check its ranked matches and never those among friends. Starts as Project Settings > Plugins > PurrNet Cheetah > Late Joiners. |
| `EPurrLateJoiners GetLateJoiners() const` | Where a player who joins late gets the match from: SetLateJoiners changes it. |
| `void SetLateJoinLimit(int32 Seconds)` | With Late Joiners at Checked, how many seconds this machine may take to play the match from its start before it takes a player's copy instead: 1 to 3600. The others have no limit, so call SetLateJoiners first where the game's is one of them. Starts as Project Settings > Plugins > PurrNet Cheetah > Late Join Limit. |
| `int32 GetLateJoinLimit() const` | How many seconds this machine may take to play the match from its start: SetLateJoinLimit changes it. |
{% endversion %}

{% version range=">=0.44.0" %}
| Method | What it does |
|---|---|
| `void SetCorrectionSmoothing(float Smoothing)` | How softly Actors move to their right place after a wrong prediction. 1 adapts to the player's ping, 2 takes twice as long, 0 jumps at once. Changes only what this machine shows. Starts as Project Settings > Plugins > PurrNet Cheetah > Correction Smoothing. |
| `float GetCorrectionSmoothing() const` | How softly Actors move to their right place after a wrong prediction: SetCorrectionSmoothing changes it. |
{% endversion %}

{% version range=">=0.58.0" %}
| Method | What it does |
|---|---|
| `void SetSeparateThread(bool bOn)` | Runs the simulation on its own thread, so a slow tick doesn't hold up the frame. What you see is one frame later, or more while ticks are slow. Starts as Project Settings > Plugins > PurrNet Cheetah > Separate Thread. |
| `bool GetSeparateThread() const` | Whether the simulation runs on its own thread: SetSeparateThread changes it. |
{% endversion %}

| Method | What it does |
|---|---|
| `void SetDesyncCheck(bool bOn)` | Turns the desync check on or off for this match: Project Settings > Plugins > PurrNet Cheetah > Desync Check says what it does, and starts every match with it. Does nothing in a Shipping game. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `bool SaveCheckpoint(TArray<uint8>& Bytes, FString& Message)` | Saves the match to bytes that LoadCheckpoint goes on from: a Continue button's, kept in a USaveGame. Only the machine that runs the match's server can. False where it can't be, and Message has why. |
| `bool LoadCheckpoint(const TArray<uint8>& Bytes, FString& Message)` | Ends this match for the saved one, on this machine, with this player as the one who saved it. Fields are matched by name where the game changed since, and Message has what was dropped. False where it isn't a checkpoint of this game's, Message has why, and the match goes on. |
{% endversion %}

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `bool LoadCheckpoint(const TArray<uint8>& Bytes, FString& Message, FString& Lost)` | Lost: what changed code couldn't keep of it, empty for nothing. |
{% endversion %}

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `void Subscribe(TObject* Object, THeard Heard)` | Calls Heard for each packet of a type that another player's machine sends this one: Subscribe&lt;FVoiceFrame>(this, &UVoice::Heard), with void Heard(FPlayerID Sender, const FVoiceFrame& Frame). It goes on from match to match, until Unsubscribe or until Object is gone. Heard may be a lambda that takes the same, too. |
| `void Unsubscribe(TObject* Object, THeard Heard)` | Heard no longer hears that type. |
| `void Unsubscribe(const UObject* Object)` | Nothing of Object's hears that type any longer. |
| `bool SendPacket(const TPacket& Packet)` | Sends a packet to every other player's machine, whose Subscribe hears it: what a voice chat, a cursor or an add-on tells them outside the match. It's sent once and may be lost, and no replay has it. At most 512 bytes, and 60 a second of each type. False where it wasn't sent, and the Output Log says why. For this machine's own code, on the game's thread. |
| `bool SendPacket(const TPacket& Packet, FPlayerID Player)` | Sends a packet to one player's machine, whose Subscribe hears it. |
| `bool SendPacket(const TPacket& Packet, TConstArrayView<FPlayerID> Players)` | Sends a packet to these players' machines, such as a team's. An empty list sends it to nobody. |
| `void PointAt(const FProperty& Property, void* To, const FPurrEntity& Entity) const` | Sets a pointer to what shows that entity here: null where none does, or it's of another class. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool IsMine(const FPurrEntity& Entity) const` | Whether the entity is this machine's player's. |
| `TArray<FPurrEntity> FindAll(const ANSICHAR* Component) const` | This frame's entities that have the component. |
| `void Show(const FPurrEntity& Entity, AActor* Actor)` | The Actor shows the entity: it has the entity's place, until the entity or the Actor goes. A place that other code gives it stands until the match moves the entity. |
| `bool GetPlace(const FPurrEntity& Entity, FTransform& OutPlace) const` | Where the entity is in the world, in Unreal's units. False where it's gone or has no place. |
| `bool Read(const FPurrEntity& Entity, const ANSICHAR* Component, const ANSICHAR* Field, T& Out) const` | A component's field of an entity, as plain bytes of T's size. False where it isn't there or isn't T's size. |
| `bool Read(const ANSICHAR* Component, const ANSICHAR* Field, Visitor&& Visit) const` | Visit a field once for all matching entities, including those without Actors. Use the rows only inside Visit. |
| `int32 CopyTo(const ANSICHAR* Component, const ANSICHAR* Field, TArray<T>& Out) const` | Reuse the array's capacity. Return the number of values, or INDEX_NONE for an invalid field or size. |

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `int32 CopyField(const UClass& Class, const UClass* Component, FName Field, const FArrayProperty& Into, void* To, FString& Why) const` | What the Blueprint node Copy Match Field does, for a UPROPERTY of a class or of its Actors' component, or their place. INDEX_NONE where it can't: Why. |
{% endversion %}

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `void* Result(const UScriptStruct& Struct)` | Match::Result's, for this game instance's match: as its last frame shows it, or as one starts where there's none. |
| `bool CopyResult(const UScriptStruct& Struct, void* Into, FString& Why) const` | Copies the match's result into a struct of its type. False where the match has none of it, as one starts, and Why where it never will. |
{% endversion %}

| Method | What it does |
|---|---|
| `void UseInputOf(APlayerController* Player)` | Whose devices the match reads: null for the game instance's first local player. |
| `bool SetInput(const UScriptStruct& Struct, const void* Value)` | Session::SetInput's, for this game instance's match, or its next where none runs. |
| `void Advance(float DeltaSeconds)` | Steps the match by hand, for a test or a program with no world to tick it. |
| `ASimulatedActor* GetActor(const FPurrEntity& Entity) const` | The Actor that shows an entity of a simulated class. Null where none does. |
| `ASimulatedActor* GetActorWith(const FPurrEntity& Entity) const` | The Actor that shows an entity, or the one the entity is a part of the body of: a second shape of it, or a wheel. Null where none does. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `FPurrEntity GetEntityOf(const AActor* Actor) const` | The entity a level's Actor shows, a simulated one or one simulated code points at. None: the match hasn't it. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Command(const FPurrEntity& Entity, const FString& Name, TConstArrayView<Purr::FArgument> Arguments, FString& Why)` | Sends a command, as ASimulatedActor::SendCommand does, by the name it has in Purr. False, and Why says what's wrong. |
| `void KeepTicks(float Seconds)` | Keeps the last Seconds of ticks to show again, and records the match. 0 for none. |
| `bool SetPaused(bool bPaused)` | Stops at the latest tick, or goes on from it. Others in the match play on. |
| `bool ContinueFromHere()` | The match goes on from the tick shown, for every player. |
| `bool SaveRecording(const FString& File)` | Writes the match from its start to a .purrrec. |

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `bool Change(UObject& Of, const FProperty& Property, FString& Why)` | Gives the match what a UPROPERTY of a simulated Actor or its component holds now, or where its root is. False, and Why says what's wrong: empty for what isn't the match's. |
{% endversion %}

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `bool ReadProfile(float Seconds, FPurrProfile& Out) const` | What was timed in the last Seconds, or since ClearProfile for 0. Whether Out has other numbers than it had. |
| `FVector2D ProfiledFrame() const` | Milliseconds of Unreal's frame spent in the match, and then on the Actors that show it: the average of the last frames timed. |
| `FString Words(EPurrWords Of) const` | Empty for nothing to say. |
{% endversion %}

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `const FString& GetBuildFolder() const` | The folder of the build the match runs, or ran last. |
{% endversion %}

| Method | What it does |
|---|---|
| `static FString StagedFolder()` | The folder of a packaged game that has a folder for each level's build, by StagedName. |
| `static FString StagedName(const FString& Level)` | A level's folder there. Level: its package, as /Game/Maps/Arena. |

{% version range="<0.57.0" %}
| Method | What it does |
|---|---|
| `bool Open(int32 Port = 0)` | Lets other machines join this match, and starts one first where this machine is in none: in a room, whose code GetRoom says once PurrLay answered, and on a port (0: the default). With Project Settings > Plugins > PurrNet Cheetah > Hosting Mode at Consensus and no port, it opens a Consensus room, and a new match starts there once PurrLay let this player in, in the level this one is in: OnDisconnected says if it didn't. In a menu, a level with no simulated Actors, it waits for the level that Open Level brings, whose match starts with its room. Leave takes that back. False where this machine only joined a match. |
{% endversion %}

{% version range="[0.53.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `void Open(FPurrSessionDone Done, int32 Port = 0)` | The same, and Done has how it went: once others can join the match, or this machine is in it, or why not. Level is for a menu: the level the match is played in, as Open Level takes it. The menu stays until this machine is in the match, and then the level opens. If it fails, the menu stays. Without Level, it is this level's match, or the next one's that opens. |
{% endversion %}

{% version range="<0.56.0" %}
| Method | What it does |
|---|---|
| `bool Start(const FString& Folder)` | Starts the match from the build in Folder (empty: the project's own), and after Leave or a refused join, a new one of this machine's own. False where it can't, which the Output Log explains. Play calls it. |
{% endversion %}

{% version range="[0.41.0,0.47.0)" %}
| Method | What it does |
|---|---|
| `bool ReadProfile(FPurrProfile& Out) const` | What was timed since the match started. False where nothing was. |
{% endversion %}

{% version range="[0.42.0,0.47.0)" %}
| Method | What it does |
|---|---|
| `bool SayOfEdits(uint32 Word, TConstArrayView<uint8> Bytes)` | False where the word doesn't fit what is going on. |
| `void TakeBuildsFrom(const FString& Folder)` | The folder newer builds are taken from. Empty: the one the match began from. |
{% endversion %}

{% version range="<0.42.0" %}
| Method | What it does |
|---|---|
| `bool Change(const UObject& Of, const FProperty& Property, FString& Why)` | Gives the match what a UPROPERTY of a simulated Actor or its component holds now, or where its root is. False, and Why says what's wrong: empty for what isn't the match's. |
{% endversion %}

| Event | When it happens |
|---|---|
| `FPurrDisconnected OnDisconnected` | This machine left a match, was sent out of it, or failed to join one. |

{% version range=">=0.53.0" %}
| Event | When it happens |
|---|---|
| `FPurrConnected OnConnected` | This machine is in a match, its own or another's. GetPlayers has who is there. |
| `FPurrRoomChanged OnRoomChanged` | The code others join the match with. Empty once it is closed, or this machine left. |
| `FPurrPlayerChanged OnPlayerJoined` | Another player is in the match. Those who were there before this machine are in GetPlayers. |
| `FPurrPlayerChanged OnPlayerLeft` | Another player left the match. |
| `FPurrHostChanged OnHostChanged` | The match went to another host: bServer says if that is this machine. A Consensus room has no host. |
{% endversion %}

## EPurrDisconnectReason

`enum EPurrDisconnectReason`

Why a machine left a match, with the values of purr's DisconnectReason.

| Value | What it means |
|---|---|
| `Left` | This machine left. |
| `TimedOut` | The server stopped answering, or never did. |
| `WrongBuild` | The server runs another build of the game: the message says what differs. |
| `ServerLeft` | The server's machine left, which ended the match. |
| `Failed` | It couldn't start: no network, a port in use, an address that isn't one, a room nobody has. |
| `Ended` | The match ended: its last scene unloaded. |
| `Kicked` | The server sent it away, with a message. |
| `Banned` | The server sent it away, with a message, and keeps it out for the rest of the match. |
| `Full` | The match, or the server, has no room left. |
| `Closed` | The match takes no new players. |
| `Denied` | Who this player is wasn't accepted. |

{% version range=">0.58.0" %}
## FPurrConnected

`FPurrConnected()`

This machine is in a match.
{% endversion %}

{% version range=">0.58.0" %}
## FPurrDisconnected

`FPurrDisconnected(EPurrDisconnectReason Reason, const FString& Message)`

This machine left a match, was sent out of it, or failed to join one: why, and a message in words to show the player.
{% endversion %}

{% version range=">0.58.0" %}
## FPurrHostChanged

`FPurrHostChanged(bool bServer)`

Another machine hosts the match now: bServer says if that is this one.
{% endversion %}

{% version range=">0.58.0" %}
## FPurrPlayerChanged

`FPurrPlayerChanged(FPlayerID Player)`

A player came or left.
{% endversion %}

{% version range=">0.58.0" %}
## FPurrRoomChanged

`FPurrRoomChanged(const FString& Room)`

The code others join the match with, or empty where they can't.
{% endversion %}

## EPurrHostingMode

`enum EPurrHostingMode`

Who runs this game's matches.

| Value | What it means |
|---|---|
| `PlayerHosted` | The machine that opens a match runs it for everyone, and it ends when that machine leaves. |
| `Consensus` | Every player's machine runs the match and PurrLay puts their inputs in order, so it goes on when whoever opened it leaves. |

{% version range=">=0.56.0" %}
| Value | What it means |
|---|---|
| `DedicatedServer` | A server you deploy runs the matches, and players join it. Open has nothing to open. |
| `SinglePlayer` | One player and no network. Start starts the match, and nobody can join it. |
{% endversion %}

{% version range=">=0.58.0" %}
## EPurrLateJoiners

`enum EPurrLateJoiners`

How a player who joins a Consensus match under way gets its state.

| Value | What it means |
|---|---|
| `Checked` | Their machine plays every tick since the start itself, so a cheater can't give them a false state. If that would take longer than Late Join Limit, they take a player's copy instead. |
| `AlwaysChecked` | The same with no time limit: they never take a copy, however long the join takes. |
| `NeverChecked` | They take a player's copy right away, for the fastest joins. |
{% endversion %}

## UMatchAuthenticator

`class UMatchAuthenticator : UObject`

Who may join a match. The machine that joins sends what proves who its player is, and the machine that hosts checks it. Name your class in Project Settings > Plugins > PurrNet Cheetah > Authenticator. Both events may answer later, as from an HTTP request's callback, within 30 seconds.

| Method | What it does |
|---|---|
| `void GetClientPayload()` | On the machine that joins: answer with SendPayload or FailPayload. |
| `void ValidateClientPayload(const FString& Payload, FJoiningPlayer Player)` | On the machine that hosts: answer with Accept or Deny. Payload comes from another machine, so trust nothing in it. |
| `void SendPayload(const FString& Payload)` | Sends what proves who this machine's player is, up to 4,096 bytes. |
| `void FailPayload(const FString& Message)` | There's nothing to send, so this machine doesn't join. OnDisconnected says Message. |
| `void Accept(FJoiningPlayer Player, const FString& Account)` | Lets the player in. Account must be unique to the player and never change, like a Steam ID. A player who joins again with the same account gets their place back. |
| `void Deny(FJoiningPlayer Player, const FString& Message)` | Refuses the player and shows them Message, up to 255 bytes. |

## FJoiningPlayer

`struct FJoiningPlayer`

A player waiting to be let into the match: give it back to Accept or Deny.

{% version range=">0.58.0" %}
## FMatchPacket

`struct FMatchPacket`

What a packet derives from: what one player's machine tells others' outside the match, as a voice chat's sound. It may be lost, so nothing in the match may hang on it. Its UPROPERTYs are sent, but for Transient ones: 512 bytes at most.

```cpp
USTRUCT(BlueprintType) struct FVoiceFrame : public FMatchPacket { GENERATED_BODY()  UPROPERTY() TArray<uint8> Data; };
Match->Subscribe<FVoiceFrame>(this, &UVoice::Heard);     // In BeginPlay: void Heard(FPlayerID Sender, const FVoiceFrame& Frame)
Match->SendPacket(Frame);                                // To everyone else, or to a player or a TArray of them
```

Match is this machine's own: GetGameInstance()->GetSubsystem&lt;UPurrMatch>() (PurrMatch.h). Simulated code sends events.
{% endversion %}

{% version range=">=0.42.0" %}
## EPurrStartFlags

`enum EPurrStartFlags`

The games that the start flags name. A game neither names is in no match until its own code calls UPurrMatch.

| Value | What it means |
|---|---|
| `Editor` | The editor, when you press Play. |
| `StandaloneGame` | Another game of this project beside the editor: Play as Standalone Game, a further player with a process of its own, or the editor's program run with -game. |
| `ClientBuild` | A packaged game with a window. |
| `ServerBuild` | A packaged game that draws nothing: a server's, or one run with -nullrhi. |
{% endversion %}
