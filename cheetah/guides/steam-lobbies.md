---
description: Let players invite their Steam friends into a Cheetah match, with a basic Steam lobby.
---

# Steam lobbies

With a Steam lobby, a player presses **Host** and invites a friend on Steam. The friend accepts, and both are in the same match.

The match itself doesn't run through Steam. Cheetah opens a room on PurrNet's relay, and the Steam lobby only carries the **room code** to your friends:

1. The host opens a Cheetah room and gets its code.
2. The host creates a Steam lobby and stores the code in it.
3. A friend joins the lobby, reads the code and joins the room.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/fs51aXSRhkg" when="available" %}

## Before you start

You need:

* A game that already works with Cheetah, with a `PurrRunner` in its scene. If you don't have one, make [your first game](../getting-started/your-first-game.md).
* Steam, running and signed in on your computer.
* For the last step, a second computer with another Steam account. One account can't join its own lobby as a second player.

## Step 1: install Steamworks.NET

1. Open **Window > Package Manager**.
2. Press **+** > **Install package from git URL...**.
3. Paste this URL and press **Install**:

```
https://github.com/rlabrecque/Steamworks.NET.git?path=/com.rlabrecque.steamworks.net
```

To always get the version this guide was written with, add `#2025.165.0` to the end of the URL.

The package creates a file named `steam_appid.txt` in your project's folder, beside `Assets`. It holds `480`, the ID of Spacewar, Valve's test game. Steam shows you as playing Spacewar until you put your own app ID there.

## Step 2: connect to Steam

Create a script named `SteamLobby` and add it to the `PurrRunner` object in your scene:

{% code title="SteamLobby.cs" %}
```csharp
using Steamworks;
using UnityEngine;

public class SteamLobby : MonoBehaviour
{
    private void Awake()
    {
        if (!SteamAPI.Init())
        {
            Debug.LogError("Steam isn't running", this);
            enabled = false;
            return;
        }

        Debug.Log($"Successfully connected as: {SteamFriends.GetPersonaName()}");
    }

    private void Update()
    {
        SteamAPI.RunCallbacks();
    }

    private void OnDestroy()
    {
        SteamAPI.Shutdown();
    }
}
```
{% endcode %}

`SteamAPI.RunCallbacks()` is what makes Steam's answers arrive. Without it, none of the callbacks in the next step run.

**Test it:** press Play. The Console shows your Steam name, and your friends see you playing Spacewar.

## Step 3: create a lobby

Steam answers through *callbacks*: you ask for something, and Steam calls your method when it's done. Add three fields at the top of the class:

```csharp
private Callback<LobbyCreated_t> lobbyCreated;
private Callback<GameLobbyJoinRequested_t> joinRequested;
private Callback<LobbyEnter_t> lobbyEntered;
```

Connect them at the end of `Awake`:

```csharp
lobbyCreated = Callback<LobbyCreated_t>.Create(OnLobbyCreated);
joinRequested = Callback<GameLobbyJoinRequested_t>.Create(OnJoinRequested);
lobbyEntered = Callback<LobbyEnter_t>.Create(OnLobbyEntered);
```

Then add the methods, and a button to host with:

```csharp
private void Host()
{
    SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);   // at most 4 players
}

private void OnLobbyCreated(LobbyCreated_t created)
{
    Debug.Log($"Lobby Created: {created.m_eResult}");
}

private void OnJoinRequested(GameLobbyJoinRequested_t param)
{
    SteamMatchmaking.JoinLobby(param.m_steamIDLobby);
}

private void OnLobbyEntered(LobbyEnter_t param)
{
    var lobby = new CSteamID(param.m_ulSteamIDLobby);
    Debug.Log($"Players in lobby: {SteamMatchmaking.GetNumLobbyMembers(lobby)}");
}

private void OnGUI()
{
    if (GUILayout.Button("Host"))
        Host();
}
```

| Callback | When it runs |
| --- | --- |
| `LobbyCreated_t` | Your lobby was created, or couldn't be. |
| `GameLobbyJoinRequested_t` | You accepted an invite, or pressed **Join Game** on a friend. |
| `LobbyEnter_t` | You are in a lobby. It also runs for the host, in their own lobby. |

