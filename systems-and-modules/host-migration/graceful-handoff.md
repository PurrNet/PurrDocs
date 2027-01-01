---
description: Let the host of a PurrNet Lion game leave by handing the game over to another player first.
icon: handshake
---

# Hand over the host

A host who wants to leave can hand the game to another player first. This is smoother than a lost host: everyone is ready before the host stops. If something goes wrong, the host stays the host.

## Hand it over

Call `TryBeginHostHandoff()` on the host, for example from your "Leave game" button:

```csharp
public void LeaveGame()
{
    // Nobody can take over, so end the game
    if (!_orchestrator.TryBeginHostHandoff())
        _networkManager.StopServer();
}
```

When it returns `true`, the handoff has started. The host stops by itself once the others are ready, and `migrationCompleted` runs on it when it has stopped. Load your menu then.

For a button in the Inspector, use `BeginHostHandoff()`, which returns nothing.

## Pick the player

Without a player, your [strategy](choose-the-new-host.md) picks one. To pick yourself:

```csharp
_orchestrator.TryBeginHostHandoff(player);
```

Only a player who has loaded all their scenes can take over. To check this first, for example to grey out names in a list:

```csharp
var ready = _orchestrator.TryGetHostHandoffCandidateReadiness(
    player, out var reason);

if (!ready)
    Debug.Log($"{player} can't become the host: {reason}");
```

## When it doesn't work

The host asks every player whether they're ready, and waits up to **Host Handoff Timeout Seconds** for the answers. If someone doesn't answer, or the new host leaves, nothing changes and the host goes on. `migrationFailed` then runs on the host, and `migrationAborted` on the players who were ready. If your code opens the menu on `migrationFailed`, don't do that while `networkManager.isServer` is `true`.

Once everyone is ready, there is no way back. The host stops, and the players move to the new one.

A handoff can't start while the host is still waiting for players from an earlier migration. See [Players who haven't returned](events-and-state.md#players-who-havent-returned).

## Players with another version

If players can have different versions of your game, set **Handoff Compatibility Id** on the orchestrator to your version number, or `handoffCompatibilityId` from code. A player with another value refuses the handoff, and the host stays.

## Next

* [Choose the new host](choose-the-new-host.md): decide who takes over when you don't pick a player.
* [Transports](transport-adapters.md): what a handoff needs from your transport.
