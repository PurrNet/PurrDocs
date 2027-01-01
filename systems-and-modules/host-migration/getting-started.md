---
description: Add host migration to a PurrNet Lion game, test it, and show players what is happening.
icon: flag-checkered
---

# Getting started

You need a scene with a working [Network Manager](../../getting-started/getting-started.md) and the [Host Migration package](README.md#install-it).

## 1. Add the component

Add a **Host Migration Orchestrator** to the object with your Network Manager (**Add Component > PurrNet > Host Migration > Host Migration Orchestrator**).

From then on, players who lose the host start a migration by themselves.

## 2. Set the network rules

In your [Network Rules](../network-manager/network-rules.md), under **Host Migration Rules**, turn on both:

* **Migrate As Host**: the new host also keeps playing. When it's off, it becomes a server without a player.
* **Share Player Cookies With Peers**: the new host recognizes returning players, so they keep their `PlayerID`. When it's off, everyone comes back as a new player.

On the Network Manager, leave **Cookie Scope** on **Live With Process**, or use **Store Persistently**. With **Live With Connection**, players also come back with a new `PlayerID`.

## 3. Try it

Start a host and two clients, for example with Multiplayer Play Mode ([how to](../../guides/test-with-friends/README.md)). Then close the host. One client becomes the new host, and the other reconnects to it.

You can also stay in Play mode and use the two buttons on the orchestrator:

* **Simulate Lost Host (Client)**: press it on a client. It acts as if the host was lost.
* **Begin Host Handoff (Host)**: press it on the host. It [hands the game over](graceful-handoff.md) to another player.

## 4. Tell your players

A migration takes a moment. Show a message while it runs, and leave to the menu if it fails:

```csharp
using PurrNet.HostMigration;
using UnityEngine;

public class HostMigrationUI : MonoBehaviour
{
    [SerializeField] private HostMigrationOrchestrator _orchestrator;
    [SerializeField] private GameObject _reconnectingPanel;

    private void OnEnable() => _orchestrator.migrationFailed += OnFailed;
    private void OnDisable() => _orchestrator.migrationFailed -= OnFailed;

    private void Update()
    {
        _reconnectingPanel.SetActive(_orchestrator.isMigrating);
    }

    private void OnFailed(string reason)
    {
        Debug.LogWarning($"Host migration failed: {reason}");
        // Send the player back to the main menu
    }
}
```

## Settings

The defaults work for most games.

| Setting | Default | What it does |
| --- | --- | --- |
| Network Manager | The one on this object | Set it if the orchestrator is on another object. |
| Strategy | Empty | Who becomes the new host. Empty picks the lowest player ID, usually whoever joined first. See [Choose the new host](choose-the-new-host.md). |
| Transport Adapter | Empty | How players find the new host. Empty works for Purr Transport, UDP and Steam. See [Transports](transport-adapters.md). |
| Migrate Automatically On Disconnect | On | Players start a migration when they lose the host. When it's off, call `BeginMigration()`. |
| Ignore Client Requested Disconnects | On | A player who leaves, for example with `StopClient()`, doesn't start a migration. |
| Migration Delay Seconds | 0.25 | How long to wait after losing the host. |
| Migration Timeout Seconds | 30 | How long a migration may take. The new host also waits this long for the others to return. |
| Committed Recovery Timeout Seconds | 60 | How long players keep trying after a [handoff](graceful-handoff.md) went through. 0 never gives up. |
| Host Handoff Timeout Seconds | 2 | How long a handoff waits for all players to be ready. |
| Handoff Compatibility Id | Empty | Players with another value refuse a handoff. See [Players with another version](graceful-handoff.md#players-with-another-version). |
| Allow Hosting | On | Whether this player may become the host. New in version 1.1, which is in preview. |

To add it from code, call `HostMigrationOrchestrator.EnsureConfigured(networkManager)`.

## Next

* [Hand over the host](graceful-handoff.md): let the host leave without anyone losing the game.
* [Events and state](events-and-state.md): everything your game can react to.
* [Choose the new host](choose-the-new-host.md): decide who takes over.
