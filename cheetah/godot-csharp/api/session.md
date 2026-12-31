---
description: "API reference of Cheetah for Godot C#. Host, join and leave a match, choose who may join, and send packets."
---

# Session, joining and network

To learn how to use this, read [Host, join and leave](../../multiplayer/where-a-match-is-played.md), [Choose who can join](../../multiplayer/who-may-join.md) or [Send packets: voice chat and cursors](../../multiplayer/packets.md).

## Session

`static class Session`

This machine's connection to a match: start or join one, and see who is in it.

| Property | What it is |
|---|---|
| `string Room` | The code others join this match with, or "". |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `string Region` | Where the match's Consensus room is, like "france", for everyone in it. "" in any other match, and in none. After a join it can take a moment to be known. |
{% endversion %}

{% version range=">=0.53.0" %}
| Property | What it is |
|---|---|
| `IReadOnlyList<PlayerID> Players` | Every player in the match, this machine's included. Empty when this machine is in no match. |
{% endversion %}

{% version range=">=0.44.0" %}
| Property | What it is |
|---|---|
| `float CorrectionSmoothing` | How softly objects move to their right place after a wrong prediction. 1 adapts to the player's ping, 2 takes twice as long, 0 jumps at once. Changes only what this machine shows. Starts as Project Settings > Cheetah > Correction Smoothing. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `LateJoiners? LateJoiners` | How this machine joins a Consensus match that's under way, over the game's `lateJoiners` setting, or null for that. It applies to the next join, so a game can always check its ranked matches and never those among friends. |
| `int LateJoinLimit` | With [`LateJoiners.Checked`](#latejoiners), how many seconds this machine may take to play the match from its start before it takes a player's copy instead: 1 to 3600, 20 unless you set it. Set [`LateJoiners`](#latejoiners) to `Checked` first: the others have no limit. |
| `float JoinProgress` | How far this machine is on its way into the match, from 0 to 1, for a loading bar: 1 once it's in, and 0 outside a match. It never goes back during a join. |
| `bool SeparateThread` | Runs the simulation on its own thread, so a slow tick doesn't hold up the frame. What you see is one frame later, or more while ticks are slow. Starts as Project Settings > Cheetah > Separate Thread. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Start()` | Starts a match of this machine's own, leaving any current one. `Open` lets others join it. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `bool Start(string scene)` | Starts a match of this machine's own in this scene, like "res://arena.tscn". A menu without simulated nodes stays on screen until the match is there. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Join(string code)` | Leaves the current match and joins the one with this code (the host's `Room`). |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `bool Join(string code, string scene)` | Joins the match with this code from a menu without simulated nodes, which stays on screen until this machine is in it. The host's level is the one that opens. |
| `bool ConnectTo(string address, int port = 7777, string scene = "")` | Leaves the current match and joins the one at this address, like "192.168.1.5". `scene` is for a menu, as in `Join`. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Leave()` | Leaves this match. This machine is then in none, until `Start`, `Open` or a join. |

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `bool Open(int port = 0, string code = "", string scene = "")` | Lets others join this match, and starts one first if this machine is in none. `code` is a room code of your own instead of a random one: 6 letters and digits, without I, O, 0 and 1. If another room has it, the room doesn't open and `Disconnected` says so. `scene` is the level to play, from a menu without simulated nodes.<br>`Session.Open(code: "K7QF2M");` |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Close()` | Stops new players from joining this machine's match. Players already in it stay. |
| `bool Kick(PlayerID player, string message = "")` | Removes a player from this machine's match. They get `Disconnected` with the reason `Kicked` and your message. |
| `bool KickAll(string message = "")` | Removes every player on another machine from this machine's match, with your message. |
| `bool End()` | Ends this machine's match for everyone. Players get `Disconnected` with the reason `Ended`. |
| `bool Ban(PlayerID player, string message = "")` | Kicks a player and stops them from joining this match again. |
| `bool Unban(PlayerID player)` | Lets a banned player join the match again. |