**Test it:** press Play, then **Host**. The Console shows `Lobby Created: k_EResultOK` and `Players in lobby: 1`.

## Step 4: open the match

Now the Host button also opens a Cheetah room, and the lobby carries its code.

First, stop the match from starting by itself. Select your `PurrRunner` and set **Auto Start** to **Nothing**.

At the top of the script, add this line, so it can call Cheetah's `Session`:

```csharp
using Session = PurrNet.Cheetah.Session;
```

Add a field for the code:

```csharp
private string room;
```

Replace `Host` and `OnLobbyCreated`:

```csharp
private async void Host()
{
    var result = await Session.OpenAsync();
    if (!result.ok)
    {
        Debug.LogError(result.message);
        return;
    }

    room = result.room;
    SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);
}

private void OnLobbyCreated(LobbyCreated_t created)
{
    Debug.Log($"Lobby Created: {created.m_eResult}");

    if (created.m_eResult != EResult.k_EResultOK)
        return;

    var lobby = new CSteamID(created.m_ulSteamIDLobby);
    SteamMatchmaking.SetLobbyData(lobby, "room", room);
}
```

The room opens before the lobby, so the code is ready when the lobby is created.

## Step 5: join the match

Replace `OnLobbyEntered`. Everyone except the lobby's owner reads the code and joins the room:

```csharp
private async void OnLobbyEntered(LobbyEnter_t param)
{
    var lobby = new CSteamID(param.m_ulSteamIDLobby);
    Debug.Log($"Players in lobby: {SteamMatchmaking.GetNumLobbyMembers(lobby)}");

    if (SteamMatchmaking.GetLobbyOwner(lobby) == SteamUser.GetSteamID())
        return;

    room = SteamMatchmaking.GetLobbyData(lobby, "room");
    var result = await Session.JoinAsync(room);
    if (!result.ok)
        Debug.LogError(result.message);
}
```

## Step 6: keep the script when the scene loads again

Joining a match loads its scene again. That would destroy this script and shut Steam down, so keep the first copy and remove any new one.

Add a field:

```csharp
private static SteamLobby instance;
```

Add this at the start of `Awake`:

```csharp
if (instance)
{
    Destroy(gameObject);
    return;
}

instance = this;
DontDestroyOnLoad(gameObject);
```

And let only the kept copy shut Steam down:

```csharp
private void OnDestroy()
{
    if (instance == this)
        SteamAPI.Shutdown();
}
```

**Test it:** press Play. Nothing starts by itself. Press **Host**, and your player appears in the match.

## Step 7: play with a friend

1. Make a build of your game.
2. Copy `steam_appid.txt` from your project's folder into the build's folder, beside the `.exe`. Without it, a game that isn't started from Steam can't connect to Steam.
3. Send the whole folder to your friend.
4. Both start Steam, then the game.
5. Press **Host**. In your Steam friends list, right-click your friend and choose **Invite to Game**.
6. Your friend accepts the invite and joins your match.

Both games must be running before the invite is accepted. Until your game has its own app ID, Steam would start Spacewar instead.

Everyone needs the same build. If a friend can't join, [Fix a refused join](../multiplayer/refused-joins.md) lists the reasons.

## The whole script

