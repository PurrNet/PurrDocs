---
description: How large a lobby and its metadata can be, how often a player can call it, and what each lobby error means.
---

# Lobby limits & errors

## Sizes

| | Limit |
| --- | --- |
| Players in a lobby | Up to **256**. Your project's dashboard shows its own maximum |
| Lobbies in a project | No limit under fair use, unless your project has its own |
| Lobby metadata | **10** keys |
| Player metadata | **5** keys per player |
| A metadata key and value | **64** and **256** characters |
| Lobby name | **64** characters. A longer one is cut |
| Chat | **512** bytes per message, the last **50** are kept |
| One query | **10** text and number filters, **3** near-value sorts, **50** results |
| A player without a connection or poll | Removed after **30 seconds** |
| A lobby without activity | Ends after **30 minutes** |

## Requests per minute

Each player has these budgets. What arrives over the connection is free.

| Calls | Per minute |
| --- | --- |
| Create, join, leave, kick, open or close, destroy, metadata | **60** together |
| `ListAsync` | **60** |
| `SendChatAsync` | **60** |
| `PollAsync` | **120** |

## Errors

A failed call has `success` false and the reason in `error`:

| `error` | HTTP status | What to do |
| --- | --- | --- |
| "Lobby not found" | 404 | It ended, or it belongs to another scope or game version |
| "Invalid join code" | 404 | No lobby has this code |
| "No lobbies available" | 404 | Quick join found nothing. Create a lobby |
| "Lobby is full" | 409 | Show the list again |
| "Lobby is not accepting players" | 409 | The host closed it |
| "Already in lobby", "Not in lobby" | 409 | The player joined or left before this call |
| "Player not in lobby" | 404 | The player you kick already left |
| "Only the host can …" | 403 | Hide the button for other players |
| "Invalid or missing player token" | 403 | Set `PurrServices.activePlayerToken` to the token of this lobby |
| The player isn't signed in | 401 | [Sign in](../sign-in/README.md) again |
| Something is over a size limit | 400 | The text names the field and the limit |
| Too many requests | 429 | Over the HTTP API, wait as long as `Retry-After` says |
| The project has its most lobbies | 403 | `lobby_limit_reached` over the HTTP API |
| Service unavailable | 503 | Try again |

[Limits & errors](../limits-and-errors.md) has those of every other service.
