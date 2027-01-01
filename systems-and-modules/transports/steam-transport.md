---
description: Connect players through Steam in PurrNet Lion. Install a Steam library, host with a Steam ID and let friends join.
---

# Steam Transport

The Steam Transport connects players through Steam. One player hosts and the others join with the host's Steam ID, without port forwarding. It works in Windows, Linux and macOS builds.

For a full walkthrough with pictures, follow [Connect with Steam](../../guides/steam-setup/connect-with-steam.md) by Judsin.

## Install a Steam library

The transport comes with Lion, but it needs a library to talk to Steam. Until you install one, the component is disabled.

* **Steamworks.NET**: open **Tools > PurrNet > PurrNet Packages** and install **Steamworks.NET**.
* **Facepunch.Steamworks**: install **Facepunch** in the same window. It includes Facepunch.Steamworks, so remove any copy you added yourself. It needs PurrNet 1.26 or newer.

Choose one. The project doesn't compile with both.

## Host and join

1. Add a **Steam Transport** to your Network Manager's object and drag it to **Transport**. Leave **Peer To Peer** on.
2. The host calls `StartHost()`.
3. Everyone else sets the host's Steam ID, then joins:

```csharp
steamTransport.address = hostSteamId.ToString();
networkManager.StartClient();
```

Players usually get that ID from a Steam lobby or an invite. A lobby only helps players find each other and share data such as names. It doesn't connect them: that's the transport's job. [PurrLobby](../../tools/purrlobby/README.md) has menus for lobbies.

## Settings

| Setting | What it does |
| --- | --- |
| **Peer To Peer** | On: players connect through Steam by Steam ID. Off: by IP address. |
| **Address** | The host's Steam ID, or the server's IP address without **Peer To Peer**. |
| **Server Port** | The port to connect through. Default: 5003. |
| **Dedicated Server** | Turn it on if the host is a [Steam Game Server](https://partner.steamgames.com/doc/features/multiplayer/game_servers). |
| **Send Rate**, **Send Buffer Size** | Limits per connection. Raise them only if you send a lot of data. |

<figure><img src="../../.gitbook/assets/SteamTransportExample.png" alt="The Steam Transport component"><figcaption></figcaption></figure>

## Good to know

* **Testing needs two Steam accounts**, on two PCs. On your own PC, use another transport while you build the game.
* **In a browser or on a phone**, the transport is disabled. Use a [Composite Transport](composite-transport.md) if those players should join too.

## Install by hand

In the Package Manager, choose **Add package from git URL**. For Steamworks.NET:

```
https://github.com/rlabrecque/Steamworks.NET.git?path=/com.rlabrecque.steamworks.net#2024.8.0
```

For Facepunch:

```
https://github.com/PurrNet/PurrNet-Facepunch.git?path=/Assets/PurrNetFacepunch#release
```

## Next

* [Connect with Steam](../../guides/steam-setup/connect-with-steam.md): the whole setup, step by step
* [Composite Transport](composite-transport.md): let players without Steam join too
