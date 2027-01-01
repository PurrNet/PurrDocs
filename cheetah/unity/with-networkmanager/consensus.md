---
description: Play without a host on Lion's PurrTransport, so that the match goes on when the player who opened the room leaves.
---

# Consensus with PurrTransport

With Lion's **PurrTransport**, your match can run without a host. The player who opened the room can leave, and the others keep playing. [Consensus rooms](../../multiplayer/consensus.md) explains how that works.

You need PurrNet Lion 1.27.0-beta.13 or newer.

## Turn it on

1. On your **PurrTransport**, set **Hosting Mode** to **Consensus**. If you add a new transport, it's set already.
2. Press **Install PurrServices & link** there, to link a free project. Built games need one.
3. Do you have a menu? Then set both start flags of the `NetworkManager` to **None**.

## Host, join and leave

Your buttons call the same methods as before:

```csharp
networkManager.StartHost();     // opens a room and joins it
networkManager.StartClient();   // joins the room
networkManager.StopClient();    // leaves it
```

On one computer, you don't need a code. Your editors and builds find each other, because the transport has **Local Discovery** ticked. This works for the builds that you put on a phone or open in a browser, too.

If your menu is in a scene of its own, load the level right after:

```csharp
networkManager.StartHost();
SceneManager.LoadScene("Race");   // keep the NetworkManager across scenes
```

## Play with someone on another computer

Give the room a name, and use the same one on both machines:

```csharp
transport.roomName = "race";
networkManager.StartHost();
```

```csharp
transport.roomName = "race";
networkManager.StartClient();
```

Only one room of your project can have a name at a time. For more than one match, make up a name for each and let players share it.

## Try the sample

**Consensus Sprint** is a race for two players:

1. In the Package Manager, select **PurrNet Cheetah**, open **Samples** and import **Consensus Sprint**.
2. Open `ConsensusSprint.unity`, and link a project on its PurrTransport.
3. Build it, and run the build twice.
4. Press **Create** in the first window. Type its code in the second one, and press **Join**.
5. Press **Sprint** in both. The first to ten wins.

During a race, press **Leave** in one window, then **Join** again. You get your lane and your steps back.

## Good to know

* **To come back after a lost connection,** call `StartClient()` again. If the player restarted the game, they come back as a new player.
* **To end the match for everyone,** [finish it in simulated code](../../simulated-code/match-result.md).
* **A room runs at the Tick Rate of the `NetworkManager` that opened it,** up to 120.
* **`A room named 'race' is already running`?** Join it with `StartClient()`, or use another name. A room closes when its last player leaves. After a lost connection, it stays open for two minutes.
* **`This build isn't registered`?** Sign in under **Tools > PurrNet > PurrBackend** as a member of the project, and build again.
* **Keep Player Hosted if your game uses server RPCs, `NetworkIdentity` objects or a server authenticator.** Without a host, there's no server to run them.
