---
description: "API reference of Cheetah for Unity. Host, join and leave a match, choose who may join, and send packets."
---

# Session, joining and network

To learn how to use this, read [Host, join and leave](../../multiplayer/where-a-match-is-played.md), [Choose who can join](../../multiplayer/who-may-join.md) or [Send packets: voice chat and cursors](../../multiplayer/packets.md).

## Session

`struct Session`

This machine's connection to a match. Read it in views and local handlers, and call `Open`, `Join`, `Kick` and the others there.

| Property | What it is |
|---|---|
| `SessionState state` | Whether this machine is offline, joining or in a match. |
| `PlayerID player` | This machine's player. |
| `int ping` | The round trip time to the machine that runs the match, in milliseconds. |
| `bool server` | Whether this machine runs the match. |
| `bool open` | Whether others can join the match this machine runs. |
| `string room` | The code others use to join the match. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `string region` | Where the match's Consensus room is, like "france", for everyone in it. "" in any other match, and in none. After a join it can take a moment to be known. |
{% endversion %}

| Property | What it is |
|---|---|
| `string invite` | What to send others so they can join: a link on the web, a code elsewhere. |

{% version range=">=0.53.0" %}
| Property | What it is |
|---|---|
| `static IReadOnlyList<PlayerID> players` | The players in this machine's match, itself too. Empty when it is in no match. |
{% endversion %}

| Method | What it does |
|---|---|
| `static void Start()` | Leaves the current match and starts a new one on this machine, in `Main`. Others can't join until you call `Open`. |
| `static void Start<TScene>(TScene scene)` | Starts a match on this machine, in `scene`. |
| `static void Open()` | Lets others join this machine's match with the code in `Session.room`, or directly on the default port (7777, or the Unity transport's Server Port). The web has no port. With no match running, starts one that others can join, in the scenes loaded or loading. |
| `static void Open(int port)` | Lets others join this machine's match with the code in `Session.room`, or directly on `port`. The web has no port. With no match running, starts one that others can join, in the scenes loaded or loading. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `static void Open(string code)` | Lets others join this machine's match with a room code of your own, like `Session.Open(code: "K7QF2M")`. A code has 6 letters and digits, without I, O, 0 and 1. With Purr Transport, it's the room's name: up to 63 letters, digits, spaces and symbols. If another room has it, the room doesn't open and the player is told to use another code. Codes people choose are easier to guess than random ones. |
{% endversion %}

