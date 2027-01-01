---
description: Limits that keep a mistake from running up your server bill, and what happens when a server is missing, crashes or won't stop.
---

# Server limits & failures

Servers cost you money, so PurrNet checks these limits before it calls your function. You change them under **Game Host** on the dashboard's **Lobbies** page.

## Limits

| Limit | Default | Range | Refused with |
| --- | --- | --- | --- |
| Server hours in 24 hours | 100 | 1 to 2,400 | `game_server_hours` |
| Servers running together | 10 | 1 to 100 | `game_servers_full` |
| Servers started in 24 hours | 200 | 1 to 5,000 | `game_starts_per_day` |
| Games one player may start in an hour | 10 | 1 to 60 | `game_starts_per_player` |
| Minutes a server may run | 120 | 5 to 1,440 | The server is stopped |

A running server counts with all the minutes it may still run, and gives back the rest when it ends. Your provider's bill can still differ, for example for idle machines or traffic.

[Always-on servers](always-on-servers.md) only use the limit per player and the longest game.

## When no server is available

If your function fails or a limit is reached, starting the game is refused. Turn on **Let a player host if no server is available** and the players get a game over the PurrNet relay instead:

* **In a lobby,** the lobby's host hosts it.
* **In a casual match,** PurrNet picks one of the players.

Competitive matches always need a server, and so do queues with your own list of regions.

If a server was started but isn't ready within 3 minutes, a casual match falls back in the same way. A lobby's game ends with `start_timeout`, and the host can start again.

## When the lobby ends

PurrNet stops a server 2 minutes after its lobby ended. Turn off **Stop a server 2 minutes after its lobby is gone** if players leave the lobby once they are playing.

## When a server crashes

After about 2 minutes, the game ends with `server_lost` and the lobby can start a new one. PurrNet also calls your function with `"stop"`, in case the server is still running.

This needs PurrLobby 2.0.0-beta.5 or newer in the server build for matches. A server that never opened its connection to PurrNet runs until its minutes are up.

## When a server stays on "stopping"

Your function failed to stop it. PurrNet tries again for about a day, and the server counts as running until then. The list on the dashboard shows the error and two buttons:

* **Retry stop** calls your function again right away. Use it after you fixed the function.
* **Mark as stopped** takes the server off the list. Use it only when your provider shows that the server isn't running.

## Next

* [Start a server for each game](my-own-servers.md): the function that starts and stops them.
* [Game Hosts](../game-hosts.md): choose who runs the game.
