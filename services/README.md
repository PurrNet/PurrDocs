---
icon: cloud
description: PurrNet hosts relays, voice, lobbies, accounts, saves, leaderboards and cloud code for your game, free in development and production.
---

# PurrNet Services

PurrNet hosts the online parts of your game for you. PurrRelay, PurrVoice and PurrBackend are free in development and production, with no subscription and no usage fees.

You link your Unity project once, and all of them use the same project and the same signed-in player. Most of them work without PurrNet Lion too.

## What you can use

| I want to | Use |
| --- | --- |
| let players join a player's match without port forwarding | [PurrRelay](../systems-and-modules/transports/purr-transport.md) |
| let players talk to each other | [PurrVoice](../tools/purrvoice-voice-chat/README.md), over your Lion connection |
| let players make a room, invite friends or find opponents | [Lobbies](backend/lobbies.md) and [Matchmaking](backend/matchmaking.md) |
| sign players in and keep their saves, stats, items and friends | [Backend](backend/README.md) |
| run code that players can't cheat | [Cloud code](backend/cloud-code/README.md) |
| put a web build online and share a link to play it | [Web games](web-games.md) |
| let an AI assistant set all of this up | [AI assistants](ai-assistants.md) |

## Next

* [Install PurrServices](install-purrservices.md): add the package and link your project.
* [Getting started with the backend](backend/getting-started.md): sign a player in and save their progress.
* [Data sharing](data-sharing.md): what a project shares with PurrNet, and how to turn it off.
* [Free Stuff Fridays](https://purrnet.dev/free): the guide of each service we made free.
