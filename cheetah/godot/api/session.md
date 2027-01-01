---
description: "API reference of Cheetah for Godot. Host, join and leave a match, choose who may join, and send packets."
---

# Session, joining and network

To learn how to use this, read [Host, join and leave](../../multiplayer/where-a-match-is-played.md), [Choose who can join](../../multiplayer/who-may-join.md) or [Send packets: voice chat and cursors](../../multiplayer/packets.md).

## Session

`class Session extends Object`

Opens, joins and leaves matches on this machine, and kicks or bans players.

```gdscript
Session.open()                             # opens this match, and Session.room holds its code
Session.open(7777)                         # also listens on UDP port 7777
Session.join(code)                         # joins a room by code, or "<address>:<port>" on Godot's UDP
var result := await Session.join_async(code)   # the same, and tells you how it went
if not result.ok: label.text = result.message
Session.connect_to("192.168.1.20", 7777)   # connects directly to a host (godot_network = false)
Session.connect_to("192.168.1.20/0", 7777) # creates a match on a dedicated server
Session.leave()                            # leaves the current match
```

This machine is in no match until one starts: from Project Settings > Cheetah > Testing's start flags, or from a call here.

{% version range=">=0.53.0" %}
| Property | What it is |
|---|---|
| `static connected: Signal` | Emitted once this machine is in a match, the one its start flags start included. `players` already has everyone in it. |
{% endversion %}

| Property | What it is |
|---|---|
| `static disconnected: Signal` | Emitted when this machine leaves a match, is removed from it, or can't join it. `message` is "" if there is nothing to add.<br>`Session.disconnected.connect(func(reason: Session.Reason, message: String):`<br>`if reason == Session.Reason.DENIED: login.show_error(message))` |

{% version range=">=0.53.0" %}
| Property | What it is |
|---|---|
| `static room_changed: Signal` | Emitted when `room` changes: with the code once others can join, and with "" once they can't.<br>`Session.room_changed.connect(func(room: String): code_label.text = room)` |
| `static player_joined: Signal` | Emitted when another player joins the match this machine is in, with their number. Those who were there before this machine are in `players` once `connected` is emitted.<br>`Session.player_joined.connect(func(player: int): add_row(player))` |
| `static player_left: Signal` | Emitted when another player leaves the match this machine is in, with their number. |
| `static host_changed: Signal` | Emitted when another machine takes over the match, as its host left. `here` is true if it's this one. A Consensus room has no host, so it's never emitted in one. |
| `static players: Array[int]` | The number of every player in the match, this machine's included. Empty when this machine is in no match. |
{% endversion %}

| Property | What it is |
|---|---|
| `static room: String` | What others join with: a room code, or "&lt;address>:&lt;port>" on Godot's UDP. A guest can read the joined code once connected. |

{% version range=">=0.59.0" %}
| Property | What it is |
|---|---|
| `static region: String` | Where the match's Consensus room is, like "france", for everyone in it. "" in any other match, and in none. After a join it can take a moment to be known. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `static join_progress: float` | How far this machine is on its way into the match, from 0 to 1, for a loading bar: 1 once it's in, and 0 outside a match. It never goes back during a join.<br>`bar.value = Session.join_progress` |
{% endversion %}

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `static start(scene = "") -> bool` | Starts a match of this machine's own, leaving any current one. `open` lets others join it. |
| `static open(port: int = 0, code: String = "", scene = "") -> bool` | Lets others join this match, and starts one first if this machine is in none. With `port > 0`, also listens on that UDP port. `code` is a room code of your own instead of a random one: 6 letters and digits, without I, O, 0 and 1. If another room has it, the room doesn't open and `disconnected` says so.<br>`Session.open(0, "K7QF2M")` |
| `static open_async(port: int = 0, code: String = "", scene = "") -> _Result` | Lets others join this match, like `open`, and returns once they can, with the code in `result.room`.<br>`var result := await Session.open_async()`<br>`code_label.text = result.room if result.ok else result.message` |
{% endversion %}

