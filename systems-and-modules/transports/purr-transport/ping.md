---
description: Show a player's ping, jitter and packet loss in PurrNet Lion, or measure the ping before they join a room.
---

# Show the ping

Show players how good their connection is during a match, or measure it before they join a room.

## During the match

Add a **Statistics Manager** component to the scene with your Network Manager. To show its own overlay, choose a corner in **Placement**. For your own UI, read its values:

```csharp
using PurrNet;
using TMPro;
using UnityEngine;

public class PingLabel : MonoBehaviour
{
    [SerializeField] private StatisticsManager _statistics;
    [SerializeField] private TMP_Text _label;

    private void Update()
    {
        // False while disconnected, and until the first measurements
        _label.text = _statistics.hasPingEstimate
            ? $"{_statistics.ping} ms"
            : "-";
    }
}
```

It also has `jitter` in milliseconds and `packetLoss` in percent. `hasPingEstimate` needs PurrNet 1.23 or newer. This works with every transport.

## Before joining

`Ping()` on [PurrTransport](../purr-transport.md) estimates the ping before the player connects, for example in a room menu. If the room is open, it joins it for a moment. Otherwise it measures the region you selected. It needs PurrNet 1.23 or newer.

```csharp
var result = await _transport.Ping();

if (result.success)
    Debug.Log($"{result.latencyMs} ms");
else
    Debug.LogWarning(result.error);
```

## Good to know

* **Wait for `Ping()` to finish before you start the client**, and set the start flags to **None** so it doesn't start by itself.
* **Don't use `Ping()` during the match.** It fails while the client is connected. Use the Statistics Manager.
* **It's an estimate.** It may measure only the way to the relay, not the rest of the way to the host.
* **`roundTripTimeMs` can be -1**, for example in WebGL builds, which can't measure it. `latencyMs` then holds the time it took to connect, which is usually higher than the real ping.

## Next

* [Let players pick a region](regions.md): host close to your players
* [Simulating latency](../simulating-latency.md): play with a bad ping on purpose
