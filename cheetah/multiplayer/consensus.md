---
description: Play in a room where every player is a client, so the player who made the room can leave and the match goes on.
---

# Consensus rooms: no host

In a **Consensus** room, no player's machine is in charge. The player who made the room can leave, and everyone else keeps playing. A player with a bad connection doesn't hold up the others.

Consensus is the default way to open a room, so there is nothing to turn on.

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

* Opening a room starts a **new match** in it. You don't need to start one first.
* If you're already playing alone, that match keeps running until the room lets you in, and isn't kept after that. If the room can't open, you stay in it and hear why.
* After a lost connection, join with the same code to get your seat back. A game that was restarted counts as a new player.
* To end the match for everyone, finish it in simulated code. No player's machine can end it alone.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
While you test, you don't need these calls. Pressing Play opens a test room for you, and other copies of the game on this computer join it. See [What starts a match](where-a-match-is-played.md#what-starts-a-match).
{% endtab %}
{% endtabs %}

## Link a project before you release

While you work on the game, rooms need no linked project. A released game can't open or join Consensus rooms without one. Linking a PurrNet project is free.

{% tabs %}
{% tab title="Unity" %}
Link a project in **Project Settings > PurrNet Cheetah** before you build.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Link a project at the top of the **Cheetah** panel, at the bottom of the editor, before you export.
{% endtab %}

