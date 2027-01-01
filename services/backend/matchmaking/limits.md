---
description: How large queues, matches and parties can be, and what each matchmaking error means.
---

# Matchmaking limits & errors

## Limits

| | Limit |
| --- | --- |
| Queues in a project | **32** in use and **96** archived |
| Players in a match | **16** |
| Teams in a competitive match | **2** teams of 1 to **8** |
| Searches | **1** ticket or match per player and scope |
| Players in one queue | **2,048**, searching or in a match |
| Queue ID | 1 to **64** lowercase letters, digits, `_` and `-` |
| Queue name | **80** characters |
| Your own regions of a queue | **8**, with names of up to 32 characters |
| Regions in one ticket | **16**, each from 0 to 10,000 ms |
| `requestId`, `resultId` | 8 to 80 letters, digits, `_` and `-` |
| A worker's name in a claim | 1 to 80 letters, digits, `_`, `.` and `-` |
| `serverAddress` | **256** characters without spaces |
| Claim | **20 seconds**, then renew it |
| Match history | **30 days** |

Matchmaking calls use the same [requests per minute](../lobbies/limits.md#requests-per-minute) as the player's lobby calls.

## Errors

Every call returns `success`, `statusCode` and a readable `error`. Most have no `errorCode`, so compare the `statusCode`:

| Status | `error` | What it means |
| --- | --- | --- |
| 400 | "Supply latency measurements for …" | The ticket has no `latencies`, or none for the queue's regions |
| 400 | "No region meets this queue latency limit" | The player is too far from every region |
| 400 | "Party has no common region …" | The party is too far apart |
| 400 | "Party must fit on one team" | `partySize` is larger than a team |
| 400 | "Party skill spread exceeds the queue limit" | The ratings in the party are too far apart |
| 401 | `missing_player_session`, `invalid_player_session` | [Sign in](../sign-in/README.md) again |
| 403 | "Competitive matchmaking requires …" | The player is signed in with a method that competitive queues don't take |
| 403 | "Matchmaking is not available for this project" | Turn it on for the project |
| 403 | "Only the elected player host can …" | The caller doesn't host this match |
| 403 | "A trusted project server must report this result" | A player tried to report a competitive result |
| 403 | "A project secret key is required" | The call is for servers |
| 404 | "Queue not found", "Ticket not found", "Match not found", "Invitation not found" | It doesn't exist in this scope |
| 409 | "A player already has an active ticket or match" | Cancel the old ticket first |
| 409 | "requestId was already used with a different request" | Use a new `requestId` for a new search |
| 409 | "Queue is paused", "Queue is archived" | It takes no searches at the moment |
| 409 | "Party is no longer accepting players" | The party is full or its search ended |
| 409 | "An active match must finish before requeueing" | The player is still in a competitive match |
| 409 | "Allocation claim expired" | Another worker can claim the match now. Stop your server |
| 409 | "A different result is already recorded" | The first result stays |
| 429 | "Cooldown after leaving a match: …" | The player declined or left a match. The text has the seconds to wait |
| 429 | "Queue capacity reached; retry later" | The queue is full |
| 429 | `rate_limited` | Wait for `retryAfterSeconds` |
| 503 | "Matchmaking is temporarily unavailable" | Send it again after a pause |

If `CreateTicketAsync` fails without an answer, send the same request with the same `requestId` again. You get the same ticket.

[Limits & errors](../limits-and-errors.md) has those of every other service.
