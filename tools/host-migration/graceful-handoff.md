---
icon: handshake
---

# Graceful handoff

When the host wants to leave but the game should keep going, it can hand the session over to another player before it goes. Unlike a lost host, the old host is still around while this happens, so if anything goes wrong it simply stays the host.

## Starting a handoff

Call `TryBeginHostHandoff()` on the current host, for example from your "Leave game" button:

```csharp
if (!_orchestrator.TryBeginHostHandoff())
{
    // No handoff possible, so just leave and end the session
    networkManager.StopServer();
}
```

It returns `false` when a handoff can't start, for example when there is nobody to hand over to or the new host is still waiting for players from an earlier migration. `BeginHostHandoff()` does the same without returning anything, which is handy for UI events.

By default the new host is picked by your [strategy](events-and-state.md#custom-strategy), leaving out the current host. You can also pick a player yourself:

```csharp
_orchestrator.TryBeginHostHandoff(player);
```

Use `isOutgoingHostHandoff` to check if this host is currently in the middle of handing off.

## Who can become the new host

Only players that are fully in the game can take over. They have to be authenticated and have finished loading every scene they're in, both the public scenes and any private scenes they were added to. This is checked again right before the handoff goes through, and a custom strategy can't skip it.

You can run the same check yourself, for example to grey out players in a "Make host" menu:

```csharp
if (!_orchestrator.TryGetHostHandoffCandidateReadiness(player, out var failure))
    Debug.Log($"{player} can't become host: {failure}");
```

This only tells you the player is connected and has loaded in. Whether they're ready from your game's point of view is up to you.

## How it works

A handoff goes through a few steps:

1. **Prepare**: the host picks the new host and tells everyone a handoff is coming.
2. **Ready**: every player answers that they're ready. The host waits up to **Host Handoff Timeout Seconds** for this.
3. **Authorize**: if the transport needs it, the host gets a one-time authorization and sends it only to the new host.
4. **Commit**: the host tells everyone to go ahead and stops its own client and server.

After that, the new host promotes and everyone else transfers to them, just like with a lost host.

If anything fails before the commit, like a player not answering in time, the new host leaving, or the transport refusing, the handoff is aborted. The host stays the host, nothing changes for the players, and `migrationAborted` is raised on the clients that were ready.

After the commit there's no going back. The old host raises `migrationCompleted` once it has fully stopped. If the old host disappears between the ready and commit steps, the clients fall back to a normal lost host migration.

## Compatibility

When a host hands over, everyone needs to be running something compatible. The handoff always checks that the players use the same version of the handoff protocol. On top of that you can set **Handoff Compatibility Id** on the orchestrator (or `handoffCompatibilityId` from code) to anything that describes your build, like your game version or a content hash. Players with a different value refuse the handoff before they say they're ready, so it gets aborted and the host stays.

Leave it empty if you don't need this check.