{% tab title="Three.js" %}
On the pages of `npm run dev`, rooms work with nothing set up. Before you release the page, give it the public key of a free project from [purrnet.dev](https://purrnet.dev):

```ts
const sim = await Simulation.load(game, { projectKey: "pk_pub_..." });
```
{% endtab %}

{% tab title="Unreal" %}
Before you package, copy the key from your project's page on [purrnet.dev](https://purrnet.dev). Paste it as **Project Key** in **Project Settings > Plugins > PurrNet Cheetah**.
{% endtab %}
{% endtabs %}

[Link your project](where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release) has the steps for each engine, and how to use a project you already have.

## Choose the hosting mode and region

* **[Hosting Mode](README.md#hosting-mode)** says who runs the match. It is **Consensus** unless you changed it.
* **Region** is where the room runs. Leave it empty to use the region that answers first.

{% tabs %}
{% tab title="Unity" %}
Both are in **Project Settings > PurrNet Cheetah**, and on the `PurrRunner`'s Inspector. If your game uses Lion's NetworkManager, its PurrTransport has a **Hosting Mode** of its own. See [With Lion's NetworkManager](#with-lions-networkmanager).
{% endtab %}

{% tab title="Godot / Godot C#" %}
Both are in **Project Settings > Cheetah**. A `PurrRunner` node can have its own choice in the Inspector.
{% endtab %}

{% tab title="Unreal" %}
Both are in **Project Settings > Plugins > PurrNet Cheetah**.
{% endtab %}
{% endtabs %}

Opening a room with a port, such as 7777, is always Player Hosted.

## Late joiners

{% version range=">=0.58.0" %}
Someone who joins a match under way has to get its state from somewhere. If another player simply sent theirs, a cheater could send a changed one. So the late joiner's machine plays the match again from its start, in the background and much faster than it was played, and gets the right one by itself. In a long match that takes a while. You choose what matters more:

| Late Joiners | What a late joiner does | Good for |
|---|---|---|
| **Checked**, the default | Plays the match from its start. If that would take longer than the **Late Join Limit**, 20 seconds unless you change it, takes a player's copy instead. If two or more players have the same state, takes that right away | Most games |
| **Always Checked** | Plays the match from its start, however long it takes. Never takes a copy | Competitive games |
| **Never Checked** | Takes a player's copy right away | The fastest joins, among friends |

Each player's own game decides, so a cheater who opens the room can't loosen it for the others.

{% tabs %}
{% tab title="Unity" %}
Set it in **Edit > Project Settings > PurrNet Cheetah > Match**, or with `[assembly: Settings(lateJoiners = LateJoiners.AlwaysChecked)]`. The `PurrRunner` can have its own, which code can change before a join. For example, a game can always check its ranked matches, and show how far the join is:

```csharp
using PurrNet.Cheetah;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.UI;

public class RankedMenu : MonoBehaviour
{
    public Slider bar;

    public void Join(string code)
    {
        PurrRunner.current.lateJoiners = PurrLateJoiners.AlwaysChecked;
        Session.Join(code);
    }

    // 0 to 1, and 1 once this player is in
    void Update() => bar.value = PurrRunner.current.joinProgress;
}
```
{% endtab %}

{% tab title="Godot" %}
Set it in **Project Settings > Cheetah**. Code can change it before a join. For example, a game can always check its ranked matches, and show how far the join is:

```gdscript
extends ProgressBar # With Max Value at 1

func join(code: String) -> void:
	Purr.late_joiners = PurrRunner.LateJoiners.ALWAYS_CHECKED
	Session.join(code)


# 0 to 1, and 1 once this player is in
func _process(_delta: float) -> void:
	value = Session.join_progress
```
{% endtab %}

{% tab title="Godot C#" %}
Set it with `[assembly: Settings(lateJoiners = LateJoiners.AlwaysChecked)]`, or in **Project Settings > Cheetah** when the game has no such line. Code can change it before a join. For example, a game can always check its ranked matches, and show how far the join is:

```csharp
public partial class RankedMenu : ProgressBar // With Max Value at 1
{
    public void Join(string code)
    {
        Session.LateJoiners = LateJoiners.AlwaysChecked;
        Session.Join(code);
    }

    // 0 to 1, and 1 once this player is in
    public override void _Process(double delta) => Value = Session.JoinProgress;
}
```
{% endtab %}

{% tab title="Three.js" %}
Set it with `purr({ lateJoiners: "always-checked" })` in `vite.config.ts`. Code can change it before a join. For example, a game can always check its ranked matches, and show how far the join is:

```ts
sim.lateJoiners = "always-checked"; // or as the page loads it: Simulation.load(game, { lateJoiners: "always-checked" })
Session.join(code);

// Each frame: 0 to 1, and 1 once this player is in
bar.value = sim.status.joinProgress;
```
{% endtab %}

{% tab title="Unreal" %}
Set it in **Project Settings > Plugins > PurrNet Cheetah**. Code can change it before a join. For example, a game can always check its ranked matches, and show how far the join is:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>(); // Blueprint nodes too
Match->SetLateJoiners(EPurrLateJoiners::AlwaysChecked);
Match->Join(Code);

// Each frame: 0 to 1, and 1 once this player is in
Bar->SetPercent(Match->GetJoinProgress());
```
{% endtab %}
{% endtabs %}

With **Always Checked**, a join can fail, and the player is told why:

* **The match has gone on too long.** The relay keeps a match's inputs for hours, not forever: about two and a half hours for 16 players who aim all the time, and many more with fewer players or with keys alone.
* **Their machine is too slow** to ever catch up with the match.
{% endversion %}

{% version range="<0.58.0" %}
A late joiner's machine plays the match again from its start. In a match that has gone on for ten minutes, or less in a game that's heavy to run, it takes a player's copy instead. You can't choose.
{% endversion %}

## What a room can hold

* 2 to 64 players.
* 1 to 120 ticks a second. A *tick* is a fixed step of the match's time.
* Up to 254 bytes of input from each player every tick.
* Players up to about 400 ms from the room's region. Farther away, their inputs come too late to count: they move on their own screen and are put back. Pick a region near all the players.

If your game asks for more, opening a room tells you which limit it met.

Some features need a host, so they don't work in a Consensus room. Use a Player Hosted game or a [dedicated server](where-a-match-is-played/dedicated-servers.md) for these:

* [Hiding information from players](hiding-state.md). In a Consensus room, every player's machine has the whole match, so a changed game could read what another player should not see.
* [Endless worlds](../world/endless-worlds.md).
* [Hitting what a player saw](../world/physics/hitting-what-a-player-saw.md).
* [Your own check of who joins](who-may-join.md).

You also can't use [native functions](../simulated-code/native-functions.md) while the match starts.

## How it works

The relay runs the clock. It closes each tick with the same set of inputs for everyone.

Each machine predicts its own player's actions, so they show at once. If the agreed inputs turn out to be different, the machine corrects its simulation. When a player's input comes too late for its tick, the match goes on without it, and only that player's screen is corrected.

When the last player leaves on purpose, the room closes at once. After a lost connection it stays for two minutes.

{% tabs %}
{% tab title="Godot / Godot C#" %}
## When a room won't open

* **No project.** Rooms without one work only while you play from the editor. [Link one](where-a-match-is-played/relay-rooms.md#link-your-project-before-you-release)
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

### Try the two-player sample

The **Consensus Sprint** sample is a two-player race that shows the whole setup. Use a **fresh Unity 6 project** with Unity UI installed.

**Install the packages.** In **Window → Package Manager → + → Install package from git URL**:

1. Install `https://github.com/PurrNet/Cheetah-Unity.git`. Use a Cheetah release that includes **Consensus Sprint**.
2. Consensus uses Lion's transport. If you don't have Lion (the **PurrNet** package) 1.27.0-beta.13 or newer, install `https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0-beta.13`.

**Set up the scene.**

1. In the Package Manager, select **PurrNet Cheetah → Samples → Consensus Sprint → Import**, and open `ConsensusSprint.unity`.
2. On the **NetworkManager**, check that **Purr Transport → Hosting Mode** is **Consensus**.
3. **Region** starts at `france`. You can choose another, or **Auto (best region)**, before creating a room.
4. Leave **Advanced → Master Server** at `https://purrtransport.purrservers.com/`.

**Link a project.**

1. In the transport's Inspector, choose **Install PurrServices & link** and follow the sign-in prompt to create a project. With PurrServices installed, you can choose an existing project in **Tools → PurrNet → PurrServices**.
2. Check **Player Builds**. If the Editor override is enabled, link the same project there too.

**Play.**

1. In **File → Build Profiles**, make this the only enabled scene.
2. Build a player, and run two copies of that same build. You can also play from two copies of the project in the Editor, with the same project link.
3. In the first window, click **Create**.
4. In the second, replace the room code with the first window's code and click **Join**.
5. Tap **Sprint** in each window. Both scores should move on both screens. The first to ten wins.
6. To try reconnecting, click **Leave** before the finish, then **Join** from the same window without changing the code. Your lane and steps come back.

Pick a fresh code for the next race.

### Use it in your game

#### 1. Set up the scene

* Put a **NetworkManager** with a **PurrTransport** in your simulated scene, and assign its network rules and transport.
* Under **Hosting Mode**, check that the transport uses Consensus. New transports choose it when Cheetah is installed. On an existing component, select it yourself.
* If a menu starts play, set both automatic start flags to **None**.

#### 2. Set the player limit

Set it in your game's existing settings, or declare it once, above your classes. For a two-player game, use the same as the sample:

```csharp
using PurrNet.Cheetah;

[assembly: Settings(maxPlayers = 2)]
```

#### 3. Create and join a room

Make one start call per machine, from ordinary menu callbacks:

```csharp
networkManager.StartHost();    // Create a new room and enter as a client.

// In the other instance
networkManager.StartClient();  // Join the room this machine hosts, or reclaim this player's seat.
```

Each `StartHost()` makes up a new room. `StartClient()` joins the one this machine hosts now. A client started first waits up to a minute for it.

This works with no room name because a new PurrTransport has **Local Discovery** checked. A build looks for the rooms of the machine that built it. So your Editor and your builds find each other, on a phone or in a browser too.

#### 4. Play with someone on another machine

Give both players the same room name in the same project. In the Inspector, uncheck **Local Discovery** and fill in **Room Name**. Or set the name from code, which turns Local Discovery off:

```csharp
transport.roomName = "race";
networkManager.StartHost();

// On the other machine
transport.roomName = "race";
networkManager.StartClient();
```

A PurrTransport saved before Local Discovery existed keeps its Room Name until you check the box. If the Inspector shows no **Local Discovery**, update Lion or set room names as above.

#### 5. End the match

Store the winner in simulated state and call `Match.Finish()`. It ends the match for everyone. `View(verified: true, ...)` presents the result once the local simulation has applied the relay's closed tick.

Before you grant competitive rewards, have your server [check the match](check-match.md).

### How the sample's game code works

In `SprintRace.cs`, the clock is already running when the first player joins. The race waits for both players before it accepts a step.

Each `[Command]` uses the caller's `[Sender]` to select the lane, so a button can't choose another player's score.

### Details

* **Tick rate.** A room runs at the **Tick Rate** of the NetworkManager on the machine that creates it, up to 120. Everyone who joins runs at the room's rate ([The tick rate](settings.md#the-tick-rate)). The sample plays at 60 Hz.
* **Region.** With **Auto (best region)**, the room opens near its creator.
* **Late arrivals** appear once the relay has their first input, even when that input is neutral.
* **Owners.** Give objects an owner to read that player's keys. Objects with no owner read neutral input.
* **Leaving.** `networkManager.StopClient()` or `Session.Leave()` takes only this machine out. A disconnected player must call `StartClient()` to return, from the same manager and process.
* **`Session.End()` has no effect in Consensus.** When you call it from a button, the Console tells you. Use `Match.Finish()` in simulated code.
* **When the room closes.** When the last player leaves on purpose, the room closes at once and its name is free again. Stopping Play Mode and quitting the game count as leaving. A room left empty by a lost connection keeps running for up to two minutes, or until the match ends, so the player can return.
* **Connections.** Native players try UDP and browsers try WebRTC. Both can fall back to secure WebSockets.
* **When to keep Player Hosted.** Keep it for games that rely on a player server, server RPCs, server authenticators or `NetworkIdentity` replication. Consensus shares simulated state only through the agreed inputs.

### When a room won't open

* **Missing Hosting Mode.** Lion 1.26 still runs Player Hosted games. To use Consensus, update Lion as described above. If an earlier beta shows a separate **PurrLay URL**, check that it points to `https://purrtransport.purrservers.com/`.
* **Missing project.** Check the active Editor and Player Builds links. A public `transport.projectKey` override takes precedence over them. Keep private credentials out of the game.
* **Unregistered build.** Sign in under **Tools → PurrNet → PurrBackend** as a project member.
  * Creating a room in Play Mode registers a missing simulation ID.
  * Building a player registers the simulation when a scene includes a hosted transport.
  * Both send metadata only. Joining a room, or running an exported player, can't register a build.
* **Room name in use.** A project runs one room per name.
  * Join the running room with `StartClient()`, or set another Room Name.
  * A room closes when its last player leaves. After a crash or a lost connection it stays for two minutes.
  * Everyone who opens the scene shares its saved Room Name. Teammates testing in one project each need their own name, or **Local Discovery**, which never uses a name twice.
* **No room found.** Local Discovery looks for a host started on this machine, or by a build this machine made, in the same project and Hosting Mode.
  * Start the host, or set the host's Room Name to join a room hosted elsewhere.
  * With a direct local Master Server address, set Room Name.
* **Join refused.** Check the room code and the project.
  * Rebuild after a change to simulated code or a scene, and run the same build on both machines.
  * A restarted app loses its private seat token.
  * A room that everyone left has closed. Create it again with `StartHost()`.

For the relay itself, linking projects and picking a region, see [PurrRelay with PurrTransport](https://purrnet.dev/docs/systems-and-modules/transports/purr-transport) in the PurrNet docs.
{% endtab %}
{% endtabs %}

## Next

* [Check a finished match](check-match.md): find out who won without trusting a player's machine.
* [Ranked matches: choose who plays](ranked-matches.md): a pass for each account your matchmaker put together.
* [Host, join and leave](where-a-match-is-played.md): a whole menu, and the connection's status.
* [Match settings](settings.md): the tick rate and the player limit.
* [When the host leaves](where-a-match-is-played/when-the-host-leaves.md): how Player Hosted rooms differ.
