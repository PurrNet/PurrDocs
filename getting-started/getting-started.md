---
description: >-
  Add a Network Manager to a Unity scene, choose its rules and start as a host
  with PurrNet Lion.
icon: sign-posts-wrench
---

# Minimal setup

One object in your scene is enough to go online: the [Network Manager](../systems-and-modules/network-manager/README.md). [Install Lion](installation-setup.md) first.

{% embed url="https://youtu.be/CGPwjSfuvv8" %}

## Add a Network Manager

1. Right-click in the Hierarchy and choose **PurrNet > NetworkManager**. You get an object with a Network Manager and a [PurrTransport](../systems-and-modules/transports/purr-transport.md), which connects your players.
2. In **Network Rules**, pick one of the presets that come with Lion. The other settings then appear.
   * **Unsafe:** clients may do almost anything. Use it for a prototype with players you trust.
   * **ServerStrict:** the server decides. Use it when players compete.
3. Next to **Network Prefabs**, press **New**. This creates the list of prefabs you can spawn over the network.
4. Press Play. The **Stop Server** and **Stop Client** buttons on the Network Manager turn green.

You are now the server and a player at the same time, which is called a [host](../terminology/host.md).

## Good to know

* **The editor starts as a host by itself.** A build, or a second editor, joins as a client. Change this with **Start Server Flags** and **Start Client Flags** on the Network Manager.
* **You can change the rules later.** See [Network Rules](../systems-and-modules/network-manager/network-rules.md) for what each preset allows.

## Next

* [Setting up a player](../guides/setting-up-a-player.md): give everyone who joins a character to control.
* [Test with friends](../guides/test-with-friends/README.md): join with a second player.
