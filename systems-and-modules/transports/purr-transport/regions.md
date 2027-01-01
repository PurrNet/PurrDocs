---
description: Measure PurrRelay's regions and let the host pick one in a dropdown, with PurrTransport in PurrNet Lion.
---

# Let players pick a region

On **Auto**, [PurrTransport](../purr-transport.md) hosts in the closest region by itself. Use this page if you want the host to see the regions and choose one. It needs PurrNet 1.24 or newer.

## Show the regions in a dropdown

Set both start flags on the Network Manager to **None** first, so the room doesn't open before the player has chosen. `MeasureRelayServersAsync` measures every region, and `SetServer` picks one:

```csharp
using System;
using System.Collections.Generic;
using PurrNet;
using PurrNet.Transports;
using TMPro;
using UnityEngine;

public class RegionPicker : MonoBehaviour
{
    [SerializeField] private NetworkManager _manager;
    [SerializeField] private PurrTransport _transport;
    [SerializeField] private TMP_Dropdown _dropdown;

    private readonly List<RelayServer> _servers = new();

    private async void Start()
    {
        // The first entry is Auto: an empty server
        _servers.Add(default);
        _dropdown.ClearOptions();
        _dropdown.AddOptions(new List<string> { "Auto" });
        _dropdown.SetValueWithoutNotify(0);

        try
        {
            var regions = await PurrTransportUtils
                .MeasureRelayServersAsync(_transport.masterServer);

            // The menu was closed while measuring
            if (!this)
                return;

            // Leave out regions that didn't answer, closest first
            regions.RemoveAll(r => r.error != null);
            regions.Sort((a, b) =>
                a.milliseconds.CompareTo(b.milliseconds));

            var labels = new List<string>();
            foreach (var r in regions)
            {
                _servers.Add(r.server);
                labels.Add($"{r.server.region} ({r.milliseconds:0} ms)");
            }
            _dropdown.AddOptions(labels);
        }
        catch (Exception e)
        {
            Debug.LogWarning($"Could not list the regions: {e.Message}");
        }
    }

    // Call this from your Host button
    public void Host()
    {
        _transport.SetServer(_servers[_dropdown.value]);
        _manager.StartHost();
    }
}
```

## Good to know

* **Only the host picks.** Players who join use the room's region.
* **Call `SetServer` before you host.** It doesn't move a room that is already open.
* **The times are for comparing regions.** They aren't the ping players will have in the match.
* **Auto remembers its choice** until the game is closed. To use the fastest region of a new measurement, pick the first one below Auto.

## Next

* [Show the ping](ping.md): how good the connection is during the match
* [Finding a match](../../../services/backend/matchmaking.md): matchmaking uses the same measurements
