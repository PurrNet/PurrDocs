---
description: Let players invite their Steam friends into a Cheetah match, with a basic Steamworks.NET lobby.
---

# Steam lobbies with Steamworks.NET

At the end of this guide, a player presses **Host** and invites a friend on Steam. The friend accepts, and both are in the same match.

The match itself doesn't run through Steam. Cheetah opens a room on PurrNet's relay, and the Steam lobby only carries the **room code** to your friends:

1. The host opens a Cheetah room and gets its code.
2. The host creates a Steam lobby and stores the code in it.
3. A friend joins the lobby, reads the code and joins the room.

## Before you start

You need:

* A game that already works with Cheetah, with a `PurrRunner` in its scene. If you don't have one, make [your first game](../../getting-started/your-first-game.md).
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

Everyone needs the same build. If a friend can't join, [Fix a refused join](../../multiplayer/refused-joins.md) lists the reasons.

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
* **Link a PurrNet project.** A released game can't open rooms without one. It is free: [Link your project](../../multiplayer/where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release).
* **Replace the `OnGUI` button** with a button in your own menu that calls `Host`. Make the method `public` first.

## Next

* [Host, join and leave](../../multiplayer/where-a-match-is-played.md): leave a match, and show players why a join failed.
* [Choose who can join](../../multiplayer/who-may-join.md): check that a player's Steam account is real.