| Method | What it does |
|---|---|
| `static void Close()` | Stops new players from joining this machine's match. Players already in it stay. |
| `static void Kick(PlayerID player, string message = "")` | Removes a player from this machine's match. They get `Disconnected` with the reason `Kicked` and your `message`. |
| `static void KickAll(string message = "")` | Removes every player on another machine from this machine's match, with your `message`. |
| `static void Ban(PlayerID player, string message = "")` | Kicks a player and stops them from joining this match again. |
| `static void Unban(PlayerID player)` | Lets a banned player join the match again. |
| `static void Join(string code)` | Leaves the current match and joins the one with this code (the host's `Session.room`). |
| `static void Connect(string address, int port = 7777)` | Leaves the current match and joins the one at `address`, like "192.168.1.5", on `port`. |

{% version range=">=0.53.0" %}
| Method | What it does |
|---|---|
| `static Task<SessionResult> JoinAsync(string code, string scene = null)` | Joins the match with this code, like `Join`, and tells you how it went: `result.ok` says whether this machine is in the match, and `result.message` why not, in words to show. From a menu, pass the level as `scene`. It loads in the menu's place once this machine is in the match. If joining fails, the menu stays. |
{% endversion %}

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `static Task<SessionResult> OpenAsync(string scene = null, string code = null)` | Lets others join this machine's match, like `Open`, and returns once they can, with the code in `result.room`. From a menu, pass the level as `scene`: a match starts in it, and it loads in the menu's place. `code` is a room code of your own, as `Open(code)` takes it. If another room has it, `result.message` says so. |
{% endversion %}

{% version range=">=0.53.0" %}
| Method | What it does |
|---|---|
| `static Task<SessionResult> OpenAsync(int port, string scene = null)` | Lets others join this machine's match, like `Open(port)`, and returns once they can. A match on a port can have no code: `result.room` is "" then, and `result.message` says why. |
| `static Task<SessionResult> ConnectAsync(string address, int port = 7777, string scene = null)` | Joins the match at `address`, like `Connect`, and tells you how it went. `scene` is the level to load in a menu's place, as in `JoinAsync`. |
{% endversion %}

| Method | What it does |
|---|---|
| `static void Leave()` | Leaves the match. `Disconnected` is sent when it is done. |
| `static void End()` | Ends this machine's match for everyone. Players get `Disconnected` with the reason `Ended`. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `static bool SendPacket<T>(T packet)` | Sends a packet to every other player's machine that subscribes to `T`. Packets aren't part of the match and can get lost: use a command for anything the match must know. A packet holds up to 512 bytes, and a machine sends each type up to 60 times a second. Returns false if it can't be sent, with a warning that says why. |
| `static bool SendPacket<T>(T packet, PlayerID player)` | Sends a packet to one player, if their machine subscribes to `T`. |
| `static bool SendPacket<T>(T packet, IReadOnlyList<PlayerID> players)` | Sends a packet to these players, like a team. An empty list sends it to nobody. |
| `static void Subscribe<T>(Action<PlayerID, T> handler)` | Calls `handler` with each `T` another player sends to this machine, and who sent it. Subscribe in `OnEnable` and unsubscribe in `OnDisable`. It keeps working in the next match. |
| `static void Unsubscribe<T>(Action<PlayerID, T> handler)` | Stops calling `handler` for `T`. |
{% endversion %}

| Method | What it does |
|---|---|
| `static void Watch(float3 center, float3 size)` | Makes an area of a sharded world visible to this machine, wherever its player is, until `Session.Unwatch`. |
| `static void Watch(float2 center, float2 size)` | Makes an area of a sharded 2D world visible to this machine, wherever its player is, until `Session.Unwatch`. |
| `static void Unwatch()` | Stops watching the area given to `Session.Watch`. |

{% version range="[0.53.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `static Task<SessionResult> OpenAsync(string scene = null)` | Lets others join this machine's match, like `Open`, and returns once they can, with the code in `result.room`. From a menu, pass the level as `scene`: a match starts in it, and it loads in the menu's place. |
{% endversion %}

{% version range=">=0.53.0" %}
| Event | When it happens |
|---|---|
| `static Action Connected` | Called when this machine is in a match: one it joined, or one of its own. `Session.players` has everyone in it by then. Not called again when another player takes over as host. |
| `static Action<string> RoomChanged` | Called when the code others join by changes. "" once the match is closed or this machine is out of it. |
| `static Action<PlayerID> PlayerJoined` | Called when a player joins this machine's match. Players already in it when `Connected` is called are in `Session.players`. |
| `static Action<PlayerID> PlayerLeft` | Called when a player leaves this machine's match. |
| `static Action<bool> HostChanged` | Called when the host leaves and another player's machine takes over: true if it is this machine. |
{% endversion %}

| Event | When it happens |
|---|---|
| `static Action<DisconnectReason, string> Disconnected` | Called when this machine leaves a match, is removed from one or can't join one, with the reason and a message to show ("" if there is none). Add a handler in `OnEnable` and remove it in `OnDisable`. |

{% version range=">=0.53.0" %}
## SessionResult

`struct SessionResult`

How a call of [`Session.JoinAsync`](#session), `OpenAsync` or `ConnectAsync` went.

| Property | What it is |
|---|---|
| `bool ok` | Whether this machine is in the match, or others can join the one it opened. |
| `DisconnectReason reason` | Why it failed. `Left` if another [`Session`](#session) call took its place. |
| `string message` | Why it failed, in words to show the player. "" if there is nothing to add. |
| `string room` | The code others join the match with. "" for a match without one. |
{% endversion %}

## SessionState

`enum SessionState`

Where this machine is in joining a match.

| Value | What it means |
|---|---|
| `Offline` | In no match. |
| `Connecting` | Joining a match. |
| `Connected` | In a match. |

## DisconnectReason

`enum DisconnectReason`

Why this machine left a match.

| Value | What it means |
|---|---|
| `Left` | This machine left. |
| `TimedOut` | The host stopped answering, or never did. |
| `WrongBuild` | The host runs another build of the game. The message says what differs. |
| `ServerLeft` | The host's machine left, which ended the match. |
| `Failed` | The match couldn't start or be found, like when the port is in use or the room code is wrong. |
| `Ended` | The match ended. |
| `Kicked` | The host kicked this player. |
| `Banned` | The host banned this player until the match ends. |
| `Full` | The match is full. |
| `Closed` | The host closed the match to new players. |
| `Denied` | The game's MatchAuthenticator refused this player. |

## PurrHostingMode

`enum PurrHostingMode`

Who runs the game's matches, where no PurrNet network carries them.

| Value | What it means |
|---|---|
| `ProjectDefault` | What Project Settings > PurrNet Cheetah says. A runner saved before the setting existed has this. |
| `PlayerHosted` | The player who opens the match runs it for the others. |
| `Consensus` | No player hosts: the relay orders inputs, every machine runs the match, and it goes on when anyone leaves. |

{% version range=">=0.56.0" %}
| Value | What it means |
|---|---|
| `DedicatedServer` | A server you deploy runs the matches, and players join it. [`Session.Open()`](#session) has nothing to open. |
| `SinglePlayer` | One player and no network. [`Session.Start()`](#session) starts the match, and nobody can join it. |
{% endversion %}

{% version range=">=0.58.0" %}
## LateJoiners

`enum LateJoiners`

How a player who joins a Consensus match under way gets its state: the `lateJoiners` setting.

| Value | What it means |
|---|---|
| `Checked` | Their machine plays every tick since the start itself, so a cheater can't give them a false match. If that would take longer than `lateJoinLimit`, they take a player's copy. |
| `AlwaysChecked` | Their machine plays every tick itself, however long it takes. |
| `NeverChecked` | They take a player's copy right away, for the fastest joins. |
{% endversion %}

{% version range=">=0.58.0" %}
## PurrLateJoiners

`enum PurrLateJoiners`

How a player who joins a Consensus match under way gets its state ([`PurrRunner.lateJoiners`](components.md#purrrunner)).

| Value | What it means |
|---|---|
| `ProjectDefault` | What Project Settings > PurrNet Cheetah > Match or `[assembly: Settings]` says. |
| `Checked` | Plays every tick since the start on this machine, so a cheater can't give it a false state. If that would take longer than the time limit, it takes a player's copy instead. |
| `AlwaysChecked` | The same with no time limit: it never takes a copy, however long the join takes. |
| `NeverChecked` | Takes a player's copy right away, for the fastest joins. |
{% endversion %}

## MatchAuthenticator

`class MatchAuthenticator`

Checks who can join. Derive from `MatchAuthenticator`.

`class MatchAuthenticator<T> : MatchAuthenticator`

Checks who can join a match, like with a Steam ticket, a login token or a password. Set it once with `[assembly: Settings(authenticator = typeof(SteamAuth))]`. On each join, `MatchAuthenticator.GetClientPayload` runs on the joining machine, then `MatchAuthenticator.ValidateClientPayload` on the host. The player is in the match only once it accepts. With a dedicated server, the check runs in its own program without the engine.

It has everything [`MatchAuthenticator`](#matchauthenticator) has, and:

| Method | What it does |
|---|---|
| `Task<T> GetClientPayload()` | Runs on the joining machine. Returns proof of who the player is. To cancel the join, throw an exception. Its message is shown to the player. |
| `Task<AuthenticationResult> ValidateClientPayload(T payload)` | Runs on the host, for up to 30 seconds. Checks `payload` and returns who sent it. Don't trust anything in it until you've checked it. |

## AuthenticationResult

`struct AuthenticationResult`

The result of checking a joining player: `AuthenticationResult.Accept` or `AuthenticationResult.Deny`.

| Property | What it is |
|---|---|
| `bool accepted` | True if the player can join. |
| `string account` | The player's account, if they can join. |
| `string message` | What the player is told, if they can't join. |

| Method | What it does |
|---|---|
| `static AuthenticationResult Accept(string account)` | Lets the player in. `account` must be unique to the player and never change, like a Steam ID. A player who joins again with the same account gets their place back while the slot is still theirs. |
| `static AuthenticationResult Deny(string message)` | Refuses the player and shows them `message`, up to 255 bytes. |

{% version range=">=0.59.0" %}
## IPacket

`interface IPacket`

A struct players' machines send each other outside the match, like a voice chat's sound or a cursor. Send one with [`Session.SendPacket`](#session) and hear one with [`Session.Subscribe`](#session).

Packets aren't part of the match: one can be lost, arrive twice or arrive late, and nothing resends it. Use a command for anything the match must know. A packet holds up to 512 bytes: numbers, text, players, entities, lists, arrays, and structs of those.

```csharp
public struct VoiceFrame : IPacket { public ushort sequence; public byte[] data; }
```
{% endversion %}

## IPurrNetwork

`interface IPurrNetwork`

Carries matches over a network of your own. Set it as [`PurrRunner.network`](components.md#purrrunner), or put it beside the runner as a component. PurrNet's transports need none: a runner finds them by itself.

| Property | What it is |
|---|---|
| `int Datagram` | The largest datagram it carries in one unreliable message, in bytes. 0 means 1,200 or more. A match needs 800. |

| Method | What it does |
|---|---|
| `void BeforeFrame(PurrRunner runner)` | Called before the game's frame. Hand in what arrived since the last one with `NetworkIn`, and say with `NetworkPeer` that a connection was made. |
| `void AfterFrame(PurrRunner runner)` | Called after the game's frame. Say which connections ended, send what `NetworkOut` gives, then do what `NetworkState` asks. |
| `void Stop(PurrRunner runner)` | Called when the game ends. Send what `NetworkOut` still has, then stop. |

## IPurrNetworkPlayers

`interface IPurrNetworkPlayers`

A network with players of its own. A player's [`PlayerID`](match.md#playerid) then has the number that network gave them.

## IPurrNetworkReceive

`interface IPurrNetworkReceive`

A network whose messages are read by another script, later in the frame than the runner.

| Method | What it does |
|---|---|
| `void Receive()` | Called when the runner's frame begins. Read what arrived, so this frame has it. |

## IPurrNetworkScenes

`interface IPurrNetworkScenes`

A network that also loads and unloads the match's scenes.

| Method | What it does |
|---|---|
| `bool Load(PurrRunner runner, string path, out bool began)` | Called when the match has a scene that isn't open here. True if the network sees to it, and `began` says whether it's loading here now. False lets the runner load it. |
| `bool Unload(PurrRunner runner, Scene scene, out bool began)` | Called when a scene left the match. True if the network sees to it, and `began` says whether it's unloading here now. False lets the runner unload it. |
| `bool Unloaded(PurrRunner runner, Scene scene)` | Called when a scene of the match was unloaded and the runner didn't ask. True if the network did it, which takes it out of the match. False loads it again. |

## IPurrNetworkStart

`interface IPurrNetworkStart`

A network that also decides when the game starts, and how. The runner waits until `IPurrNetworkStart.Start` says something.

| Property | What it is |
|---|---|
| `string Start` | Null while nothing starts. Else what the game starts with: `--host`, `--host --no-player`, `--join` and a code, `--start` to play alone, or `""` to start in no match. |

## IPurrNetworkViews

`interface IPurrNetworkViews`

A network with objects of its own on the GameObjects that show the match's entities.

| Method | What it does |
|---|---|
| `void Bound(PurrRunner runner, PurrEntity view)` | Called when a GameObject starts to show an entity of the match. |
| `void Unbound(PurrRunner runner, PurrEntity view)` | Called when a GameObject stops showing an entity, before it goes back to a pool or is destroyed. Also when the game ends. |

## PurrManagerNetwork

`class PurrManagerNetwork`

Runs matches on the connection of the project's `NetworkManager`. The PurrNet server runs the match, and clients join it once PurrNet accepts them. The runner waits until PurrNet is connected.

Scenes the match loads use PurrNet's scene module, and scenes loaded with that module enter the match if they have simulated objects.

You don't add this yourself: the runner creates it in a project with a `NetworkManager`.

| Property | What it is |
|---|---|
| `int Datagram` | The largest datagram it carries in one unreliable message, in bytes. 0 means 1,200 or more. A match needs 800. |
| `string Start` | Null while nothing starts. Else what the game starts with: `--host`, `--host --no-player`, `--join` and a code, `--start` to play alone, or `""` to start in no match. |

| Method | What it does |
|---|---|
| `void Bound(PurrRunner from, PurrEntity view)` | Called when a GameObject starts to show an entity of the match. |
| `void Unbound(PurrRunner from, PurrEntity view)` | Called when a GameObject stops showing an entity, before it goes back to a pool or is destroyed. Also when the game ends. |
| `bool PlayerOf(uint player, out PlayerID who)` | Finds the PurrNet player with this number in the match (1 and up), like [`Session.player`](#session). A player who left is still found until the number is used again. False outside a match, if nobody had that number, or for a server without a client. |
| `void BeforeFrame(PurrRunner from)` | Called before the game's frame. Hand in what arrived since the last one with `NetworkIn`, and say with `NetworkPeer` that a connection was made. |
| `void AfterFrame(PurrRunner from)` | Called after the game's frame. Say which connections ended, send what `NetworkOut` gives, then do what `NetworkState` asks. |
| `void Stop(PurrRunner from)` | Called when the game ends. Send what `NetworkOut` still has, then stop. |
| `bool Load(PurrRunner from, string path, out bool began)` | Called when the match has a scene that isn't open here. True if the network sees to it, and `began` says whether it's loading here now. False lets the runner load it. |
| `bool Unload(PurrRunner from, Scene scene, out bool began)` | Called when a scene left the match. True if the network sees to it, and `began` says whether it's unloading here now. False lets the runner unload it. |
| `bool Unloaded(PurrRunner from, Scene scene)` | Called when a scene of the match was unloaded and the runner didn't ask. True if the network did it, which takes it out of the match. False loads it again. |

## PurrMatchAuthentication

`class PurrMatchAuthentication : AuthenticationBehaviour<string, PurrMatchDenial>`

The game's authenticator (`[assembly: Settings(authenticator = ...)]`, or Project Settings') on PurrNet's connection, so a player gets its PlayerID once its check accepted it. The package puts one on every NetworkManager that has no authenticator of its own, before it starts. The player's cookie in PurrNet is its account's SHA-256, which is what Purr's own networks keep of it: the same account gets the same PlayerID back. `onDeniedByServer` says why this machine was turned away, as the runner's Message does.

## PurrMatchTransport

`class PurrMatchTransport : MonoBehaviour`

Runs matches on a PurrNet transport, without a `NetworkManager`. [`Session.Open()`](#session) listens on it and `Session.Join(text)` connects through it.

It is added next to a PurrNet transport (like UDP Transport) when you press Play. Add it yourself to choose a transport on another object, or if the scene has several.

| Property | What it is |
|---|---|
| `int Datagram` | The largest datagram it carries in one unreliable message, in bytes. 0 means 1,200 or more. A match needs 800. |

| Method | What it does |
|---|---|
| `void BeforeFrame(PurrRunner from)` | Called before the game's frame. Hand in what arrived since the last one with `NetworkIn`, and say with `NetworkPeer` that a connection was made. |
| `void AfterFrame(PurrRunner from)` | Called after the game's frame. Say which connections ended, send what `NetworkOut` gives, then do what `NetworkState` asks. |
| `void Stop(PurrRunner from)` | Called when the game ends. Send what `NetworkOut` still has, then stop. |

## PurrStartContext

`static class PurrStartContext`

Which of [`PurrStartFlags`](#purrstartflags) this process is. As PurrNet's ApplicationContext.

| Property | What it is |
|---|---|
| `bool IsMainEditor` | Whether this is the editor, and not a clone of it. |
| `bool IsServerBuild` | Whether this is a server build, or a build started with no window (`-batchmode`). |
| `bool IsClientBuild` | Whether this is a build that players play. |
| `string Name` | What this process is, by the flag's name. |

| Method | What it does |
|---|---|
| `bool Has(PurrStartFlags flags)` | Whether this process is one `flags` names. |

## PurrStartFlags

`enum PurrStartFlags`

Where a [`PurrRunner`](components.md#purrrunner) starts, hosts or joins a match by itself as the game starts. As PurrNet's StartFlags. Anywhere else, the match starts once the game calls [`Session`](#session).

| Value | What it means |
|---|---|
| `None` | Nowhere. |
| `Editor` | The editor, when you press Play. |
| `Clone` | A clone of the editor: another editor on a copy of the project, as ParrelSync and Multiplayer Play Mode make. |
| `ClientBuild` | A built player with a window. |
| `ServerBuild` | A build made for a server (UNITY_SERVER), or a built player run with -batchmode. |
