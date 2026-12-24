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

A player with a bad connection doesn't hold up the others. When their input comes too late for its tick, the match goes
on without it, and only their own screen is corrected.

## Turn it on

Consensus is the default way to open a room in every engine, so there is nothing to turn on. While you work on the game,
rooms need no linked project. **Before you release**, link a free PurrNet project: without one, a released game can't
open or join Consensus rooms.

{% tabs %}
{% tab title="Unity" %}
**Hosting Mode** and **Region** are in **Project Settings > PurrNet Cheetah**, where **Sign In & Link Free Project** also
links a project. If your game uses Lion's NetworkManager, its PurrTransport has a **Hosting Mode** of its own: see
[With Lion's NetworkManager](#with-lions-networkmanager).
{% endtab %}

{% tab title="Godot / Godot C#" %}
**Hosting Mode** and **Region** are in **Project Settings > Cheetah**, and a `PurrRunner` node can have its own choice in
the Inspector. Link a project at the top of the **Cheetah** panel before you export.
{% endtab %}

{% tab title="Three.js" %}
On the pages of `npm run dev`, rooms work with nothing set up. Before you release the page, give it the public key of a
free project from [purrnet.dev](https://purrnet.dev):

```ts
const sim = await Simulation.load(game, { projectKey: "pk_pub_..." });
```
{% endtab %}

{% tab title="Unreal" %}
**Hosting Mode**, **Region** and **Project Key** are in **Project Settings > Plugins > PurrNet Cheetah**. Before you
package, paste the key from your project's page on [purrnet.dev](https://purrnet.dev) there.
{% endtab %}
{% endtabs %}

If the project was set to **Player Hosted**, change **Hosting Mode** back to **Consensus**. Leave **Region** empty for the
region that answers first.

## Open a room and join it

{% tabs %}
{% tab title="Unity" %}
This is for a game with no NetworkManager:

```csharp
Session.Open();        // Create a room. PurrRunner.current.room has its code.
Session.Join(code);    // Join it, or return to the seat you left.
Session.Leave();
```
{% endtab %}

{% tab title="Godot" %}
```gdscript
Session.open()        # Create a room. Session.room has its code.
Session.join(code)    # Join it, or return to the seat you left.
Session.leave()
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
Session.Open();        // Create a room. Session.Room has its code.
Session.Join(code);    // Join it, or return to the seat you left.
Session.Leave();
```
{% endtab %}

{% tab title="Three.js" %}
```ts
Session.open();        // Create a room. Session.room has its code.
Session.join(code);    // Join it, or return to the seat you left.
Session.leave();
```
{% endtab %}

{% tab title="Unreal" %}
```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Open();         // Create a room. Match->GetRoom() has its code.
Match->Join(Code);     // Join it, or return to the seat you left.
Match->Leave();
```
{% endtab %}
{% endtabs %}

* Opening a room starts a **new match** in it. What you played alone before isn't kept.
* Your current match keeps running until the room lets you in. If the room can't open, you stay in it and hear why.
* After a lost connection, join with the same code to get your seat back. A restarted game is a new player.
* When the last player leaves on purpose, the room closes at once. After a lost connection it stays for two minutes.
* To end the match for everyone, finish it in simulated code. No player's machine can end it alone.
* Opening with a port, such as 7777, is always Player Hosted.

## What a room takes

* 2 to 64 players, at 1 to 120 ticks a second.
* Up to 254 bytes of input from each player every tick.
* Players up to about 400 ms from the room's region. Farther away, their inputs come too late to count: they move on
  their own screen and are put back. Pick a region near all the players.
* Nothing that needs a host: [hiding state](hiding-state.md), [endless worlds](../world/endless-worlds.md),
  [hitting what a player saw](../world/physics/hitting-what-a-player-saw.md) and
  [your own check of who joins](who-may-join.md) need a Player Hosted game or a dedicated server.
* No [native functions](../simulated-code/native-functions.md) while the match starts.
* Every player's machine has the whole match, so a changed game could read what another player should not see.

A game that asks for more hears which limit it met when it opens a room.

{% tabs %}
{% tab title="Godot / Godot C#" %}
## When a room won't open

* **No project.** Rooms without one work only while you play from the editor. Link one at the top of the Cheetah panel
  and export again. Rooms made with a project and rooms made without one are apart.
* **Unregistered build.** A room takes only builds its project knows. Sign in at the top of the panel as a member of the
  project. Then opening a room in Play registers what you play, and an export registers what it carries.
* **Exporting on a build machine.** Set `PURR_CONSENSUS_PUBLISHER_TOKEN` to the token on your project's Relay page.
* **Another build.** Everyone in a room runs the same one. Export again after you change the simulation.
{% endtab %}

{% tab title="Three.js" %}
## When a room won't open

* **No project.** Rooms without one work on the dev server's pages and on a
  [temporary link](where-a-match-is-played/relay-rooms.md#send-friends-a-link) only. Give `Simulation.load` a `projectKey`
  and build again. Rooms made with a project and rooms made without one are apart.
* **Unregistered build.** A room takes only builds its project knows. `npm run dev` registers what you play. The first
  time, the room is refused with a link that signs you in to purrnet.dev. Open a room again once you have.
* **Building for release.** `npm run build` registers what it built. On a build machine, set
  `PURR_CONSENSUS_PUBLISHER_TOKEN` to the token on your project's Relay page.
* **Another build.** Everyone in a room runs the same one. Reload the page after you deploy.
{% endtab %}

{% tab title="Unreal" %}
## When a room won't open

* **No Project Key.** Rooms without one work only in games the editor runs. Set the key and package again.
* **Unregistered build.** A room takes only builds its project knows. In Play, the editor registers what you play with the
  account signed in under **Tools > PurrNet > PurrNet Packages**, a window of the separate PurrNet plugin. Packaging
  registers each level's match.
* **Packaging on a build machine.** Set `PURR_CONSENSUS_PUBLISHER_TOKEN` to the token on your project's Relay page.
* **An Authenticator.** A project that has one can't open a Consensus room. Use Player Hosted or a dedicated server.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## With Lion's NetworkManager

The rest of this page is for games that use [PurrNet Lion](../README.md#cheetah-and-lion)'s NetworkManager.

### Race a second player

The **Consensus Sprint** sample is a two-player race that shows the whole setup. Use a **fresh Unity 6 project** with
Unity UI installed. The sample plays at 60 Hz, its NetworkManager's **Tick Rate**, with two players.

1. In **Window → Package Manager → + → Install package from git URL**, install
   `https://github.com/PurrNet/Cheetah-Unity.git`. Use a Cheetah release that includes **Consensus Sprint**.
   Consensus uses Lion's transport: if you don't have Lion (the **PurrNet** package) 1.27.0-beta.13 or newer, install
   `https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0-beta.13` from the same menu.
2. In the Package Manager, select **PurrNet Cheetah → Samples → Consensus Sprint → Import**, and open
   `ConsensusSprint.unity`. On the **NetworkManager**, check that **Purr Transport → Hosting Mode** is
   **Consensus**. **Region** starts at `france`. You can choose another, or **Auto (best region)**, before creating a room.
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

### Use it in your game

#### Settings

A room runs at the **Tick Rate** of the NetworkManager on the machine that creates it, up to 120. Everyone who joins
runs at the room's rate ([The tick rate](settings.md#the-tick-rate)).

Set the most players in your game's existing settings, or declare them once, above your classes. For a two-player game,
use the same as the sample:

```csharp
using PurrNet.Cheetah;

[assembly: Settings(maxPlayers = 2)]
```

#### The scene

Put a **NetworkManager** with a **PurrTransport** in your simulated scene, and assign its network rules and transport.
If a menu starts play, set both automatic start flags to **None**.

New transports choose Consensus when Cheetah is installed. On an existing component, select it yourself under
**Hosting Mode**.

#### Creating and joining a room

A new PurrTransport has **Local Discovery** checked, so testing on your own machine needs no room name. **Region** can
stay on **Auto (best region)**: the room opens near its creator. Then make one start call per machine, from ordinary menu callbacks:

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

#### How the sample's game code works

In `SprintRace.cs`, the clock is already running when the first player joins, and the race waits for both players
before it accepts a step. Each `[Command]` uses the caller's `[Sender]` to select the lane, so a button can't choose
another player's score.

To end a game, store the winner in simulated state and call `Match.Finish()`. `View(verified: true, ...)` presents
the result once the local simulation has applied the relay's closed tick. Competitive rewards still need independent
validation.

### Good to know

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

### When a room won't open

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
