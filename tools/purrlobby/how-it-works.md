---
description: What PurrLobby does from signing in to the match and back to the menu, and where your code can step in.
icon: diagram-project
---

# How it works

You don't need this page to use PurrLobby. Read it when you replace a part of it, or want to know why something happens.

| Part | What it does |
| --- | --- |
| **Orchestrator** | An asset with the four [providers](providers.md) of your backend. |
| **LobbyManager** | In the menu scene. Signs the player in and opens the screens. |
| **GameSession** | In the game scene. Brings everyone back to the menu. |

## The menu opens

1. The session provider signs the player in. It can open its own screen for that.
2. The lobby, matchmaking and game allocator providers start.
3. The main menu opens.

If a friend accepts an invite in the Steam overlay, the `LobbyManager` leaves the current lobby and joins the new one.

## The match starts

When all players are ready, the lobby counts down from 3. Then:

| Lobby owner | Everyone else |
| --- | --- |
| `AllocateGame` returns how to connect. | |
| Writes that to the lobby's data. | Reads it. |
| `LoadGame` loads the game scene. | `LoadGame` loads the game scene. |
| `Connect` starts the host. | `Connect` starts a client. |

These are the methods of the game allocator. If one fails, the player sees the error and is back in the lobby, not ready.

`Connect` uses the `NetworkManager` of the game scene and adds the transport to it. The start flags of that `NetworkManager` are ignored until two frames after the scene has loaded, so they can't start a second session.

## The match ends

The `GameSession` returns to the menu scene when the player leaves, the server ends the match, or the connection is lost and can't be restored. It also leaves the lobby.

## What the orchestrator remembers

`GameOrchestrator.active` is the asset the menu started with, and both scenes can read it:

| Field | What it is |
| --- | --- |
| `activeLobby` | The lobby the player is in, or null. |
| `lastExitReason` | Why the player left the last match. |
| `menuScene` | The scene to return to. |

## Next

* [In the game scene](in-game.md): pausing, leaving and reconnecting.
* [Custom providers](custom-providers.md): replace a part with your own.
