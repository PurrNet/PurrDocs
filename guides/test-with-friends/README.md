---
description: Test Unity multiplayer with a friend using Lion's PurrTransport. Host a named room and join it from a second machine.
---

# Test with friends

You can test with a second player on your own machine first, then send a build to a friend. With [PurrTransport](../../systems-and-modules/transports/purr-transport.md), nobody has to open a port.

## Before you start

1. A new Network Manager already uses a **PurrTransport**. If yours uses another transport, add the **PurrTransport** component to its object and drag it into the Network Manager's **Transport** field.
2. If PurrTransport shows **Hosting Mode**, choose **Player Hosted**. It shows this only when PurrNet Cheetah is installed too.

By default, the Unity editor starts as host, and a build or an editor clone joins as a client. **Start Server Flags** and **Start Client Flags** on the Network Manager decide this.

## On your own machine

With a build:

1. Make a build of your game.
2. Press Play in the editor. You are the host.
3. Start the build. It joins you.

With [Multiplayer Play Mode](https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@latest), Unity's package for running extra players beside the editor:

1. In its window, tick **Player 2** and wait until it is active.
2. Press Play. The editor hosts, and the extra player joins you.

From PurrNet 1.27, a new PurrTransport has **Local Discovery** turned on, so both find each other without a room name. In older versions, both use the **Room Name** on PurrTransport.

## With a friend

1. If PurrTransport shows **Local Discovery**, turn it off.
2. Set a **Room Name** that nobody else would pick. Both of you need exactly the same one.
3. Make a build and send your friend the whole build folder.
4. Press Play in the editor. You host the room.
5. Your friend starts the build and joins you.

If you both have the project, one of you can stay in the editor and the other can use a build or a clone. When two editors press Play with the default flags, both try to host.

In a real game, let players choose instead. Clear both start flags, set `roomName` on the transport from your menu, and call `StartHost()` or `StartClient()` on the Network Manager. [PurrLobby](../../tools/purrlobby/README.md) has ready-made menus for this.

## If you can't join

* Check that the room name is the same on both sides, and that the host started first.
* Check that both run the same version of your game. Make a new build after you change prefabs, scenes or network code.
* Look at [Troubleshooting](../../getting-started/troubleshooting.md).

Until you [link a free project](../../systems-and-modules/transports/purr-transport.md#link-your-game), rooms run on PurrNet's shared test relay. Link one before you release.
