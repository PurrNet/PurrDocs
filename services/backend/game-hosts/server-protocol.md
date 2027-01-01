---
description: The HTTP and WebSocket messages a game server uses with Game Hosts when it doesn't run PurrLobby.
---

# Servers without PurrLobby

A server that doesn't use PurrLobby talks to [Game Hosts](../game-hosts.md) itself, in any language.

## A server for one game

Send each HTTP request with `Authorization: Bearer <serverKey>`, the key your function got on start:

| Request | When |
| --- | --- |
| `POST <reportUrl>` with `{ "state": "running", "address": "…", "port": 7777 }` | Players can join. The address can't be changed afterwards |
| `POST …/verify` with `{ "playerId", "connectionToken" }` | A player connects. Let them in only if the answer is `valid` |
| `POST …/result` with `{ "resultId", "winningTeam" }` | A match is over |
| `POST <reportUrl>` with `{ "state": "stopped" }` | The game is over |

For a match, `reportUrl` ends with a query (`?match=…`). Keep it when you report, and leave it out of the `/verify` and `/result` addresses.

Keep a WebSocket open at `wss://purrnet.dev/ws/game-servers/<gameId>` with the same key during the game, and connect again if it drops:

| Message | |
| --- | --- |
| `{ "type": "ping" }` | Answer with `{ "type": "pong" }` |
| `{ "type": "kicked", "playerIds": […] }` | The lobby's host kicked these players |
| Close code `4001` | The game is over |

## An always-on server

Open a WebSocket at `wss://purrnet.dev/ws/always-on-servers` with `Authorization: Bearer <key>`, the key from the dashboard.

| You get | What to do |
| --- | --- |
| `{ "type": "authenticated" }` | Send `{ "type": "ready", "port": 7777 }`, with `address`, `region` and `compatibility` if you need them |
| `{ "type": "waiting", "address", "port" }` | Wait for a game |
| `{ "type": "error", "code", "message" }` | Your `ready` was refused |
| `{ "type": "game", "gameId", "serverKey", "reportUrl", "maxMinutes" }` | Report `running` as above, with that `serverKey` and the address from `waiting`. Check players and report the end the same way |
| `{ "type": "game_over", "gameId" }` | Somebody ended the game |
| `{ "type": "ping" }` | Answer with `{ "type": "pong" }` |

Send `ready` again when the server can take the next game. Connect again if you get nothing for 45 seconds.

| Close code | |
| --- | --- |
| `4001` | The key is wrong or was replaced |
| `4002` | Another server uses this address and port |
| `4029` | Too many servers use this key |
| Any other | Connect again |

## Next

* [Start a server for each game](my-own-servers.md): the function that gets `serverKey` and `reportUrl`.
* [Always-on servers](always-on-servers.md): the key and how games are given out.
