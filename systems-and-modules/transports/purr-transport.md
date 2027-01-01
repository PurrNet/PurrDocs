---
description: PurrTransport connects PurrNet Lion players through PurrRelay, PurrNet's free relay. Players host and join by room name, with no port forwarding.
---

# PurrRelay with PurrTransport

With PurrTransport, a player hosts the game and friends join by room name. The data travels through PurrRelay, PurrNet's relay servers, so nobody has to forward a port or rent a server. It's free in development and in released games, and works on desktop, mobile and in the browser.

## Try it on your PC

A new [Network Manager](../network-manager/README.md) already has a PurrTransport. If yours doesn't, add the component and drag it to **Transport**.

Press Play, then press Play in a second editor (Multiplayer Play Mode or ParrelSync). It joins the first one. With **Local Discovery** on, which is the default since PurrNet 1.27, copies of the game on the same PC find each other without a room name.

## Host and join a room

To play with someone on another PC, both need the same room name. Set **Start Server Flags** and **Start Client Flags** on the Network Manager to **None**, and start from your menu:

```csharp
using PurrNet;
using PurrNet.Transports;
using UnityEngine;

public class RoomMenu : MonoBehaviour
{
    [SerializeField] private NetworkManager _manager;
    [SerializeField] private PurrTransport _transport;

    // Show the code to the host, so they can send it to friends
    public string Host()
    {
        var code = UnityEngine.Random.Range(100000, 1000000).ToString();
        _transport.roomName = code;
        _manager.StartHost();
        return code;
    }

    public void Join(string code)
    {
        _transport.roomName = code;
        _manager.StartClient();
    }
}
```

For a list of open games, invites or matchmaking, use [PurrLobby](../../tools/purrlobby/README.md).

## Link your game

Until you link your game to a free project, its rooms run on a shared relay for testing. Link it before you release, for as many players and as much traffic as you need:

1. Exit Play Mode and select the PurrTransport.
2. Click the link button in its inspector: **Install PurrServices & link**, **Link free project** or **Sign in & link free project**. To use a project you already have, open **Tools > PurrNet > PurrServices**.
3. In PurrServices, check the **Player Builds** profile. Your released game uses that one, and the editor can use another project.

Your [dashboard](https://purrnet.dev/dashboard) then shows the players and the traffic. There is also a [video of the setup](https://purrnet.dev/free/relay).

## Settings

| Setting | What it does |
| --- | --- |
| **Local Discovery** | Finds games on the same PC, with no room name. Turn it off to type a **Room Name**. Setting `roomName` in code turns it off too. |
| **Room Name** | The room to host or join. |
| **Region** | Where the rooms you host run. **Auto** picks the closest region. |
| **Connect Players Directly (P2P)** | Tries to connect players straight to the host, for a lower ping, and uses the relay if that fails. Turn it on for the host and the clients. A player whose direct connection breaks later is disconnected. |
| **Network Simulation** | [Fakes a bad connection](simulating-latency.md) while you test. |

## Good to know

* **When the host leaves, the game ends**, unless you set up [Host Migration](../host-migration/README.md).
* **Players join the room in the host's region.** Only the host's **Region** matters.
* **Two open rooms need different names.** Once your game is linked, rooms of other games can't clash with yours.
* **If you see Hosting Mode**, choose **Player Hosted**. It appears when PurrNet Cheetah is installed too.
* **Is a relay down?** The [status page](https://purrnet.dev/status) has a map of all of them.

## Next

* [Let players pick a region](purr-transport/regions.md): show the regions with their ping
* [Show the ping](purr-transport/ping.md): in the game, or before joining
* [Test with friends](../../guides/test-with-friends/README.md): play with someone on another PC