{% code title="SteamLobby.cs" %}
```csharp
using Steamworks;
using UnityEngine;
using Session = PurrNet.Cheetah.Session;

public class SteamLobby : MonoBehaviour
{
    private static SteamLobby instance;

    private string room;

    private Callback<LobbyCreated_t> lobbyCreated;
    private Callback<GameLobbyJoinRequested_t> joinRequested;
    private Callback<LobbyEnter_t> lobbyEntered;

    private void Awake()
    {
        if (instance)
        {
            Destroy(gameObject);
            return;
        }

        instance = this;
        DontDestroyOnLoad(gameObject);

        if (!SteamAPI.Init())
        {
            Debug.LogError("Steam isn't running", this);
            enabled = false;
            return;
        }

        Debug.Log($"Successfully connected as: {SteamFriends.GetPersonaName()}");
        lobbyCreated = Callback<LobbyCreated_t>.Create(OnLobbyCreated);
        joinRequested = Callback<GameLobbyJoinRequested_t>.Create(OnJoinRequested);
        lobbyEntered = Callback<LobbyEnter_t>.Create(OnLobbyEntered);
    }

    private void Update()
    {
        SteamAPI.RunCallbacks();
    }

    private void OnDestroy()
    {
        if (instance == this)
            SteamAPI.Shutdown();
    }

    private async void Host()
    {
        var result = await Session.OpenAsync();
        if (!result.ok)
        {
            Debug.LogError(result.message);
            return;
        }

        room = result.room;
        SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);
    }

    private void OnLobbyCreated(LobbyCreated_t created)
    {
        Debug.Log($"Lobby Created: {created.m_eResult}");

        if (created.m_eResult != EResult.k_EResultOK)
            return;

        var lobby = new CSteamID(created.m_ulSteamIDLobby);
        SteamMatchmaking.SetLobbyData(lobby, "room", room);
    }

    private void OnJoinRequested(GameLobbyJoinRequested_t param)
    {
        SteamMatchmaking.JoinLobby(param.m_steamIDLobby);
    }

    private async void OnLobbyEntered(LobbyEnter_t param)
    {
        var lobby = new CSteamID(param.m_ulSteamIDLobby);
        Debug.Log($"Players in lobby: {SteamMatchmaking.GetNumLobbyMembers(lobby)}");

        if (SteamMatchmaking.GetLobbyOwner(lobby) == SteamUser.GetSteamID())
            return;

        room = SteamMatchmaking.GetLobbyData(lobby, "room");
        var result = await Session.JoinAsync(room);
        if (!result.ok)
            Debug.LogError(result.message);
    }

    private void OnGUI()
    {
        if (GUILayout.Button("Host"))
            Host();
    }
}
```
{% endcode %}

## Before you release

* **Use your own app ID.** Replace `480` in `steam_appid.txt` with the ID Steam gave your game. Don't ship that file: a game started from Steam already knows its ID.
* **Link a PurrNet project.** A released game can't open rooms without one. It is free: [Link your project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
* **Replace the `OnGUI` button** with a button in your own menu that calls `Host`. Make the method `public` first.
{% endtab %}

{% tab title="Godot" %}
## Before you start

You need:

* A game that already works with Cheetah. If you don't have one, make [your first game](../getting-started/your-first-game.md).
* Steam, running and signed in on your computer.
* For the last step, a second computer with another Steam account. One account can't join its own lobby as a second player.

## Step 1: install GodotSteam

1. Open the **AssetLib** tab at the top of the editor.
2. Search for **GodotSteam** and pick **GodotSteam GDExtension 4.4+**.
3. Download it, press **Install** and restart the editor.

This guide was written with GodotSteam 4.24.

## Step 2: connect to Steam

1. Create a script named `steam_lobby.gd`:

{% code title="steam_lobby.gd" %}
```gdscript
extends Node


func _ready() -> void:
	var steam := Steam.steamInitEx(480)
	if steam["status"] != Steam.STEAM_API_INIT_RESULT_OK:
		push_error("Can't connect to Steam: %s" % steam["verbal"])
		set_process(false)
		return

	print("Successfully connected as: ", Steam.getPersonaName())


func _process(_delta: float) -> void:
	Steam.run_callbacks()
```
{% endcode %}

2. Open **Project > Project Settings > Globals > Autoload** and add the script, with the name `SteamLobby`. An autoload stays when the scene changes, so Steam stays connected when you join a match.

`480` is the app ID of Spacewar, Valve's test game. Steam shows you as playing Spacewar until you put your own app ID there.

`Steam.run_callbacks()` is what makes Steam's answers arrive. Without it, none of the signals in the next step are emitted.

**Test it:** run the game. The Output panel shows your Steam name.

## Step 3: create a lobby

Steam answers through signals. Connect them at the end of `_ready`, and add a button to host with:

```gdscript
	Steam.lobby_created.connect(_on_lobby_created)
	Steam.join_requested.connect(_on_join_requested)
	Steam.lobby_joined.connect(_on_lobby_joined)

	var button := Button.new()
	button.text = "Host"
	button.pressed.connect(host)
	add_child(button)
```

