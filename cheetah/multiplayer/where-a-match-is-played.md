---
description: Host a match, join someone else's, leave it, and decide who stays, with a few Session calls from your menu.
---

# Where a match is played

When you press Play, a match starts on this machine, and this machine is its host. Nobody else is in it yet. To play
with other people, you open that match so others can join it, or you join a match someone else opened.

`Session` does both. Its calls are plain method calls you make from a menu's buttons: open, join, leave, play alone
again. Where the match's traffic actually travels depends on how players connect, and each way has its own page:

* [Rooms on PurrNet's relay](where-a-match-is-played/relay-rooms.md): the default. Players anywhere join with a room
  code, and nobody forwards a port.
* [Your own network, no relay](where-a-match-is-played/your-own-network.md): players on one network, or a host whose
  port is forwarded, connect by address.
* [Dedicated servers](where-a-match-is-played/dedicated-servers.md): the match runs on a server you control, with no
  player as its host.
* [With Lion's NetworkManager](where-a-match-is-played/with-networkmanager.md): for Unity projects that use
  [PurrNet Lion](../README.md#cheetah-and-lion), its lobby and transports.
* [When the host leaves](where-a-match-is-played/when-the-host-leaves.md): what happens to the match, and how another
  player can take it over.

{% tabs %}
{% tab title="Unity" %}
This page is about a **standalone** game: a scene with no Lion `NetworkManager` and no transport in it. Cheetah then
handles the connection itself, and `Session` is how you host and join. If your scene has Lion's `NetworkManager`,
Cheetah uses its connection instead, and your menu keeps calling `StartHost()` and `StartClient()`: see
[With Lion's NetworkManager](where-a-match-is-played/with-networkmanager.md).
{% endtab %}
{% endtabs %}

## Host, join and leave

Here is a whole lobby menu. Each method is meant for one button.

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.UI;

public class Lobby : MonoBehaviour
{
    public Text room;

    public void Host() => Session.Open();                  // others can join the match this machine plays
    public void JoinRoom(string code) => Session.Join(code);       // join the match with that code
    public void Direct(string address) => Session.Connect(address); // join a machine at that address, like "192.168.1.20"
    public void Leave() => Session.Leave();                // leave it
    public void Alone() => Session.Start();                // a match of this machine's own again, as Play starts one

    void Update()
    {
        if (PurrRunner.current != null) room.text = PurrRunner.current.room;   // what others join with
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
extends Control


func _on_host_pressed() -> void:
	Session.open(7777)                              # others can join, by its code or on UDP port 7777


func _on_join_pressed() -> void:
	Session.join(($Code as LineEdit).text)          # join the match with that code


func _on_direct_pressed() -> void:
	Session.connect_to(($Code as LineEdit).text, 7777)   # join a machine at that address, like "192.168.1.20"


func _on_leave_pressed() -> void:
	Session.leave()                                 # leave it


func _on_alone_pressed() -> void:
	Session.start()                                 # a match of this machine's own again, as Play starts one


func _process(_delta: float) -> void:
	($Room as Label).text = Session.room            # what others join with
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Lobby.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Lobby : Control
{
    LineEdit Code => GetNode<LineEdit>("Code");

    public void Host() => Session.Open(7777);                   // others can join, by its code or on UDP port 7777
    public void JoinRoom() => Session.Join(Code.Text);          // join the match with that code
    public void Direct() => Session.ConnectTo(Code.Text, 7777); // join a machine at that address, like "192.168.1.20"
    public void Leave() => Session.Leave();                     // leave it
    public void Alone() => Session.Start();                     // a match of this machine's own again, as Play starts one

    public override void _Process(double delta) => GetNode<Label>("Room").Text = Session.Room;   // what others join with
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="lobby.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

const code = document.querySelector<HTMLInputElement>("#code")!;
const room = document.querySelector("#room")!;

document.querySelector("#host")!.addEventListener("click", () => Session.open());          // others can join
document.querySelector("#join")!.addEventListener("click", () => Session.join(code.value)); // join the match with that code
document.querySelector("#leave")!.addEventListener("click", () => Session.leave());        // leave it
document.querySelector("#alone")!.addEventListener("click", () => Session.start());        // a match of this page's own again

function show() {
    room.textContent = Session.room;               // what others join with
    requestAnimationFrame(show);
}
requestAnimationFrame(show);
```
{% endcode %}
{% endtab %}
{% endtabs %}

The room is what other players type to join you. It stays empty until the match is actually open, so show it every
frame, as the example does, rather than reading it on the line after the call.

{% tabs %}
{% tab title="Unity" %}
In plain C#, the room is `PurrRunner.current.room`. A `[View]` method or an `[On<T>, Local]` handler reads it as
`Session.room`.

### A ready-made menu

The package's **Host and Join** sample is a menu of these calls: a Host button, a box for the code or address, a Join
button and a Leave button. It uses Unity UI, so in a minimal Unity 6 project install **Unity UI** (`com.unity.ugui`
2.0.0) by package name first.

1. In the Package Manager, select **PurrNet Cheetah**, open **Samples** and import **Host and Join**.
2. Put its menu in your scene: open the sample's `HostAndJoin` scene, select its `Menu` object and copy it (Ctrl+C),
   open your own scene again, paste it (Ctrl+V) and save. The menu has to be in your scene, since a built player
   starts with that scene alone.
3. On your `PurrRunner`, set **Start Server Flags** and **Start Client Flags** to **None**, so the menu decides and the game starts
   alone.
4. Make a build, press Play in the editor and press **Host**. The menu shows the code others join with: a room on
   PurrNet's relay.
5. Start the built player, on this computer or another, type that code and press **Join**.

Until you link a PurrNet project (**Project Settings > PurrNet Cheetah**), rooms are on PurrNet's shared test relay,
which is not for a released game.

### Start flags, for testing

A `PurrRunner` can host or join by itself as the game starts, so two players are in one match with no menu. Add a
runner with **GameObject > PurrNet Cheetah > Runner**. Its two flag fields work as Lion's `NetworkManager`'s
start flags, by the same names:

| Flag | Where it applies |
| --- | --- |
| **Editor** | The editor, when you press Play |
| **Clone** | Another editor on a copy of the project (ParrelSync, Multiplayer Play Mode) |
| **Client Build** | A built player with a window |
| **Server Build** | A server build, or a built player run with `-batchmode` |

* **Start Server Flags** says where the game hosts the match by itself, and plays in it. It starts with **Editor**
  and **Server Build**.
* **Start Client Flags** says where it joins that match by itself. It starts with **Editor**, **Clone** and **Client
  Build**. A game both flags name hosts.

So the editor hosts, and clones and built players join it. A runner Cheetah makes by itself, for a scene without
one, has neither flag and starts alone. To add one to the scene, select that runner while you play and press **Add
Runner to Scene**: it's there when you stop. `Session.Open`, `Session.Join` and `Session.Connect` work
whatever the flags say.

They meet in the room of the next field, **Room Name**. A new runner has one filled in, and it's the same in every copy
of the project and every build of it. So a build finds your editor, whether it runs on this computer or someone else's:

* **Player Hosted**: a game that joins looks on this computer first and connects directly, with no relay. If nobody
  hosts here, it joins the room of that name on PurrNet's relay. One player can host the name at a time. If someone else
  has it, the Console says so, and you still host for this computer.
* **Consensus**: nobody hosts. Whoever starts first opens the room and everyone else joins it, in any order. If the room
  is running another build of the game, yours meets in a room of its own, and the Console says to rebuild.

Teammates testing at the same time share the name too. To stay apart, give your runner another one. With no name, games
only meet on this computer.

The flags are for testing. Before you release, set them to None or leave the runner out, and let your menu or lobby
decide who hosts: every player's build has the same Room Name, so with the flags on they would all go to one room.
Without them, `Session.Open()` gives each game a room code of its own.

How `Session.Open()` lets others join (**Hosting Mode**), the relay's **Region** and the linked PurrNet project are
set once for the project, in **Project Settings > PurrNet Cheetah**. You don't need a linked project to test: start
flags and Player Hosted rooms work without one. Consensus rooms work without one in the editor. A build needs one, and says so if it was made without it.
With Lion's `NetworkManager` in the scene, its own start flags apply and the runner's aren't used.

### Seeing what the match is doing

* **The runner's Inspector** says how this editor starts when you press Play: as a **HOST**, a **CLIENT**, in
  **CONSENSUS** or **ALONE**.
  In Play it shows whether you host, joined or play alone, the room's code, and buttons to host, join and leave.
* **The editor's main toolbar** shows the same, with **S** to host and **C** to join.
* **Any object of the match** shows its **Owner** under its name when you select it in Play.
* **Cheetah Statistics** (**Add Component > PurrNet Cheetah**) shows ping, upload and download, ticks simulated again and
  desyncs on the screen, in builds too.
{% endtab %}

{% tab title="Godot / Godot C#" %}
A guest can read the code it joined in `Session.room` (C# `Session.Room`) once it is connected, so the same label works
on both sides. A solo match can have an empty code, and a join request that succeeded can still be waiting for the
host.
{% endtab %}

{% tab title="Three.js" %}
A page joins by room code. If you start a join yourself, call `await Simulation.load(game)` before
`Session.join(code)`.
{% endtab %}
{% endtabs %}

## Following the connection

A menu usually needs to know more than the room: whether this machine is connecting, playing as a guest or hosting,
and why it went offline. How you read that depends on your engine.

{% tabs %}
{% tab title="Unity" %}
In plain C# or a [Play Mode test](../testing/README.md), read `PurrRunner.current.status`, once per sample. `running`
tells you the game has started, and `state` tells you about the connection. To see whether the server has confirmed
more ticks, yield a frame and take a fresh sample.

```csharp
var runner = PurrRunner.current;
if (runner == null || !runner.running || runner.state != PurrSessionState.Connected) return;
var status = runner.status;
label.text = $"Player {status.player}  {status.pingMs} ms  " +
             $"Verified {status.verifiedTick}  Predicted {status.predictedTick}";
```

These are the fields of `PurrEmbedStatus`, in `PurrNet.Cheetah.Unity`:

| Field | What it measures |
|---|---|
| `player` | This machine's player number in the match, zero if none is assigned yet |
| `server`, `open` | Nonzero when this machine runs the server, and when the match accepts joins. Solo play has `server != 0` and `open == 0` |
| `verifiedTick`, `predictedTick` | Ticks confirmed by the server, and ticks run locally including prediction |
| `delayTicks`, `pingMs` | Local input delay in ticks, and the network round trip in milliseconds |
| `sentBytes`, `receivedBytes` | Bytes sent and received by the session |
| `againTicks` | Predicted ticks run again after a correction or a wrong guess |
| `repairs` | Corrections applied to the part of the world this player can see |
| `worldResends` | Replacement worlds after the first one, not counting those in `resyncs` |
| `resyncs` | Recoveries after a confirmed tick disagreed with the server, in a match where every machine holds the whole world |

In a [match with hidden state](hiding-state.md#predicting-without-a-secret), `resyncs` stays zero. If a peer seems to
stall, compare successive samples of `verifiedTick` and `worldResends`. A rise in `repairs` on its own can be normal.

For a refused join, read `(PurrDisconnect)status.reason` and `runner.message`.
{% endtab %}

{% tab title="Godot / Godot C#" %}
To hide the menu while a guest is playing, read `Purr.status` every frame. In C#, that is
`GetNode<Node>("/root/Purr").Get("status").AsGodotDictionary()`.

* The `state` entry is 0 when offline, 1 while connecting and 2 while playing.
* A guest has `state` 2 and `server` false. A solo player also has `state` 2, but with `server` true.
* On a host, `open` tells you whether it accepts new players.

**Sharing an invite.** The host can be open before the room label is ready. If guests need a code or an address,
wait until both `open` is true and `Session.room` (C# `Session.Room`) is not empty before you show it. Hide the invite
when the host closes the room. The address can stay visible until the last guest leaves.

**Leaving.** If a player's last action matters, wait for its verified result before leaving. A press that is already
shown on this machine can still be on its way when you disconnect, so allow for a timeout or a lost connection.

`Session.leave()` (C# `Session.Leave()`) starts a fresh solo match, with you as host and the tick back at 0, so you
don't need to call start yourself. The old room clears at once. The new solo host can briefly show `state` 1 while its
local player connects, so wait for `state` 2 and a nonzero `player` before using that player.

Handle `Session.disconnected` (C# `Session.Disconnected`) to catch the reason and message when you leave or a join
fails. By a later frame, the status may already describe another match.

**After a refused join, you are offline** (`state` 0), and the solo match you had before is gone. Keep the menu
outside the match, so it can still show the message and let the player try again. To play solo again, call
`Session.start()` (C# `Session.Start()`) from the disconnect handler after a refusal such as Full or Closed. Skip that
call when the reason is Left, because leaving already starts a match. Wait for `state` 2 before you look for the new
match's objects.
{% endtab %}

{% tab title="Three.js" %}
A page playing solo goes from `"connecting"` to `"connected"`, with `sim.status.server === true`. A guest is
`"connected"` with `server === false`. During [host migration](where-a-match-is-played/when-the-host-leaves.md), the
new host can briefly be `"connecting"` again.

Use `sim.status.state` to decide whether the page is connected. `sim.status.reason` is `"left"` by default, even while
connected, so only read it once the page has gone offline.

After `Session.leave()` or a refused join, the page goes offline, and both `sim.status.room` and `Session.room` clear.
Stop drawing the match when that happens: the last entities you displayed can still be there for a frame or more.
Keep calling `sim.frame()`, and use `Session.onDisconnected` to show the reason. Call `Session.start()` to play solo
again.

To test this cleanup, wait (with a deadline) for the callback and for the old player to disappear from
`sim.entities(...)`. To check that the match itself processed the departure, watch for the player's removal on another
connected page before you close the first browser.

A dedicated server can keep the same room open after the last player leaves. Clear private grants and anything a
player carried when they leave, before their seat is used again.
{% endtab %}
{% endtabs %}

When a machine leaves a match, is removed from it or can't join it, it hears why. The reasons, and a menu that shows
them, are in [Show why a join failed](who-may-join.md#show-why-a-join-failed).

## Kicking, banning and closing the match

The host also decides who stays. These calls are made on the host:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Call | What it does |
|---|---|
| `Session.Kick(player, message)` | Removes a player. They hear `Kicked` and your message |
| `Session.KickAll(message)` | Removes every player on another machine |
| `Session.Ban(player, message)` | Removes a player and keeps them out for the rest of the match |
| `Session.Unban(player)` | Lets a banned player join again |
| `Session.Close()` | Nobody new can join. Players already in the match stay |
| `Session.End()` | Ends the match for everyone |
{% endtab %}

{% tab title="Godot" %}
| Call | What it does |
|---|---|
| `Session.kick(player, message)` | Removes a player. They hear `KICKED` and your message |
| `Session.kick_all(message)` | Removes every player on another machine |
| `Session.ban(player, message)` | Removes a player and keeps them out for the rest of the match |
| `Session.unban(player)` | Lets a banned player join again |
| `Session.close()` | Nobody new can join. Players already in the match stay |
| `Session.end()` | Ends the match for everyone |
{% endtab %}

{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `Session.kick(player, message)` | Removes a player. They hear `"kicked"` and your message |
| `Session.kickAll(message)` | Removes every player on another machine |
| `Session.ban(player, message)` | Removes a player and keeps them out for the rest of the match |
| `Session.unban(player)` | Lets a banned player join again |
| `Session.close()` | Nobody new can join. Players already in the match stay |
| `Session.end()` | Ends the match for everyone |
{% endtab %}
{% endtabs %}

## How many can play

The most players a match can hold is one of the game's settings:

{% tabs %}
{% tab title="Unity" %}
Write `[assembly: Settings(maxPlayers = 8)]` once, in any script. Without it, the limit is 16.
{% endtab %}

{% tab title="Godot" %}
Set **Project Settings > Cheetah > Max Players**. It is 4 unless you change it.
{% endtab %}

{% tab title="Godot C#" %}
Without a `Settings` attribute, **Project Settings > Cheetah > Max Players** applies, and it defaults to 4.

Once the game has an assembly `Settings` attribute, the attribute replaces the project settings. For example,
`[assembly: Settings(tickRate = 30)]` gives you the attribute's default of 16 players. Set `maxPlayers` in the
attribute to choose another limit.
{% endtab %}

{% tab title="Three.js" %}
Set `purr({ maxPlayers: 8 })` in `vite.config.ts`.
{% endtab %}
{% endtabs %}

Every machine in a match needs a build with the same number. The game's other settings are in
[A game's settings](settings.md).

## The same build on every machine

A match can only be joined by a build of the same scripts and scenes. After you change something, build the game
again. A join that is refused tells you why: see [When a join is refused](refused-joins.md).

## Joining late

Someone who joins in the middle gets the match as it is right now. Events that happened before they arrived don't run
again on their machine. So draw anything that lasts, like a door that is open, from a field rather than from the event
that opened it.

## Players who come back, and level changes

Keep a player's inventory and the current level in simulated state, so they are part of the match. A scene change made
outside the match affects only that machine.

{% tabs %}
{% tab title="Unity" %}
For example, `SceneManager.LoadScene` in a plain Unity menu loads a scene on this machine only. The same call in a
simulated command changes the match's scene on every machine at the end of the tick. See
[Restarting, the next level, and scenes side by side](../world/scene-loads.md).
{% endtab %}
{% endtabs %}

A new account can be given the player number of someone who left. Clear a player's personal state when they leave, and
verify the account before you restore saved progress. See
[When a player number is reused](who-may-join.md#when-a-player-number-is-reused).

## Next

* [Rooms on PurrNet's relay](where-a-match-is-played/relay-rooms.md) to let anyone join with a code.
* [A game's settings](settings.md) for the tick rate, the player limit and host migration.
* [Who may join a match](who-may-join.md) to check accounts or a password.
