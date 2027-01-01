---
description: What a dedicated server is, when your Unity game needs one, and how to build and start one with PurrNet Lion.
---

# ☁️ Game Server Hosting

A dedicated server is a build of your game that runs without a player: no picture, no sound, no input. Players connect to it instead of to a [host](../terminology/host.md).

## Do you need one?

| | A player hosts | Dedicated server |
| --- | --- | --- |
| Cost | Free with [PurrNet's relay](../systems-and-modules/transports/purr-transport.md) | You pay for the machine |
| Setup | None | A server build and somewhere to run it |
| When the host leaves | The game ends, or [moves to another player](../systems-and-modules/host-migration/README.md) | There is no host who can leave |
| Cheating | The host can cheat | The server is out of reach for players |
| Good for | Playing with friends | Competitive games and worlds that stay online |

Start with a player as host. You can move to a dedicated server later without rewriting your game.

## Make a server build

1. Pick a transport players can reach directly: [UDP](../systems-and-modules/transports/udp-transport.md), or the [Web Transport](../systems-and-modules/transports/web-transport.md) for browser games. Set its port.
2. On the Network Manager, keep **Server Build** in **Start Server Flags**. It is there by default, and starts the server when the build starts.
3. In Unity Hub, add **Linux Dedicated Server Build Support** to your editor.
4. In **File > Build Profiles**, choose **Linux Server** and build. In Unity 2022, that is **Dedicated Server** in **File > Build Settings**.

{% hint style="warning" %}
Don't use a normal Linux build. It crashes on a machine without a display, which is what most providers give you.
{% endhint %}

If your game opens in a menu, nobody is there to press a button on the server. Load the scene that has your Network Manager yourself:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class ServerStart : MonoBehaviour
{
#if UNITY_SERVER
    private void Start() => SceneManager.LoadScene("Game");
#endif
}
```

## Run it

Start the build on any machine whose port players can reach. Players set the machine's address and port on their transport, and call `StartClient()`.

A game server provider starts and stops machines for you, close to your players:

* [Edgegap](edgegap.md): build, upload and start your server from a window in Unity.
* [Gameye](gameye.md): upload your server as a Docker image and start it with a web request.

## Next

* [Game Hosts](../services/backend/game-hosts.md): let PurrNet start a server for each lobby or match.
* [Server Auth](../terminology/server-auth-safe.md): keep your rules on the server.