Then add the methods:

```gdscript
func host() -> void:
	Steam.createLobby(Steam.LOBBY_TYPE_FRIENDS_ONLY, 4)    # at most 4 players


func _on_lobby_created(status: int, _lobby: int) -> void:
	print("Lobby created: ", status == Steam.RESULT_OK)


func _on_join_requested(lobby: int, _friend: int) -> void:
	Steam.joinLobby(lobby)


func _on_lobby_joined(lobby: int, _permissions: int, _locked: bool, response: int) -> void:
	if response != Steam.CHAT_ROOM_ENTER_RESPONSE_SUCCESS:
		push_error("Can't join the lobby")
		return

	print("Players in lobby: ", Steam.getNumLobbyMembers(lobby))
```

| Signal | When it is emitted |
| --- | --- |
| `lobby_created` | Your lobby was created, or couldn't be. |
| `join_requested` | You accepted an invite, or pressed **Join Game** on a friend. |
| `lobby_joined` | You are in a lobby, or couldn't join it. It is also emitted for the host, in their own lobby. |

**Test it:** run the game and press **Host**. The Output panel shows `Lobby created: true` and `Players in lobby: 1`.

## Step 4: open the match

Now the Host button also opens a Cheetah room, and the lobby carries its code.

First, stop the match from starting by itself. In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**.

Add a variable at the top of the script:

```gdscript
var _room := ""
```

Replace `host` and `_on_lobby_created`:

```gdscript
func host() -> void:
	var result := await Session.open_async()
	if not result.ok:
		push_error(result.message)
		return

	_room = result.room
	Steam.createLobby(Steam.LOBBY_TYPE_FRIENDS_ONLY, 4)    # at most 4 players


func _on_lobby_created(status: int, lobby: int) -> void:
	print("Lobby created: ", status == Steam.RESULT_OK)
	if status != Steam.RESULT_OK:
		return

	Steam.setLobbyData(lobby, "room", _room)
```

The room opens before the lobby, so the code is ready when the lobby is created.

## Step 5: join the match

Add this at the end of `_on_lobby_joined`. Everyone except the lobby's owner reads the code and joins the room:

```gdscript
	if Steam.getLobbyOwner(lobby) == Steam.getSteamID():
		return

	var result := await Session.join_async(Steam.getLobbyData(lobby, "room"))
	if not result.ok:
		push_error(result.message)
```

**Test it:** run the game and press **Host**. A new match starts, in a room your friends can join.

## Step 6: play with a friend

1. Export your game.
2. Keep the library files that Godot writes beside the game. GodotSteam needs them.
3. Send the whole folder to your friend.
4. Both start Steam, then the game.
5. Press **Host**. In your Steam friends list, right-click your friend and choose **Invite to Game**.
6. Your friend accepts the invite and joins your match.

Both games must be running before the invite is accepted. Until your game has its own app ID, Steam would start Spacewar instead.

Everyone needs the same build. If a friend can't join, [Fix a refused join](../multiplayer/refused-joins.md) lists the reasons.

## The whole script

{% code title="steam_lobby.gd" %}
```gdscript
extends Node

var _room := ""


func _ready() -> void:
	var steam := Steam.steamInitEx(480)
	if steam["status"] != Steam.STEAM_API_INIT_RESULT_OK:
		push_error("Can't connect to Steam: %s" % steam["verbal"])
		set_process(false)
		return

	print("Successfully connected as: ", Steam.getPersonaName())
	Steam.lobby_created.connect(_on_lobby_created)
	Steam.join_requested.connect(_on_join_requested)
	Steam.lobby_joined.connect(_on_lobby_joined)

	var button := Button.new()
	button.text = "Host"
	button.pressed.connect(host)
	add_child(button)


func _process(_delta: float) -> void:
	Steam.run_callbacks()


func host() -> void:
	var result := await Session.open_async()
	if not result.ok:
		push_error(result.message)
		return

	_room = result.room
	Steam.createLobby(Steam.LOBBY_TYPE_FRIENDS_ONLY, 4)    # at most 4 players


func _on_lobby_created(status: int, lobby: int) -> void:
	print("Lobby created: ", status == Steam.RESULT_OK)
	if status != Steam.RESULT_OK:
		return

	Steam.setLobbyData(lobby, "room", _room)


func _on_join_requested(lobby: int, _friend: int) -> void:
	Steam.joinLobby(lobby)


func _on_lobby_joined(lobby: int, _permissions: int, _locked: bool, response: int) -> void:
	if response != Steam.CHAT_ROOM_ENTER_RESPONSE_SUCCESS:
		push_error("Can't join the lobby")
		return

	print("Players in lobby: ", Steam.getNumLobbyMembers(lobby))
	if Steam.getLobbyOwner(lobby) == Steam.getSteamID():
		return

	var result := await Session.join_async(Steam.getLobbyData(lobby, "room"))
	if not result.ok:
		push_error(result.message)
```
{% endcode %}