| Method | What it does |
|---|---|
| `static close() -> bool` | Stops new players from joining. Players already in the match stay. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `static join(code: String, scene = "") -> bool` | Joins the room with `code` (the host's `Session.room`), leaving any current match. |
| `static join_async(code: String, scene = "") -> _Result` | Joins the room with `code`, like `join`, and tells you how it went. A join that fails returns a result with `ok` false and why in `message`. `disconnected` is emitted for it too.<br>`var result := await Session.join_async(code)`<br>`if not result.ok: label.text = result.message` |
| `static connect_to(address: String, port: int = 7777, scene = "") -> bool` | Connects directly to a match at `address` and `port`. Add "/0" to the address to create one on a dedicated server. |
| `static connect_to_async(address: String, port: int = 7777, scene = "") -> _Result` | Connects directly to a match, like `connect_to`, and tells you how it went, like `join_async`. |
{% endversion %}

| Method | What it does |
|---|---|
| `static leave() -> bool` | Leaves this match. This machine is then in none, until `start`, `open` or a join. |
| `static end() -> bool` | Ends the match for every player. Only the host can. |
| `static kick(player: int, message: String = "") -> bool` | Removes a player from the match this machine hosts. |
| `static kick_all(message: String = "") -> bool` | Removes every player on another machine from the match this machine hosts. |
| `static ban(player: int, message: String = "") -> bool` | Removes a player and keeps them out for the rest of the match. |
| `static unban(player: int) -> bool` | Lets a banned player join again. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `static send_packet(packet: MatchPacket, to: Variant = &"everyone") -> bool` | Sends a packet, an object of your own class that extends MatchPacket, to other players' machines: to everyone else, to one player, or to an array of them (an empty one is nobody). Returns false, with a warning, if it couldn't be sent.<br>`Session.send_packet(frame)`<br>`Session.send_packet(frame, teammates)`<br>Packets aren't part of the match: one can be lost, arrive twice or arrive late, and nothing sends it again. You can send 60 of each class a second, of 512 bytes each. This machine doesn't hear its own. |
| `static subscribe(type: Script, handler: Callable) -> void` | Calls `handler` with each packet of the class `type` another player's machine sends this one, and who sent it. It stays subscribed from one match to the next. A machine is only sent what it subscribes to.<br>`Session.subscribe(VoiceFrame, _heard)   # func _heard(sender: int, frame: VoiceFrame) -> void:` |
| `static unsubscribe(type: Script, handler: Callable) -> void` | Stops calling `handler` for packets of the class `type`. A freed node's handlers stop by themselves. |
{% endversion %}

| Method | What it does |
|---|---|
| `static set_time_travel(seconds: float) -> void` | Keeps the last `seconds` of ticks for time travel and recording. 0 turns it off. |
| `static pause() -> bool` | Pauses the match or recording, to look at earlier ticks. |
| `static resume() -> bool` | Resumes the match from its latest tick, or the recording. |
| `static step() -> bool` | While paused, moves one tick forward. |
| `static show_tick(tick: int) -> bool` | While paused or replaying, shows the world after `tick` ticks. |
| `static continue_from_here() -> bool` | While paused on an earlier tick, continues the match from there. |
| `static recording() -> PackedByteArray` | Returns the current recording (`.purrrec`), or nothing if time travel is off. |
| `static save_recording(path: String) -> bool` | Saves the current recording (`.purrrec`) to `path`. |
| `static replay(bytes: PackedByteArray) -> bool` | Replays a `.purrrec` recording from its first tick, paused. |
| `static end_replay() -> void` | Stops the replay and returns to the match. |
| `static travel() -> Dictionary` | The time travel state: `first`, `kept`, `last`, `shown`, `hash`, `paused` and more. |
| `static inspect_packet() -> PackedByteArray` | The full state at the shown tick. |

{% version range="<0.59.0" %}
| Method | What it does |
|---|---|
| `static start() -> bool` | Starts a match of this machine's own, leaving any current one. `open` lets others join it. |
{% endversion %}

{% version range="[0.57.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `static open(port: int = 0, code: String = "") -> bool` | Lets others join this match, and starts one first if this machine is in none. With `port > 0`, also listens on that UDP port. `code` is a room code of your own instead of a random one: 6 letters and digits, without I, O, 0 and 1. If another room has it, the room doesn't open and `disconnected` says so.<br>`Session.open(0, "K7QF2M")` |
| `static open_async(port: int = 0, code: String = "") -> _Result` | Lets others join this match, like `open`, and returns once they can, with the code in `result.room`.<br>`var result := await Session.open_async()`<br>`code_label.text = result.room if result.ok else result.message` |
{% endversion %}

{% version range="<0.59.0" %}
| Method | What it does |
|---|---|
| `static join(code: String) -> bool` | Joins the room with `code` (the host's `Session.room`), leaving any current match. |
{% endversion %}

{% version range="[0.53.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `static join_async(code: String) -> _Result` | Joins the room with `code`, like `join`, and tells you how it went. A join that fails returns a result with `ok` false and why in `message`. `disconnected` is emitted for it too.<br>`var result := await Session.join_async(code)`<br>`if not result.ok: label.text = result.message` |
{% endversion %}

{% version range="<0.59.0" %}
| Method | What it does |
|---|---|
| `static connect_to(address: String, port: int = 7777) -> bool` | Connects directly to a match at `address` and `port`. Add "/0" to the address to create one on a dedicated server. |
{% endversion %}

{% version range="[0.53.0,0.59.0)" %}
| Method | What it does |
|---|---|
| `static connect_to_async(address: String, port: int = 7777) -> _Result` | Connects directly to a match, like `connect_to`, and tells you how it went, like `join_async`. |
{% endversion %}

{% version range="<0.57.0" %}
| Method | What it does |
|---|---|
| `static open(port: int = 0) -> bool` | Lets others join this match, and starts one first if this machine is in none. With `port > 0`, also listens on that UDP port. |
{% endversion %}

{% version range="[0.53.0,0.57.0)" %}
| Method | What it does |
|---|---|
| `static open_async(port: int = 0) -> _Result` | Lets others join this match, like `open`, and returns once they can, with the code in `result.room`.<br>`var result := await Session.open_async()`<br>`code_label.text = result.room if result.ok else result.message` |
{% endversion %}

{% version range=">=0.53.0" %}
### Session._Result

`class Session._Result extends RefCounted`

How a call of `join_async`, `open_async` or `connect_to_async` went.

| Property | What it is |
|---|---|
| `ok = false` | Whether this machine is in the match, or others can join the one it opened. |
| `reason = Reason.FAILED` | Why it failed. `LEFT` if another Session call took its place. |
| `message = ""` | Why it failed, in words to show the player. "" if there is nothing to add. |
| `room = ""` | The code others join the match with. "" for a match without one. |
{% endversion %}

### Session.Reason

`enum Session.Reason`

Why this machine is no longer in a match, as `disconnected` gives it (purr_disconnect_reason, which C# has as DisconnectReason)

| Value | What it means |
|---|---|
| `LEFT` | This machine left |
| `TIMED_OUT` | The host stopped answering, or never did |
| `WRONG_BUILD` | The host runs another build of the game: the message says what differs |
| `SERVER_LEFT` | The host's machine left, which ended the match |
| `FAILED` | It couldn't start: no network, a port in use, an address that isn't one, a room nobody has |
| `ENDED` | The match ended: its last scene unloaded |
| `KICKED` | The host sent it away, with a message |
| `BANNED` | The host sent it away and keeps it out for the rest of the match, with a message |
| `FULL` | The match, or the server it's on, has no room left |
| `CLOSED` | The match takes no new players |
| `DENIED` | Who this player is wasn't accepted |

## MatchAuthenticator

`class MatchAuthenticator extends RefCounted`

Checks who can join a match, like with a Steam ticket, a login token or a password. Set it once in Project Settings > Cheetah > Authenticator. On each join, get_client_payload() runs on the joining machine, then validate_client_payload() on the host. The player is in the match only once it accepts. Both can `await` for up to 30 seconds. With a dedicated server, the check runs in its own Godot without a window.

```gdscript
class_name SteamAuth extends MatchAuthenticator
```

```gdscript
func get_client_payload() -> String:
    return await SteamTickets.web_ticket("mygame")
```

```gdscript
func validate_client_payload(ticket: String) -> AuthenticationResult:
    var steam_id := await SteamTickets.check(ticket)
    return AuthenticationResult.accept(steam_id) if steam_id != "" else AuthenticationResult.deny("Steam didn't recognise you.")
```

| Property | What it is |
|---|---|
| `error = ""` | Why this machine can't join. To cancel a join, set it and return "" from get_client_payload(). |

| Method | What it does |
|---|---|
| `get_client_payload() -> String` | Runs on the joining machine. Returns proof of who the player is, up to 4,096 bytes. "" cancels the join with `error`. |
| `validate_client_payload(payload: String) -> AuthenticationResult` | Runs on the host. Checks `_payload` and returns who sent it. Don't trust anything in it until you've checked it. |

## AuthenticationResult

`class AuthenticationResult extends RefCounted`

The result of checking a joining player, from MatchAuthenticator.validate_client_payload:

```gdscript
return AuthenticationResult.accept(steam_id)                      # let in as this player
return AuthenticationResult.deny("Steam didn't recognise you.")   # not let in, and why
```

| Property | What it is |
|---|---|
| `accepted = false` | True if the player can join. |
| `account = ""` | The player's account, if they can join. |
| `message = ""` | What the player is told, if they can't join. |

| Method | What it does |
|---|---|
| `static accept(who: String) -> AuthenticationResult` | Lets the player in. `who` must be unique to the player and never change, like a Steam ID. A player who joins again with the same account gets their place back while the slot is still theirs. |
| `static deny(why: String) -> AuthenticationResult` | Refuses the player and shows them `why`, up to 255 bytes. |

{% version range=">=0.59.0" %}
## MatchPacket

`class MatchPacket extends RefCounted`

What one player's machine sends other players' outside the match, like a voice chat's sound or a cursor. Extend it with a field for each thing it holds:

```gdscript
class_name VoiceFrame
extends MatchPacket
```

```gdscript
var sequence: int
var data: PackedByteArray
```

Send one, and hear those the other players send, in a view or a script that isn't simulated:

```gdscript
Session.send_packet(frame)             # to everyone else
Session.send_packet(frame, player)     # to one player, or to several with an array of them
Session.subscribe(VoiceFrame, _heard)  # func _heard(sender: int, frame: VoiceFrame) -> void:
```

Packets aren't part of the match: one can be lost, arrive twice or arrive late, and nothing sends it again. Use a command for anything the match must know.

A packet holds up to 512 bytes: numbers, bools, text, vectors, colors, nodes of the match, and arrays, dictionaries and objects of your own classes with those. A field whose name starts with `_` isn't sent.
{% endversion %}
