---
description: Let players invite their Steam friends into a Cheetah match.
---

# Steam lobbies

A player presses **Host** and invites a friend on Steam. The friend accepts, and both are in the same match.

The match doesn't run through Steam. The Steam lobby only gives your friends the *room code*, so they don't have to type it.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/fs51aXSRhkg" when="available" %}

Your game has to work with Cheetah already. If you don't have one, make [your first game](../getting-started/your-first-game.md). Also start Steam, and sign in.

## 1. Install Steamworks.NET

In the Package Manager, press **+ > Install package from git URL...** and paste this:

```
https://github.com/rlabrecque/Steamworks.NET.git?path=/com.rlabrecque.steamworks.net#2025.165.0
```

It creates the file `steam_appid.txt` beside your `Assets` folder, with `480` in it. That is the app ID of Spacewar, Valve's test game. Steam shows it until your game has its own ID.

## 2. Connect to Steam

Add this script to an empty GameObject in your first scene:

{% code title="SteamLobby.cs" %}
```csharp
using Steamworks;
using UnityEngine;
using Session = PurrNet.Cheetah.Session;

public class SteamLobby : MonoBehaviour
{
    static SteamLobby instance;

    void Awake()
    {
        // Joining a match can load the scene again. Keep the first copy
        if (instance != null)
        {
            Destroy(gameObject);
            return;
        }
        instance = this;
        DontDestroyOnLoad(gameObject);

        if (!SteamAPI.Init())
        {
            Debug.LogError("Steam isn't running");
            enabled = false;
            return;
        }
        Debug.Log("Connected as " + SteamFriends.GetPersonaName());
    }

    // Steam's answers arrive here
    void Update() => SteamAPI.RunCallbacks();

    void OnDestroy()
    {
        if (instance == this) SteamAPI.Shutdown();
    }
}
```
{% endcode %}

**What you should see:** press Play. The Console shows your Steam name, and your friends see you playing Spacewar.

## 3. Host a match

On your runner, set **Auto Start** to **Nothing**, so the match waits for your button.

Then add this to `SteamLobby`. It opens a room, and creates a lobby with the room code in it:

```csharp
string room;
Callback<LobbyCreated_t> lobbyCreated;

public async void Host()
{
    var result = await Session.OpenAsync();
    if (!result.ok)
    {
        Debug.LogError(result.message);
        return;
    }
    room = result.room;

    // A lobby for up to 4 friends
    SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);
}

void OnLobbyCreated(LobbyCreated_t created)
{
    Debug.Log("Lobby: " + created.m_eResult);
    if (created.m_eResult != EResult.k_EResultOK) return;

    var lobby = new CSteamID(created.m_ulSteamIDLobby);
    SteamMatchmaking.SetLobbyData(lobby, "room", room);
}

void OnGUI()
{
    if (GUILayout.Button("Host")) Host();
}
```

Steam calls `OnLobbyCreated` when the lobby is ready. For that, add this at the end of `Awake`:

```csharp
lobbyCreated = Callback<LobbyCreated_t>.Create(OnLobbyCreated);
```

**What you should see:** press Play, then **Host**. Your player appears, and the Console shows `Lobby: k_EResultOK`.

## 4. Let friends join

Add this to `SteamLobby`. A friend who accepts your invite joins the lobby, reads the code and joins the room:

```csharp
Callback<GameLobbyJoinRequested_t> joinRequested;
Callback<LobbyEnter_t> lobbyEntered;

// You accepted an invite, or pressed Join Game on a friend
void OnJoinRequested(GameLobbyJoinRequested_t request)
{
    SteamMatchmaking.JoinLobby(request.m_steamIDLobby);
}

// You're in a lobby
async void OnLobbyEntered(LobbyEnter_t entered)
{
    var lobby = new CSteamID(entered.m_ulSteamIDLobby);
    var owner = SteamMatchmaking.GetLobbyOwner(lobby);
    if (owner == SteamUser.GetSteamID()) return;   // you're the host

    room = SteamMatchmaking.GetLobbyData(lobby, "room");
    var result = await Session.JoinAsync(room);
    if (!result.ok) Debug.LogError(result.message);
}
```

And this at the end of `Awake`:

```csharp
joinRequested =
    Callback<GameLobbyJoinRequested_t>.Create(OnJoinRequested);
lobbyEntered = Callback<LobbyEnter_t>.Create(OnLobbyEntered);
```