## Before you release

* **Use your own app ID.** Replace `480` with the ID Steam gave your game.
* **Link a PurrNet project.** A released game can't open rooms without one. It is free: [Link your project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
* **Replace the button** with one in your own menu that calls `SteamLobby.host()`.
{% endtab %}

{% tab title="Godot C#" %}
## Before you start

You need:

* A game that already works with Cheetah. If you don't have one, make [your first game](../getting-started/your-first-game.md).
* Steam, running and signed in on your computer.
* For the last step, a second computer with another Steam account. One account can't join its own lobby as a second player.

## Step 1: install Steamworks.NET

1. Add the package to your game's `.csproj`, before `</Project>`:

```xml
<ItemGroup>
  <PackageReference Include="Steamworks.NET.AnyCPU" Version="2026.165.2" />
</ItemGroup>
```

2. In your project's folder, beside `project.godot`, create a text file named `steam_appid.txt` that contains only `480`.
3. Build the project.

Versions of this package after `2026.165.2` need .NET 10.

`480` is the app ID of Spacewar, Valve's test game. Steam shows you as playing Spacewar until you put your own app ID there.

## Step 2: connect to Steam

1. Create a script named `SteamLobby.cs`:

{% code title="SteamLobby.cs" %}
```csharp
using Godot;
using Steamworks;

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

        GD.Print($"Successfully connected as: {SteamFriends.GetPersonaName()}");
    }

    public override void _Process(double delta)
    {
        SteamAPI.RunCallbacks();
    }

    public override void _ExitTree()
    {
        SteamAPI.Shutdown();
    }
}
```
{% endcode %}

2. Open **Project > Project Settings > Globals > Autoload** and add the script, with the name `SteamLobby`. An autoload stays when the scene changes, so Steam stays connected when you join a match.

`SteamAPI.RunCallbacks()` is what makes Steam's answers arrive. Without it, none of the callbacks in the next step run.

**Test it:** run the game. The Output panel shows your Steam name.

## Step 3: create a lobby

Steam answers through *callbacks*: you ask for something, and Steam calls your method when it's done. Add three fields at the top of the class:

```csharp
private Callback<LobbyCreated_t> lobbyCreated;
private Callback<GameLobbyJoinRequested_t> joinRequested;
private Callback<LobbyEnter_t> lobbyEntered;
```

Connect them at the end of `_Ready`, and add a button to host with:

```csharp
lobbyCreated = Callback<LobbyCreated_t>.Create(OnLobbyCreated);
joinRequested = Callback<GameLobbyJoinRequested_t>.Create(OnJoinRequested);
lobbyEntered = Callback<LobbyEnter_t>.Create(OnLobbyEntered);

var button = new Button { Text = "Host" };
button.Pressed += Host;
AddChild(button);
```

Then add the methods:

```csharp
private void Host()
{
    SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);   // at most 4 players
}

private void OnLobbyCreated(LobbyCreated_t created)
{
    GD.Print($"Lobby Created: {created.m_eResult}");
}

private void OnJoinRequested(GameLobbyJoinRequested_t param)
{
    SteamMatchmaking.JoinLobby(param.m_steamIDLobby);
}

private void OnLobbyEntered(LobbyEnter_t param)
{
    var lobby = new CSteamID(param.m_ulSteamIDLobby);
    GD.Print($"Players in lobby: {SteamMatchmaking.GetNumLobbyMembers(lobby)}");
}
```

