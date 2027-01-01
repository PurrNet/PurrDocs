---
description: Every setting of a matchmaking queue, from team sizes, regions and skill to waiting times, and how to retire a queue.
---

# Queue settings

You find these on the dashboard, on your project's **Matchmaking** page. If the page says that matchmaking isn't enabled, follow its link to turn it on for the project.

## Every queue

| Setting | |
| --- | --- |
| **Queue name** | What players see. You can change it at any time |
| **Queue ID** | What the game searches with. It can't be changed or used for another queue later |
| **Teams** | How many teams a casual match has. 1 is co-op, and 8 teams of 1 is a free-for-all |
| **Players per team** | A party has to fit on one team |
| **Hosting** | **Player host (relay)** needs the project's relay. **Dedicated server** needs a server for each match, from [Game Hosts](../game-hosts.md) or [your own backend](your-own-servers.md) |
| **Regions (optional)** | For dedicated servers. Leave it empty to match players in the relay's regions, or list up to 8 of your own |
| **Accept new searches** | Turn it off to pause the queue |

With a list of your own regions, `queue.usesRelayRegions` is false. The game then measures its latency to your servers itself and sends it with the ticket.

## Casual queues

Turn on **Start with fewer players after a wait** to start matches that aren't full. The wait counts from the player who has waited the longest, and is 20 seconds by default. You choose the fewest teams and players per team that make a match.

## Competitive queues

| Setting | |
| --- | --- |
| **Season** | A new season ID gives every player the starting rating again |
| **Skill matching** | **Strict** for close games, **Fast** for short waits, **Balanced** in between, or **Custom** |
| **Let a party face solo players** | Off, a duo only plays against another duo |

## Advanced

| Setting | Default |
| --- | --- |
| **Preferred latency** and **Latency ceiling** | A casual search accepts 250 ms at first and up to 400 ms after a wait. A competitive one accepts 150 ms |
| **Maximum queue time** | 600 seconds, then the search ends |
| **Heartbeat timeout** | 120 seconds, for a searching player or a host who stopped answering |
| **Ready check** | 30 seconds to accept a competitive match |
| **Host start timeout** or **Allocation timeout** | 60 seconds to start the match. A server that PurrNet starts gets 3 minutes |
| **Longest match** | 7,200 seconds |

## Change a queue

While players are searching, you can only change the name and **Accept new searches**. For anything else, turn **Accept new searches** off, save, and wait until nobody is waiting.

## Retire a queue

Press **Archive queue**. Its history and ratings stay, and you can restore it. Choose another queue there to send players to it who still have a build with the old ID. Without one, their search is refused.

## Next

* [Matchmaking](../matchmaking.md): search a queue from the game.
* [Results & ratings](ratings.md): how ratings change.
