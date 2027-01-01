---
description: Keep game servers running on your own machines, and let PurrNet give each lobby or match to one that is waiting.
---

# Always-on servers

Run your game servers on a rented machine, your own hardware or a PC under your desk. Each server connects to PurrNet and waits. When a game starts, a waiting server gets it, and the players join right away. You don't need a cloud function.

## Set it up

1. On the dashboard's **Lobbies** page, choose **Always-on servers** under **Game Host** and press **Make a key**. The key is shown once.
2. [Build your game as a dedicated server](server-build.md), with PurrLobby 2.0.0-beta.4 or newer.
3. Start the server with the key and the port that players reach. Open that UDP port in the firewall.

```bash
docker run -d --restart always -p 7777:7777/udp \
  -e PURR_HOST_KEY=<your key> \
  -e PURR_SERVER_PORT=7777 \
  my-game-server
```

4. When the page says that a server is waiting, press **Save and test**. The server takes a test game, which then ends again.

A server plays one game and quits. `--restart always` starts it again for the next one. To play several games at the same time, run several servers, each on its own port.

{% hint style="warning" %}
Anyone with the key can offer a server to your players. Keep it out of your game build and your repository. If it leaks, press **Make a new key**. The old one stops working, and running games continue.
{% endhint %}

## Variables

| Variable | |
| --- | --- |
| `PURR_HOST_KEY` | The key from the dashboard |
| `PURR_SERVER_PORT` | The port that players reach |
| `PURR_LISTEN_PORT` | Only if the server listens on another port than that |
| `PURR_SERVER_ADDRESS` | Only if players reach the server at another address than the one it connects from, or if it connects over IPv6 |
| `PURR_SERVER_REGION` | A matchmaking region such as `eu-central`. The server then only gets matches of that region |

## Good to know

* **A server only gets players with its own game version.** Run the old and the new version side by side during an update.
* **When every server is in use,** the start is refused with `no_server_waiting`. Turn on **Let a player host if no server is available** to play over the relay instead. See [when no server is available](limits.md#when-no-server-is-available).
* **A server has one minute** to take a game it was given. After that, the lobby's host can start again.
* **When a server crashes,** its game ends as soon as the server is back, or after about 2 minutes.
* **A scope can have 200 servers connected.** You can also limit how many games a player may start in an hour and how long a game may last.

## Next

* [The server build](server-build.md): build your game as a dedicated server.
* [Server limits & failures](limits.md): what happens when no server is available.
* [Servers without PurrLobby](server-protocol.md): connect a server of any kind over a WebSocket.