| Callback | When it runs |
| --- | --- |
| `LobbyCreated_t` | Your lobby was created, or couldn't be. |
| `GameLobbyJoinRequested_t` | You accepted an invite, or pressed **Join Game** on a friend. |
| `LobbyEnter_t` | You are in a lobby. It also runs for the host, in their own lobby. |

**Test it:** run the game and press **Host**. The Output panel shows `Lobby Created: k_EResultOK` and `Players in lobby: 1`.

## Step 4: open the match

Now the Host button also opens a Cheetah room, and the lobby carries its code.

First, stop the match from starting by itself. In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**.

At the top of the script, add this line, so it can call Cheetah's `Session`:

```csharp
using Session = PurrNet.Cheetah.Session;
```

Add a field for the code:

```csharp
private string room;
```

Replace `Host` and `OnLobbyCreated`:

```csharp
private async void Host()
{
    var result = await Session.OpenAsync();
    if (!result.Ok)
    {
        GD.PushError(result.Message);
        return;
    }

    room = result.Room;
    SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);   // at most 4 players
}

private void OnLobbyCreated(LobbyCreated_t created)
{
    GD.Print($"Lobby Created: {created.m_eResult}");

    if (created.m_eResult != EResult.k_EResultOK)
        return;

    var lobby = new CSteamID(created.m_ulSteamIDLobby);
    SteamMatchmaking.SetLobbyData(lobby, "room", room);
}
```

The room opens before the lobby, so the code is ready when the lobby is created.

## Step 5: join the match

Replace `OnLobbyEntered`. Everyone except the lobby's owner reads the code and joins the room:

```csharp
private async void OnLobbyEntered(LobbyEnter_t param)
{
    var lobby = new CSteamID(param.m_ulSteamIDLobby);
    GD.Print($"Players in lobby: {SteamMatchmaking.GetNumLobbyMembers(lobby)}");

    if (SteamMatchmaking.GetLobbyOwner(lobby) == SteamUser.GetSteamID())
        return;

    room = SteamMatchmaking.GetLobbyData(lobby, "room");
    var result = await Session.JoinAsync(room);
    if (!result.Ok)
        GD.PushError(result.Message);
}
```

**Test it:** run the game and press **Host**. A new match starts, in a room your friends can join.

## Step 6: play with a friend

1. Export your game.
2. Copy `steam_appid.txt` into the export's folder, beside the game. Without it, a game that isn't started from Steam can't connect to Steam.
3. Send the whole folder to your friend.
4. Both start Steam, then the game.
5. Press **Host**. In your Steam friends list, right-click your friend and choose **Invite to Game**.
6. Your friend accepts the invite and joins your match.

Both games must be running before the invite is accepted. Until your game has its own app ID, Steam would start Spacewar instead.

Everyone needs the same build. If a friend can't join, [Fix a refused join](../multiplayer/refused-joins.md) lists the reasons.

## The whole script

