---
icon: flag-checkered
---

# Getting started

Here we'll add host migration to an existing scene. You'll need a scene with a PurrNet `NetworkManager` already set up. If you don't have that yet, start with the [Minimal Setup](../../getting-started/getting-started.md).

## 1. Add the orchestrator

Add the **Host Migration Orchestrator** component (**PurrNet → Host Migration → Host Migration Orchestrator**) to the same GameObject as your `NetworkManager`. If you put it somewhere else, assign the **Network Manager** field yourself.

You can also set it up from code with a single call:

```csharp
HostMigrationOrchestrator.EnsureConfigured(networkManager);
```

This adds the orchestrator if it's missing and picks a transport adapter for you.

## 2. Check the settings

The defaults work for most games, so you can usually leave everything as is.

| Setting | Default | What it does |
| --- | --- | --- |
| **Strategy** | Empty | Decides who becomes the new host. When empty, the connected client with the lowest player ID is picked. See [Custom strategy](events-and-state.md#custom-strategy). |
| **Transport Adapter** | Empty | Prepares the transport so players can reach the new host. PurrTransport, UDP and Steam (peer-to-peer) are handled automatically, so you only need this for other transports. See [Transport adapters](transport-adapters.md). |
| **Migrate Automatically On Disconnect** | On | Clients start a migration on their own when they lose the host. |
| **Ignore Client Requested Disconnects** | On | Leaving on purpose (for example calling `StopClient`) doesn't start a migration. |
| **Migration Delay Seconds** | 0.25 | How long to wait after losing the host before migrating. |
| **Migration Timeout Seconds** | 30 | How long one migration attempt may take. This is also how long the new host waits for old players to come back. |
| **Host Handoff Timeout Seconds** | 2 | How long a [graceful handoff](graceful-handoff.md) waits for every player to be ready. |
| **Handoff Compatibility Id** | Empty | Optional version string. Players with a different value refuse a graceful handoff. See [Compatibility](graceful-handoff.md#compatibility). |

## 3. Network rules

A couple of settings in your [Network Rules](../../systems-and-modules/network-manager/network-rules.md) under **Host Migration Rules** decide how the new host behaves:

* **Migrate As Host**: the new host also starts its client, so they keep playing as a host instead of becoming a server only. You'll want this on for most games.
* **Share Player Cookies With Peers**: the host shares the reconnect cookies with the other players, so the new host recognizes returning players and they keep their `PlayerID`. Without it, everyone reconnects as a new player.

Also make sure the **Cookie Scope** on your `NetworkManager` is set to `LiveWithProcess` or `StorePersistently`. Every player reconnects during a migration, so with `LiveWithConnection` they'd all come back with a new `PlayerID`. The orchestrator logs a warning when this is the case.

## 4. Try it!

You'll need a host and at least two clients to see everything: one client gets promoted and the other transfers to it. You can use Multiplayer Play Mode or builds for this (see [Test with friends](../../guides/test-with-friends/)).

The easiest way to test is to close the host. The clients notice they lost the host, one becomes the new host, and the other reconnects to it.

While in play mode, the orchestrator inspector also has two buttons:

* **Begin Host Handoff (Host)**: press this on the host to [hand the session over](graceful-handoff.md) to another player.
* **Simulate Lost Host (Client)**: press this on a client to act as if the host was lost. Don't press it on the host.

## 5. Let your game know

Migration takes a moment, so you'll usually want to show something to the player while it happens, and handle the case where it fails. Here's a simple example:

```csharp
using PurrNet.HostMigration;
using UnityEngine;

public class HostMigrationUI : MonoBehaviour
{
    [SerializeField] private HostMigrationOrchestrator _orchestrator;
    [SerializeField] private GameObject _reconnectingPanel;

    private void OnEnable()
    {
        _orchestrator.planSelected += OnPlanSelected;
        _orchestrator.migrationCompleted += OnMigrationCompleted;
        _orchestrator.migrationFailed += OnMigrationFailed;
    }

    private void OnDisable()
    {
        _orchestrator.planSelected -= OnPlanSelected;
        _orchestrator.migrationCompleted -= OnMigrationCompleted;
        _orchestrator.migrationFailed -= OnMigrationFailed;
    }

    private void OnPlanSelected(HostMigrationPlan plan)
    {
        _reconnectingPanel.SetActive(true);
        Debug.Log(plan.shouldPromote ? "We are the new host" : $"Moving to {plan.promotedPlayer}");
    }

    private void OnMigrationCompleted(HostMigrationPlan plan)
    {
        _reconnectingPanel.SetActive(false);
    }

    private void OnMigrationFailed(string reason)
    {
        _reconnectingPanel.SetActive(false);
        Debug.LogWarning($"Host migration failed: {reason}");
        // Send the player back to the main menu
    }
}
```

All the events are listed on the [Events & state](events-and-state.md) page.

## What's next?

Take a look at [Graceful handoff](graceful-handoff.md) to let a host leave without ending the game, or [Transport adapters](transport-adapters.md) if you're not using PurrTransport, UDP or Steam.