## 5. Play with a friend

You need a second computer with another Steam account, because one account can't join its own lobby.

1. [Link your project](../multiplayer/where-a-match-is-played/link-your-project.md). It's free, and builds need it to open a room.
2. Build your game, and copy `steam_appid.txt` into the build's folder, beside the `.exe`.
3. Send the whole folder to your friend.
4. Both of you start Steam, then the game.
5. Press **Host**. In your Steam friends list, right-click your friend and pick **Invite to Game**.

**What you should see:** your friend accepts the invite, and is in your match.

If your friend can't join, see [When you can't join](../multiplayer/refused-joins.md).

## Before you release

* **Use your own app ID.** Put the ID that Steam gave your game into `steam_appid.txt`. Don't ship that file: a game that Steam starts knows its ID.
* **Use your own menu.** Remove the test button, and call `Host` from a button in your menu.
* **Leave the lobby after the match,** with `SteamMatchmaking.LeaveLobby(lobby)`. Then friends can't join a match that is over.
{% endtab %}
{% tab title="Godot" %}
Your game has to work with Cheetah already. If you don't have one, make [your first game](../getting-started/your-first-game.md). Also start Steam, and sign in.

## 1. Install GodotSteam

In the **AssetLib** tab, search for **GodotSteam** and install **GodotSteam GDExtension 4.4+**. Then restart the editor. This guide uses GodotSteam 4.24.

## 2. Connect to Steam

Save this script, and add it in **Project Settings > Globals > Autoload** with the name `SteamLobby`. An autoload stays when the scene changes, so Steam stays connected.

{% code title="steam_lobby.gd" %}
```gdscript
extends Node


func _ready() -> void:
	var steam := Steam.steamInitEx(480)
	if steam["status"] != Steam.STEAM_API_INIT_RESULT_OK:
		push_error("Can't connect to Steam: %s" % steam["verbal"])
		set_process(false)
		return
	print("Connected as ", Steam.getPersonaName())


# Steam's answers arrive here
func _process(_delta: float) -> void:
	Steam.run_callbacks()
```
{% endcode %}

`480` is the app ID of Spacewar, Valve's test game. Steam shows it until your game has its own ID.

**What you should see:** press Play. The Output panel shows your Steam name, and your friends see you playing Spacewar.

## 3. Host a match

In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**, so the match waits for your button.

Then add this to `steam_lobby.gd`. It opens a room, and creates a lobby with the room code in it:

```gdscript
var _room := ""


func host() -> void:
	var result := await Session.open_async()
	if not result.ok:
		push_error(result.message)
		return
	_room = result.room

	# A lobby for up to 4 friends
	Steam.createLobby(Steam.LOBBY_TYPE_FRIENDS_ONLY, 4)


func _on_lobby_created(status: int, lobby: int) -> void:
	print("Lobby created: ", status == Steam.RESULT_OK)
	if status == Steam.RESULT_OK:
		Steam.setLobbyData(lobby, "room", _room)
```

Steam emits `lobby_created` when the lobby is ready. Connect it at the end of `_ready`, and add a button to test with:

```gdscript
	Steam.lobby_created.connect(_on_lobby_created)

	var button := Button.new()
	button.text = "Host"
	button.pressed.connect(host)
	add_child(button)
```

**What you should see:** press Play, then **Host**. Your player appears, and the Output panel shows `Lobby created: true`.

## 4. Let friends join

Add this to `steam_lobby.gd`. A friend who accepts your invite joins the lobby, reads the code and joins the room:

```gdscript
# You accepted an invite, or pressed Join Game on a friend
func _on_join_requested(lobby: int, _friend: int) -> void:
	Steam.joinLobby(lobby)


# You're in a lobby, or couldn't join it
func _on_lobby_joined(
		lobby: int, _permissions: int, _locked: bool, response: int
) -> void:
	if response != Steam.CHAT_ROOM_ENTER_RESPONSE_SUCCESS:
		push_error("Can't join the lobby")
		return
	if Steam.getLobbyOwner(lobby) == Steam.getSteamID():
		return    # you're the host

	_room = Steam.getLobbyData(lobby, "room")
	var result := await Session.join_async(_room)
	if not result.ok:
		push_error(result.message)
```

And this at the end of `_ready`:

```gdscript
	Steam.join_requested.connect(_on_join_requested)
	Steam.lobby_joined.connect(_on_lobby_joined)
```

## 5. Play with a friend

You need a second computer with another Steam account, because one account can't join its own lobby.

1. [Link your project](../multiplayer/where-a-match-is-played/link-your-project.md). It's free, and builds need it to open a room.
2. Export your game. Keep the library files that Godot writes beside it, because GodotSteam needs them.
3. Send the whole folder to your friend.
4. Both of you start Steam, then the game.
5. Press **Host**. In your Steam friends list, right-click your friend and pick **Invite to Game**.

**What you should see:** your friend accepts the invite, and is in your match.

If your friend can't join, see [When you can't join](../multiplayer/refused-joins.md).

## Before you release

* **Use your own app ID.** Replace `480` with the ID that Steam gave your game.
* **Use your own menu.** Remove the test button, and call `SteamLobby.host()` from a button in your menu.
* **Leave the lobby after the match,** with `Steam.leaveLobby(lobby)`. Then friends can't join a match that is over.
{% endtab %}
{% tab title="Godot C#" %}
Your game has to work with Cheetah already. If you don't have one, make [your first game](../getting-started/your-first-game.md). Also start Steam, and sign in.

## 1. Install Steamworks.NET

Add the package to your game's `.csproj`, before `</Project>`:

```xml
<ItemGroup>
  <PackageReference Include="Steamworks.NET.AnyCPU" Version="2026.165.2" />
</ItemGroup>
```

Newer versions of this package need .NET 10.

Beside `project.godot`, create a text file `steam_appid.txt` that contains only `480`. That is the app ID of Spacewar, Valve's test game. Steam shows it until your game has its own ID.

## 2. Connect to Steam

Save this script, and add it in **Project Settings > Globals > Autoload** with the name `SteamLobby`. An autoload stays when the scene changes, so Steam stays connected.

{% code title="SteamLobby.cs" %}
```csharp
using Godot;
using Steamworks;
using Session = PurrNet.Cheetah.Session;

public partial class SteamLobby : Node
{
    public override void _Ready()
    {
        if (!SteamAPI.Init())
        {
            GD.PushError("Steam isn't running");
            SetProcess(false);
            return;
        }
        GD.Print("Connected as " + SteamFriends.GetPersonaName());
    }

    // Steam's answers arrive here
    public override void _Process(double delta) => SteamAPI.RunCallbacks();

    public override void _ExitTree() => SteamAPI.Shutdown();
}
```
{% endcode %}

**What you should see:** build, then press Play. The Output panel shows your Steam name, and your friends see you playing Spacewar.

## 3. Host a match

In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**, so the match waits for your button.

Then add this to `SteamLobby`. It opens a room, and creates a lobby with the room code in it:

```csharp
string room;
Callback<LobbyCreated_t> lobbyCreated;

public async void Host()
{
    var result = await Session.OpenAsync();
    if (!result.Ok)
    {
        GD.PushError(result.Message);
        return;
    }
    room = result.Room;

    // A lobby for up to 4 friends
    SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);
}

void OnLobbyCreated(LobbyCreated_t created)
{
    GD.Print("Lobby: " + created.m_eResult);
    if (created.m_eResult != EResult.k_EResultOK) return;

    var lobby = new CSteamID(created.m_ulSteamIDLobby);
    SteamMatchmaking.SetLobbyData(lobby, "room", room);
}
```

Steam calls `OnLobbyCreated` when the lobby is ready. For that, add this at the end of `_Ready`, with a button to test with:

```csharp
lobbyCreated = Callback<LobbyCreated_t>.Create(OnLobbyCreated);

var button = new Button { Text = "Host" };
button.Pressed += Host;
AddChild(button);
```

**What you should see:** press Play, then **Host**. Your player appears, and the Output panel shows `Lobby: k_EResultOK`.

## 4. Let friends join

Add this to `SteamLobby`. A friend who accepts your invite joins the lobby, reads the code and joins the room:

```csharp
Callback<GameLobbyJoinRequested_t> joinRequested;
Callback<LobbyEnter_t> lobbyEntered;

// You accepted an invite, or pressed Join Game on a friend
void OnJoinRequested(GameLobbyJoinRequested_t request)
{
    SteamMatchmaking.JoinLobby(request.m_steamIDLobby);
}

// You're in a lobby
async void OnLobbyEntered(LobbyEnter_t entered)
{
    var lobby = new CSteamID(entered.m_ulSteamIDLobby);
    var owner = SteamMatchmaking.GetLobbyOwner(lobby);
    if (owner == SteamUser.GetSteamID()) return;   // you're the host

    room = SteamMatchmaking.GetLobbyData(lobby, "room");
    var result = await Session.JoinAsync(room);
    if (!result.Ok) GD.PushError(result.Message);
}
```

And this at the end of `_Ready`:

```csharp
joinRequested =
    Callback<GameLobbyJoinRequested_t>.Create(OnJoinRequested);
lobbyEntered = Callback<LobbyEnter_t>.Create(OnLobbyEntered);
```

## 5. Play with a friend

You need a second computer with another Steam account, because one account can't join its own lobby.

1. [Link your project](../multiplayer/where-a-match-is-played/link-your-project.md). It's free, and builds need it to open a room.
2. Export your game, and copy `steam_appid.txt` into the export's folder, beside the game.
3. Send the whole folder to your friend.
4. Both of you start Steam, then the game.
5. Press **Host**. In your Steam friends list, right-click your friend and pick **Invite to Game**.

**What you should see:** your friend accepts the invite, and is in your match.

If your friend can't join, see [When you can't join](../multiplayer/refused-joins.md).

## Before you release

* **Use your own app ID.** Put the ID that Steam gave your game into `steam_appid.txt`. Don't ship that file: a game that Steam starts knows its ID.
* **Use your own menu.** Remove the test button, and call `Host` from a button in your menu.
* **Leave the lobby after the match,** with `SteamMatchmaking.LeaveLobby(lobby)`. Then friends can't join a match that is over.
{% endtab %}
{% tab title="Three.js" %}
## In the browser

A web page can't talk to Steam. To invite friends there, [send them a link](../multiplayer/where-a-match-is-played/invite-link.md) with the room code in it.

## In a desktop app

On Steam, a web game runs inside a desktop app, for example with Electron. The app can use a library such as [steamworks.js](https://github.com/ceifa/steamworks.js) for the lobby. Your page opens and joins the room:

```ts
import { Session } from "@purrnet/cheetah";

// The host: store the code that this returns in the lobby's data
export async function host(): Promise<string> {
    const result = await Session.open();
    if (!result.ok) throw new Error(result.message);
    return result.room;
}

// A friend who is in the lobby: pass the code from its data
export async function join(room: string): Promise<void> {
    const result = await Session.join(room);
    if (!result.ok) throw new Error(result.message);
}
```
{% endtab %}
{% tab title="Unreal" %}
Unreal's **Online Subsystem Steam** plugin creates the lobby, which Unreal calls a *session*. It also tells your game when a player accepts an invite. Cheetah opens the room, and joins it:

{% code title="SteamMatch.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "PurrMatch.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "SteamMatch.generated.h"

UCLASS()
class USteamMatch : public UGameInstanceSubsystem
{
	GENERATED_BODY()

	UPurrMatch* Match() const
	{
		return GetGameInstance()->GetSubsystem<UPurrMatch>();
	}

	// Yours: create the Steam session, with the code in its settings
	void CreateSteamSession(const FString& Room);

public:
	void Host()
	{
		Match()->Open(FPurrSessionDone::CreateWeakLambda(this,
			[this](const FPurrSessionResult& Result)
		{
			if (Result.bOk) CreateSteamSession(Result.Room);
			else UE_LOG(LogTemp, Error, TEXT("%s"), *Result.Message);
		}));
	}

	// For a friend who accepted: the code from the session's settings
	void Join(const FString& Room)
	{
		Match()->Join(Room, FPurrSessionDone::CreateWeakLambda(this,
			[](const FPurrSessionResult& Result)
		{
			if (Result.bOk) return;
			UE_LOG(LogTemp, Error, TEXT("%s"), *Result.Message);
		}));
	}
};
```
{% endcode %}

Don't travel to the session's address, as you would with Unreal's own networking. `Join` takes the player into the match.
{% endtab %}
{% endtabs %}

## Next

* [Session: all calls and events](../multiplayer/where-a-match-is-played/session.md): leave a match, and show why it ended.
* [Choose who can join](../multiplayer/who-may-join.md): check that a player's Steam account is real.