{% code title="SteamLobby.cs" %}
```csharp
using Godot;
using Steamworks;
using Session = PurrNet.Cheetah.Session;

public partial class SteamLobby : Node
{
    private string room;

    private Callback<LobbyCreated_t> lobbyCreated;
    private Callback<GameLobbyJoinRequested_t> joinRequested;
    private Callback<LobbyEnter_t> lobbyEntered;

    public override void _Ready()
    {
        if (!SteamAPI.Init())
        {
            GD.PushError("Steam isn't running");
            SetProcess(false);
            return;
        }

        GD.Print($"Successfully connected as: {SteamFriends.GetPersonaName()}");
        lobbyCreated = Callback<LobbyCreated_t>.Create(OnLobbyCreated);
        joinRequested = Callback<GameLobbyJoinRequested_t>.Create(OnJoinRequested);
        lobbyEntered = Callback<LobbyEnter_t>.Create(OnLobbyEntered);

        var button = new Button { Text = "Host" };
        button.Pressed += Host;
        AddChild(button);
    }

    public override void _Process(double delta)
    {
        SteamAPI.RunCallbacks();
    }

    public override void _ExitTree()
    {
        SteamAPI.Shutdown();
    }

    private async void Host()
    {
        var result = await Session.OpenAsync();
        if (!result.Ok)
        {
            GD.PushError(result.Message);
            return;
        }

        room = result.Room;
        SteamMatchmaking.CreateLobby(ELobbyType.k_ELobbyTypeFriendsOnly, 4);   // at most 4 players
    }

    private void OnLobbyCreated(LobbyCreated_t created)
    {
        GD.Print($"Lobby Created: {created.m_eResult}");

        if (created.m_eResult != EResult.k_EResultOK)
            return;

        var lobby = new CSteamID(created.m_ulSteamIDLobby);
        SteamMatchmaking.SetLobbyData(lobby, "room", room);
    }

    private void OnJoinRequested(GameLobbyJoinRequested_t param)
    {
        SteamMatchmaking.JoinLobby(param.m_steamIDLobby);
    }

    private async void OnLobbyEntered(LobbyEnter_t param)
    {
        var lobby = new CSteamID(param.m_ulSteamIDLobby);
        GD.Print($"Players in lobby: {SteamMatchmaking.GetNumLobbyMembers(lobby)}");

        if (SteamMatchmaking.GetLobbyOwner(lobby) == SteamUser.GetSteamID())
            return;

        room = SteamMatchmaking.GetLobbyData(lobby, "room");
        var result = await Session.JoinAsync(room);
        if (!result.Ok)
            GD.PushError(result.Message);
    }
}
```
{% endcode %}

## Before you release

* **Use your own app ID.** Replace `480` in `steam_appid.txt` with the ID Steam gave your game. Don't ship that file: a game started from Steam already knows its ID.
* **Link a PurrNet project.** A released game can't open rooms without one. It is free: [Link your project](../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
* **Replace the button** with one in your own menu that calls `Host`. Make the method `public` first.
{% endtab %}

{% tab title="Three.js" %}
## In a web game

A web page can't talk to Steam, so a game that runs in the browser has no Steam lobbies. To let friends join there, [send them a link](../multiplayer/where-a-match-is-played/relay-rooms.md#send-friends-a-link) with the room code in it.

## In a desktop app

A web game sold on Steam runs inside a desktop app, for example with Electron. The app can talk to Steam through a library such as [steamworks.js](https://github.com/ceifa/steamworks.js), and pass the room code to your page.

There is no step-by-step guide for this yet. In your page, the Cheetah part is two calls:

```ts
import { Session } from "@purrnet/cheetah";

// The host: open a room, then store this code in the Steam lobby's data.
export async function host(): Promise<string> {
    const result = await Session.open();
    if (!result.ok) throw new Error(result.message);
    return result.room;
}

// A friend who entered the lobby: join with the code from its data.
export async function join(room: string): Promise<void> {
    const result = await Session.join(room);
    if (!result.ok) throw new Error(result.message);
}
```
{% endtab %}

{% tab title="Unreal" %}
## In Unreal

Unreal has its own Steam support, the **Online Subsystem Steam** plugin. It creates the lobby, which Unreal calls a *session*, and tells your game when a player accepts an invite.

There is no step-by-step guide for this yet. The Cheetah part is two calls on `UPurrMatch`:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();

// The host: open a room, then store its code in the session's settings.
Match->Open(FPurrSessionDone::CreateWeakLambda(this, [this](const FPurrSessionResult& Result)
{
	if (Result.bOk) CreateSteamSession(Result.Room);    // your own method
	else UE_LOG(LogTemp, Error, TEXT("%s"), *Result.Message);
}));

// A friend who accepted the invite: join with the code from the session's settings.
Match->Join(Room, FPurrSessionDone::CreateWeakLambda(this, [](const FPurrSessionResult& Result)
{
	if (!Result.bOk) UE_LOG(LogTemp, Error, TEXT("%s"), *Result.Message);
}));
```

Players don't travel to the session's address, as they would in a game with Unreal's own networking. `Join` takes them into the match.
{% endtab %}
{% endtabs %}

## Next

* [Host, join and leave](../multiplayer/where-a-match-is-played.md): leave a match, and show players why a join failed.
* [Choose who can join](../multiplayer/who-may-join.md): check that a player's Steam account is real.
