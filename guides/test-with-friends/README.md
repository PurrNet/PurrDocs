---
description: Test your Unity multiplayer game with a second editor on your computer, or over the internet with a friend.
---

# Test with friends

Open a second editor to test on your own computer. To play with a friend, send them a build. With [PurrTransport](../../systems-and-modules/transports/purr-transport.md), which a new Network Manager already uses, nobody has to open a port.

## On your own computer

{% tabs %}
{% tab title="Multiplayer Play Mode" %}
1. Install Unity's [Multiplayer Play Mode](https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@latest) package (Unity 6).
2. In its window, tick **Player 2** and wait until it is active.
3. Press Play.
{% endtab %}
{% tab title="ParrelSync" %}
1. Install [ParrelSync](https://github.com/VeriorPies/ParrelSync), which works in any Unity version.
2. Create a clone of your project with it and open the clone in a second editor.
3. Press Play in your main editor, then in the clone.
{% endtab %}
{% endtabs %}

Your main editor hosts, and the other one joins it. You don't need a build, a room name or an account for this.

In a project from before PurrNet 1.27, turn on **Local Discovery** on the PurrTransport, or give both the same **Room Name**.

## With a friend

1. On the PurrTransport, turn off **Local Discovery** and set a **Room Name** that nobody else would pick.
2. Make a build and send your friend the whole build folder.
3. Press Play in the editor. You host the room.
4. Your friend starts the build and joins you.

## Let players choose

In a real game, players press Host or Join in a menu. Clear **Start Server Flags** and **Start Client Flags** on the Network Manager, so nothing starts by itself. Then set `roomName` on the transport from your menu, and call `StartHost()` or `StartClient()` on the Network Manager.

[PurrLobby](../../tools/purrlobby/README.md) has ready-made menus for this.

## If you can't join

* **Same room name:** check that it is the same on both sides, and that the host started first.
* **Same version:** make a new build after you change prefabs, scenes or network code.
* **One host:** two main editors both host. If you and your friend both have the project, one of you has to use a clone or a build.
* **Hosting Mode:** if you see this setting on the PurrTransport, choose **Player Hosted**. It appears only when Cheetah is installed too.

For anything else, see [Troubleshooting](../../getting-started/troubleshooting.md).

## Next

* [Link your game](../../systems-and-modules/transports/purr-transport.md#link-your-game): get your own free relay before you release. Until then, rooms run on a shared one for testing.
* [Simulating latency](../../systems-and-modules/transports/simulating-latency.md): see how your game plays on a slow connection.
