---
description: Play a match where every player is a client and the relay settles each tick's inputs, so the player who made the room can leave.
---

# Playing together with Consensus

In an ordinary room, one player's machine is the host: it runs the match for everyone, and when it leaves, the match
ends (unless [host migration](where-a-match-is-played/when-the-host-leaves.md) hands it over). In a **Consensus**
room, **every player is a client**. The relay runs the clock and closes each tick with the same set of inputs for
everyone. Each machine predicts its own actions, then corrects its simulation if the agreed inputs turn out to be
different.

Because no player is the host, the person who created the room can leave, and everyone else keeps playing.

{% tabs %}
{% tab title="Godot / Godot C# / Three.js / Unreal" %}
{% hint style="info" %}
Not available in your engine yet. Consensus rooms run through PurrTransport, PurrNet Lion's transport for Unity, and each
other engine needs its own Consensus integration. The
[Unity quickstart](https://github.com/PurrNet/Cheetah-Unity/blob/main/Documentation~/consensus.md) shows how it works
there. In your engine, play together through [a room on the relay](where-a-match-is-played/relay-rooms.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Race a second player

The **Consensus Sprint** sample is a two-player race that shows the whole setup. Use a **fresh Unity 6 project** with
Unity UI installed. The sample plays at 60 Hz, its NetworkManager's **Tick Rate**, with two players.

1. In **Window → Package Manager → + → Install package from git URL**, install
   `https://github.com/PurrNet/Cheetah-Unity.git`. Use a Cheetah release that includes **Consensus Sprint**.
   Consensus uses Lion's transport: if you don't have Lion (the **PurrNet** package) 1.27.0-beta.13 or newer, install
   `https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0-beta.13` from the same menu.
2. In the Package Manager, select **PurrNet Cheetah → Samples → Consensus Sprint → Import**, and open
   `ConsensusSprint.unity`. On the **NetworkManager**, check that **Purr Transport → Hosting Mode** is
   **Consensus**. **Region** starts at `france`, and you can enter another available region before creating a room.
   Leave **Advanced → Master Server** at `https://purrtransport.purrservers.com/`.
3. In the transport's Inspector, choose **Install PurrServices & link** and follow the sign-in prompt to create a
   project. With PurrServices installed, you can choose an existing project in **Tools → PurrNet → PurrServices**.
   Check **Player Builds**. If the Editor override is enabled, link the same project there too.
4. In **File → Build Profiles**, make this the only enabled scene. Build a player, and run two copies of that same
   build. In the first window, click **Create**. In the second, replace the room code with the first window's code and
   click **Join**. You can also play from two copies of the project in the Editor, with the same project link.
5. Tap **Sprint** in each window. Both scores should move on both screens. Try **Leave** before the finish, then
   **Join** from the same window without changing the code: your lane and steps come back.

The first to ten wins. Pick a fresh code for the next race.

## Use it in your game

### Settings

A room runs at the **Tick Rate** of the NetworkManager on the machine that creates it, up to 120. Everyone who joins
runs at the room's rate ([The tick rate](settings.md#the-tick-rate)).

Set the most players in your game's existing settings, or declare them once, above your classes. For a two-player game,
use the same as the sample:

```csharp
using PurrNet.Cheetah;

[assembly: Settings(maxPlayers = 2)]
```

### The scene

Put a **NetworkManager** with a **PurrTransport** in your simulated scene, and assign its network rules and transport.
If a menu starts play, set both automatic start flags to **None**.

New transports choose Consensus when Cheetah is installed. On an existing component, select it yourself under
**Hosting Mode**.

### Creating and joining a room

A new PurrTransport has **Local Discovery** checked, so testing on your own machine needs no room name. Set a region
on the machine that creates the room. Then make one start call per machine, from ordinary menu callbacks:

```csharp
networkManager.StartHost();    // Create a new room and enter as a client.

// In the other instance
networkManager.StartClient();  // Join the room this machine hosts, or reclaim this player's seat.
```

Each `StartHost()` makes up a new room, and `StartClient()` joins the one this machine hosts now. A client started
first waits up to a minute for it. A build looks for the rooms of the machine that built it, so your Editor and your
builds find each other, on a phone or in a browser too.

To play with someone on another machine, give both players the same room name in the same project. Setting a name
turns Local Discovery off. In the Inspector, uncheck it and fill in **Room Name**, or set it from code:

```csharp
transport.roomName = "race";
networkManager.StartHost();

// On the other machine
transport.roomName = "race";
networkManager.StartClient();
```

A PurrTransport saved before Local Discovery existed keeps its Room Name until you check the box. If the Inspector
shows no **Local Discovery**, update Lion or set room names as above.

### How the sample's game code works

In `SprintRace.cs`, the clock is already running when the first player joins, and the race waits for both players
before it accepts a step. Each `[Command]` uses the caller's `[Sender]` to select the lane, so a button can't choose
another player's score.

To end a game, store the winner in simulated state and call `Match.Finish()`. `View(verified: true, ...)` presents
the result once the local simulation has applied the relay's closed tick. Competitive rewards still need independent
validation.

## Good to know

* **Late arrivals** appear once the relay has their first input, even when that input is neutral. Give objects an
  owner to read that player's keys. Objects with no owner read neutral input.
* **Leaving.** `networkManager.StopClient()` or `Session.Leave()` takes just this machine out. A disconnected player
  must call `StartClient()` to return, from the same manager and process.
* **Ending the match.** `Session.End()` has no effect in Consensus, and when called from a button the Console says so.
  `Match.Finish()` in simulated code ends the match for everyone.
* **When the room closes.** When the last player leaves on purpose, the room closes at once and its name is free
  again. Stopping Play Mode and quitting the game count as leaving. A player whose connection was lost can still
  return, so a room they left empty keeps running for up to two minutes, or until the match ends.
* **Connections.** Native players try UDP and browsers try WebRTC. Both can fall back to secure WebSockets.
* **When to keep Player Hosted.** Keep **Player Hosted** for games that rely on a player server, server RPCs, server
  authenticators or `NetworkIdentity` replication. Consensus shares simulated state only through the agreed inputs.

## When a room won't open

* **Missing Hosting Mode.** Lion 1.26 still runs Player Hosted games. To use Consensus, update Lion as described
  above. If an earlier beta shows a separate **PurrLay URL**, check that it points to
  `https://purrtransport.purrservers.com/`.
* **Missing project.** Check the active Editor and Player Builds links. A public `transport.projectKey` override takes
  precedence over them. Keep private credentials out of the game.
* **Unregistered build.** Sign in under **Tools → PurrNet → PurrBackend** as a project member. Creating a room in Play
  Mode registers a missing simulation ID, and building a player registers the simulation when a scene includes a hosted
  transport. Both send metadata only. Joining a room, or running an exported player, can't register a build.
* **Room name in use.** A project runs one room per name. Join the running room with `StartClient()`, or set another
  Room Name. A room closes when its last player leaves, but after a crash or a lost connection it stays for two
  minutes. Everyone who opens the scene shares its saved Room Name, so teammates testing in one project each need
  their own name, or **Local Discovery**, which never uses a name twice.
* **No room found.** Local Discovery looks for a host started on this machine, or by a build this machine made, in the
  same project and Hosting Mode. Start the host, or set the host's Room Name to join a room hosted elsewhere. With a
  direct local Master Server address, set Room Name.
* **Join refused.** Check the room code and the project, rebuild after a change to simulated code or a scene, and run
  the same build on both machines. A restarted app loses its private seat token. A room that everyone left has closed:
  create it again with `StartHost()`.

For the relay itself, linking projects and picking a region, see
[PurrRelay with PurrTransport](https://purrnet.dev/docs/systems-and-modules/transports/purr-transport) in the PurrNet
docs.
{% endtab %}
{% endtabs %}
