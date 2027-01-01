---
description: Let players press one button and get a match, with casual or ranked queues from PurrNet Services in PurrLobby.
icon: people-arrows
---

# Matchmaking queues

The **Matchmake** button searches a queue you create on your PurrNet dashboard and puts the players in a match. A queue is casual, to get into a game quickly, or competitive, with a rating for each player. It needs PurrLobby 1.2.0 and PurrServices 1.3.0 or newer.

You don't need a queue for a simple game. With the default matchmaker, the button joins any open lobby, or creates one.

## Set up a casual queue

1. On your [dashboard](https://purrnet.dev/dashboard), open your project's **Matchmaking** page and press **Create queue**. Choose **Casual**, a **Queue ID**, and the number of teams and players.
2. Assign `Orchestrator.ServiceCasual` from `Assets/PurrLobby/Providers/PurrNet/Preset/Matchmaking` to your **LobbyManager**.
3. Open the asset in its **Matchmaking Provider** slot and set **Queue Id** to yours.
4. Open the asset in its **Game Allocator** slot and set **Game Scene** to yours.

Press play in two editors and press **Matchmake** in both. When the match is full, one player hosts it over the relay and the others join.

## Set up a ranked queue

Do the same with a **Competitive** queue and `Orchestrator.ServiceRanked`. These things are different:

| | What to do |
| --- | --- |
| Sign-in | Players need a Steam account, or a username and password. The preset uses Steam, so [set up Steam sign-in](../../services/backend/sign-in/steam.md). |
| Ready check | The search screen shows **Accept** and **Decline**. You don't have to do anything. |
| Where it runs | The preset expects a [dedicated server](../../services/backend/game-hosts.md). If the queue's **Hosting** is **Player host (relay)**, set **Transport** on the game allocator to **Relay**. |
| Result | Your server [reports who won](../../services/backend/matchmaking/ratings.md), or no rating changes. |

{% version range=">=2.0.0-beta.8" %}
## Know the teams

`onTeamAssigned` tells the server and every client which team a player is on, right after they join:

```csharp
private void Start()
{
    if (GameSession.instance)
        GameSession.instance.onTeamAssigned += OnTeam;
}

private void OnTeam(PlayerID player, int team)
{
    Debug.Log($"{player} is on team {team}"); // 0, 1, 2...
}
```

Later, ask with `GameSession.instance.TryGetTeam(player, out var team)`. Players from a lobby have no team.
{% endversion %}

## Search from your own button

Add buttons for more queues, or for a party, by opening the search screen yourself:

```csharp
[SerializeField] private ViewStack _stack;
[SerializeField] private GameOrchestrator _orchestrator;

public void SearchRankedDuos()
{
    var request = new MatchmakingRequest
    {
        queueId = "ranked-duos",
        partySize = 2
    };
    _stack.Push<MatchmakingView>().Setup(_orchestrator, request);
}
```

With a `partySize` over 1, the screen shows a ticket and an invite code. Friends search with these as `partyTicketId` and `partyInviteCode`, and the search starts when the party is full.

## Good to know

* **Regions** are measured for you when a player hosts. Only for your own servers in your own regions, add a **Latency Probe** for each region to the matchmaker.
* **The presets are missing?** Create them with **Tools → PurrNet → PurrLobby → Create Service Matchmaking Presets**.
* **Lobbies still work.** The rest of the menu uses the same orchestrator, and lobby games start as before.

## Next

* [Queue settings](../../services/backend/matchmaking/queue-settings.md): smaller matches, skill, regions and waiting times.
* [Game Hosts](../../services/backend/game-hosts.md): start a dedicated server for each match.
* [Matchmaking](../../services/backend/matchmaking.md): search from code, without PurrLobby's screens.
