---
description: Connect players through Epic Online Services in PurrNet Lion. Install the transport and Epic's plugin, then host and join.
---

# EOS Transport

The EOS Transport connects players through [Epic Online Services](https://dev.epicgames.com/en-US/services). One player hosts, and the others join with the host's Epic product user ID.

This is PurrNet's own EOS transport. The community has [another one](eos-transport-community.md).

{% embed url="https://github.com/PurrNet/PurrNetEOSTransport" %}

## Install it

1. Open **Tools > PurrNet > PurrNet Packages** and install **EOS Transport**.
2. Install the PlayEveryWare EOS plugin, which contains Epic's SDK. In the Package Manager, choose **Add package from git URL** and paste `https://github.com/PlayEveryWare/eos_plugin_for_unity_upm.git`.
3. Enter your Epic product's credentials in **Tools > EOS Plugin > EOS Configuration**.

The transport only compiles once the plugin is installed.

## Host and join

1. Add an **EOS Transport** to your Network Manager's object and drag it to **Transport**.
2. Add an **EOSManager** to the scene and sign the player in, as the plugin's guides describe.
3. Leave **Socket Name** as it is, or change it for everyone. It has to be the same on both sides.
4. The host calls `StartHost()`. Everyone else sets the host's product user ID, then joins:

```csharp
eosTransport.remoteProductUserId = hostProductUserId;
networkManager.StartClient();
```

## Good to know

* **Keep the host's window active while you test.** With two editors, a client may fail to join while the host's editor is in the background. Click the host's window after you start the client.
* **To install by hand**, add one of these git URLs in the Package Manager. `#release` is stable, `#dev` is the newest:

```
https://github.com/PurrNet/PurrNetEOSTransport.git?path=/Assets/EOSTransport#release
https://github.com/PurrNet/PurrNetEOSTransport.git?path=/Assets/EOSTransport#dev
```

## Next

* [Composite Transport](composite-transport.md): let players without Epic join too
* [PurrLobby](../../tools/purrlobby/README.md): menus to find and invite players
