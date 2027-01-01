---
description: The events and properties of host migration in PurrNet Lion, and when a migration starts or fails.
icon: list-check
---

# Events and state

Everything here is on the `HostMigrationOrchestrator`. For an example that shows a message to your players, see [Getting started](getting-started.md#4-tell-your-players).

## Events

| Event | When it runs |
| --- | --- |
| `planSelected` | The new host is chosen, and the transport is ready to reach it. |
| `beforePromote` | On the new host, right before it starts its server. |
| `beforeTransfer` | On the others, right before they reconnect. |
| `migrationCompleted` | It worked. The new host's server is running, or this player is connected again. After a [handoff](graceful-handoff.md), it also runs on the old host, once it has stopped. |
| `migrationHostReady` | On the new host, once its own player is back too. |
| `migrationFailed` | It didn't work. You get the reason as a `string`. |
| `migrationAborted` | The host called off a handoff. Nothing changes. |
| `migrationPlayerReady` | On the new host, a player has returned. |
| `migrationPlayerDeparted` | On the new host, a player is no longer waited for. |
| `migrationRosterCompleted` | On the new host, nobody is waited for any more. |

`planSelected` can run some seconds after the host was lost. To show a message right away, check `isMigrating`.

On the new host, `migrationCompleted` runs before its own player is back. For anything that uses `isHost` or `localPlayer`, such as host-only buttons, wait for `migrationHostReady`.

## The plan

The first five events give you a `HostMigrationPlan`:

| Property | What it is |
| --- | --- |
| `shouldPromote`, `shouldTransfer` | Whether this player becomes the host, or moves to it |
| `promotedPlayer` | The new host |
| `localPlayer` | This player |
| `expectedPlayers` | The players who should come along |
| `endpoint`, `target` | Where the new host is, if the [adapter](transport-adapters.md) says so |
| `reason` | Why this plan was chosen, for your logs |

## State

| Property | What it is |
| --- | --- |
| `isMigrating` | A migration is running |
| `isOutgoingHostHandoff` | This host is handing the game over |
| `currentHostPlayer` | The player who is the host |
| `currentHostTerm` | Goes up by one with each migration |
| `currentSessionId` | An ID for this game, the same for everyone in it |
| `lastPlan` | The last plan |

## Players who haven't returned

The new host waits up to **Migration Timeout Seconds** for the others. Until then you can see who is missing:

```csharp
foreach (var player in _orchestrator.pendingHostMigrationPlayers)
    Debug.Log($"Waiting for {player}");
```

If you know that a player won't come back, for example from your lobby, stop waiting for them:

```csharp
_orchestrator.ConfirmHostMigrationPlayerDeparture(player);
```

Bots don't reconnect, so nobody waits for them.

## When a migration starts

A player starts one when they lose the host, unless they left themselves or were kicked. To decide this in your code, turn off **Migrate Automatically On Disconnect** and call `BeginMigration()`.

It fails when:

* the connection was lost before the player had fully joined
* nobody else can be the host
* the transport can't reach the new host
* it takes longer than **Migration Timeout Seconds**

The player's world is then cleaned up, and `migrationFailed` runs.

## Next

* [Choose the new host](choose-the-new-host.md): decide who takes over.
* [Transports](transport-adapters.md): how players find the new host.