{% version range=">=0.53.0" %}
| Method | What it does |
|---|---|
| `Task<SessionResult> JoinAsync(string code)` | Joins the room with this code, like `Join`, and tells you how it went. A join that fails returns a result with `Ok` false and why in `Message`: it never throws. `Disconnected` is raised for it too.<br>`var result = await Session.JoinAsync(code);`<br>`if (!result.Ok) status.Text = result.Message;` |
{% endversion %}

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `Task<SessionResult> JoinAsync(string code, string scene)` | Joins from a menu without simulated nodes, which stays on screen until this machine is in the match. The host's level is the one that opens. |
| `Task<SessionResult> OpenAsync(int port = 0, string code = "", string scene = "")` | Lets others join this match, like `Open`, and returns once they can, with the code in `Room`. |
| `Task<SessionResult> ConnectToAsync(string address, int port = 7777, string scene = "")` | Connects directly to a match, like `ConnectTo`, and tells you how it went, like `JoinAsync`. |
| `bool SendPacket<T>(T packet)` | Sends a packet to every other player's machine that subscribes to `T`. Packets aren't part of the match and can get lost: use a command for anything the match must know. A packet holds up to 512 bytes, and a machine sends each type up to 60 times a second. Returns false if it can't be sent, with a warning that says why.<br>`Session.SendPacket(new VoiceFrame { Sequence = next++, Data = encoded });` |
| `bool SendPacket<T>(T packet, PlayerID player)` | Sends a packet to one player, if their machine subscribes to `T`. |
| `bool SendPacket<T>(T packet, IReadOnlyList<PlayerID> players)` | Sends a packet to these players, like a team. An empty list sends it to nobody. |
| `void Subscribe<T>(Action<PlayerID, T> handler)` | Calls `handler` with each `T` another player sends to this machine, and who sent it. Subscribe in `_EnterTree` and unsubscribe in `_ExitTree`. It keeps working in the next match.<br>`Session.Subscribe<VoiceFrame>((sender, frame) => Play(sender, frame.Data));` |
| `void Unsubscribe<T>(Action<PlayerID, T> handler)` | Stops calling `handler` for `T`. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool SetInput<T>(T input)` | Sets this player's input: the struct your simulated code reads as `in Aim aim`. The last value set is what every tick sends, so set it each frame, in `_Process`. A bool that was true in any frame since the last tick is true in the next one, so a short press is never lost. An `[Accumulate]` field is added to what was set of it since the last tick, so give it this frame's alone. Set before the match runs, the input is kept and used once it starts, with nothing in its `[Accumulate]` fields. Returns false, with the reason in the Output panel, if `T` isn't this game's input. |
| `void SetDesyncCheck(bool on)` | Runs each tick twice and reports what came out differently, to find code that breaks the match. It costs a lot, so use it only for testing. |
| `byte[] SaveCheckpoint()` | Saves the whole match, to go on from it later. Null if this machine doesn't run the match, or saving failed. |
| `bool LoadCheckpoint(byte[] bytes)` | Goes on from a saved match. False if it can't be loaded. |
| `void SetTimeTravel(float seconds)` | Records the match and keeps this many seconds of ticks ready, so you can pause, rewind and replay it. 0 stops. |
| `bool Pause()` | Pauses the match at its latest tick, or stops a recording from playing. False if it can't, and `Travel().Why` says why. |
| `bool Resume()` | Goes on from the match's latest tick, or plays a recording from the tick shown. |
| `bool Step()` | Runs one tick while paused, or shows a recording's next tick. |
| `bool ShowTick(int tick)` | Shows the match as it was after this many ticks, from `Travel().First` to `Travel().Last`. Works while paused or in a recording. |
| `bool ContinueFromHere()` | Goes back to the tick shown and plays on from there, for every player. The ticks after it are gone. Works while paused. |
| `byte[] Recording()` | The match's recording from its start, which another machine can replay. |
| `bool SaveRecording(string path)` | Writes the match's recording to a file. False if nothing was recorded or the file can't be written. |
| `bool Replay(byte[] bytes)` | Shows a recording from its first tick, paused. False if it can't be shown, and `Travel().Refused` says why. |
| `void EndReplay()` | Goes back from a recording to the match, paused where it was. |
| `TravelInfo Travel()` | Where time travel is: the tick shown, the ticks you can show, and whether the match is paused. |
| `byte[] InspectPacket()` | Every entity, component and singleton of the tick shown, as bytes for tools. |

{% version range="<=0.58.0" %}
| Method | What it does |
|---|---|
| `bool ConnectTo(string address, int port = 7777)` | Leaves the current match and joins the one at this address, like "192.168.1.5". `scene` is for a menu, as in `Join`. |
{% endversion %}

{% version range="[0.57.0,0.58.0]" %}
| Method | What it does |
|---|---|
| `bool Open(int port = 0, string code = "")` | Lets others join this match, and starts one first if this machine is in none. `code` is a room code of your own instead of a random one: 6 letters and digits, without I, O, 0 and 1. If another room has it, the room doesn't open and `Disconnected` says so.<br>`Session.Open(code: "K7QF2M");` |
| `Task<SessionResult> OpenAsync(int port = 0, string code = "")` | Lets others join this match, like `Open`, and returns once they can, with the code in `Room`. |
{% endversion %}

{% version range="[0.53.0,0.58.0]" %}
| Method | What it does |
|---|---|
| `Task<SessionResult> ConnectToAsync(string address, int port = 7777)` | Connects directly to a match, like `ConnectTo`, and tells you how it went, like `JoinAsync`. |
{% endversion %}

{% version range="<0.57.0" %}
| Method | What it does |
|---|---|
| `bool Open(int port = 0)` | Lets others join this match, and starts one first if this machine is in none. |
{% endversion %}

{% version range="[0.53.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `Task<SessionResult> OpenAsync(int port = 0)` | Lets others join this match, like `Open`, and returns once they can, with the code in `Room`. |
{% endversion %}

{% version range=">=0.53.0" %}
| Event | When it happens |
|---|---|
| `Action Connected` | Raised once this machine is in a match, the one its start flags start included. `Players` already has everyone in it. Remove the handler (`-=`) in `_ExitTree`. |
{% endversion %}

| Event | When it happens |
|---|---|
| `Action<DisconnectReason, string> Disconnected` | Raised when this machine leaves a match, is removed from it, or can't join it. The message is "" if there is nothing to add. Use it from plain code like a menu, and remove the handler (`-=`) in `_ExitTree`.<br>`Session.Disconnected += (reason, message) => { if (reason == DisconnectReason.Denied) why.Text = message; };` |

{% version range=">=0.53.0" %}
| Event | When it happens |
|---|---|
| `Action<string> RoomChanged` | Raised when `Room` changes: with the code once others can join, and with "" once they can't. Remove the handler (`-=`) in `_ExitTree`.<br>`Session.RoomChanged += room => code.Text = room;` |
| `Action<PlayerID> PlayerJoined` | Raised when another player joins the match this machine is in. Those who were there before this machine are in `Players` once `Connected` is raised. Remove the handler (`-=`) in `_ExitTree`. |
| `Action<PlayerID> PlayerLeft` | Raised when another player leaves the match this machine is in. Remove the handler (`-=`) in `_ExitTree`. |
| `Action<bool> HostChanged` | Raised when another machine takes over the match, as its host left: true if it's this one. A Consensus room has no host, so it's never raised in one. Remove the handler (`-=`) in `_ExitTree`. |
{% endversion %}

{% version range=">=0.53.0" %}
## SessionResult

`struct SessionResult`

How a call of [`Session.JoinAsync`](#session), `OpenAsync` or `ConnectToAsync` went.

| Property | What it is |
|---|---|
| `bool Ok` | Whether this machine is in the match, or others can join the one it opened. |
| `DisconnectReason Reason` | Why it failed. `Left` if another [`Session`](#session) call took its place. |
| `string Message` | Why it failed, in words to show the player. "" if there is nothing to add. |
| `string Room` | The code others join the match with. "" for a match without one. |
{% endversion %}

## DisconnectReason

`enum DisconnectReason`

Why this machine is no longer in a match.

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

{% version range=">0.58.0" %}
## IPacket

`interface IPacket`

A struct players' machines send each other outside the match, like a voice chat's sound or a cursor. Send one with [`Session.SendPacket`](#session) and hear one with [`Session.Subscribe`](#session).

Packets aren't part of the match: one can be lost, arrive twice or arrive late, and nothing resends it. Use a command for anything the match must know. A packet holds up to 512 bytes: numbers, text, players, entities, lists, arrays, and structs of those.

```csharp
public struct VoiceFrame : IPacket { public ushort sequence; public byte[] data; }
```
{% endversion %}
