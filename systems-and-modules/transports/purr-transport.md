# PurrRelay with PurrTransport

PurrRelay is free in development and production. Link your project for unlimited players and relay traffic.

With PurrTransport, players can host and join a game without port forwarding or running a relay server.

## Link your game

1. Add the `PurrTransport` component in Unity and assign it to your `NetworkManager`.
2. Exit Play Mode. If prompted, select **Install PurrServices & link**. Otherwise select **Link free project** or **Sign in & link free project**. To choose an existing project, open **Tools → PurrNet → PurrServices**.
3. Set a room name, start a host and connect a second player to the same room. Check your [project dashboard](https://purrnet.dev/dashboard) to see the relay traffic.

Before shipping, check the **Player Builds** profile in PurrServices. Link your project there for free production relay. The Unity Editor can use a separate project for Play Mode. An unlinked profile uses the shared test relay.

## Rooms and regions

One player hosts the match. Use a unique room name for each session in your project. If the host disconnects, the session ends unless you’ve configured host migration. The host can select **Auto (best region)** or choose a region when creating a room. Players joining an existing room use that room’s region. The [status page](https://purrnet.dev/status) has a map of every relay.

[Watch the PurrRelay setup walkthrough](https://purrnet.dev/free/relay).

## Pick a region at runtime

On **Auto**, PurrNet picks a nearby region for the host by itself. Use code when you want players to see the regions and choose one, for example in a dropdown. This needs PurrNet 1.24.0 or newer.

First stop the `NetworkManager` from connecting by itself. By default it starts a host as soon as you press Play in the Editor, and a client in player builds, so the room would open before anyone can choose. Set both **Start Server Flags** and **Start Client Flags** to **None**, and start from your menu instead: `StartHost()` to host, `StartClient()` to join. If you also make dedicated server builds, keep **Server Build** in **Start Server Flags**.

`PurrTransportUtils.MeasureRelayServersAsync` pings every region, and `SetServer` picks one:

```csharp
using System;
using System.Collections.Generic;
using PurrNet;
using PurrNet.Transports;
using TMPro;
using UnityEngine;

public class RegionPicker : MonoBehaviour
{
    [SerializeField] private NetworkManager _networkManager;
    [SerializeField] private PurrTransport _transport;
    [SerializeField] private TMP_Dropdown _dropdown;

    private readonly List<RelayServer> _servers = new();

    private async void Start()
    {
        // The first entry is Auto: an empty server lets PurrNet pick the region
        _servers.Add(default);
        _dropdown.ClearOptions();
        _dropdown.AddOptions(new List<string> { "Auto" });
        _dropdown.SetValueWithoutNotify(0); // with a placeholder, nothing is selected at first

        try
        {
            var regions = await PurrTransportUtils.MeasureRelayServersAsync(_transport.masterServer);
            if (!this) return; // the menu was closed while measuring

            regions.RemoveAll(r => r.error != null); // these didn't answer
            regions.Sort((a, b) => a.milliseconds.CompareTo(b.milliseconds)); // closest first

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
            Debug.LogWarning($"Could not list the relay regions: {e.Message}");
        }
    }

    // Call this from your Host button
    public void Host()
    {
        _transport.SetServer(_servers[_dropdown.value]);
        _networkManager.StartHost();
    }
}
```

* Call `SetServer` before you start the host. It doesn't move a room that is already open.
* Auto can reuse the region it found earlier in the same session instead of measuring again. To use the fastest region in the list, select the first one under Auto.
* Only the host needs it. Players who join use the room's region.
* The times are HTTP pings to each relay. Use them to compare regions, not as the ping players will have in the match.

If you use PurrNet's matchmaking, the same measurements tell it which regions a player can reach. See [Finding a match](../../services/backend/matchmaking.md#finding-a-match).

## Show the ping in game

Add a `StatisticsManager` component to the scene with your `NetworkManager`. While the client is connected, it keeps a smoothed ping to the server in milliseconds. Set its **Placement** to show the built-in overlay, or read the value for your own UI:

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
        // False until the first few samples are in, and while disconnected
        _label.text = _statistics.hasPingEstimate ? $"{_statistics.ping} ms" : "-";
    }
}
```

It also has `jitter` and `packetLoss`. `hasPingEstimate` needs PurrNet 1.23.0 or newer; before that, `ping` is 0 until it has been measured.

### Ping before connecting

`Ping()` on the transport (PurrNet 1.23.0 or newer) is a test to run **before** you connect. If the room is open, it joins it briefly through the relay. Otherwise it pings the relay of the selected region, or the closest one on **Auto**.

Treat the result as an estimate. It can cover only the link between this player and the relay, not the rest of the way to the host, and the match itself may use a direct connection instead.

```csharp
var result = await _transport.Ping();

if (result.success)
    Debug.Log($"{result.latencyMs} ms");
else
    Debug.LogWarning(result.error);
```

Wait for it to finish before you start the client. The `NetworkManager` must not connect by itself here either, so clear its start flags as in [Pick a region at runtime](#pick-a-region-at-runtime).

{% hint style="warning" %}
Don't use `Ping()` during a match. If the client is already connected to an open room, it normally fails: `success` is false, `roundTripTimeMs` is -1 and `error` says the client is already connected or connecting. If the room check fails, it pings the relay instead, which says nothing about the match. Use `StatisticsManager` instead.
{% endhint %}

`roundTripTimeMs` can also be -1 when the ping succeeds, because some links, such as WebGL builds, don't measure it. `latencyMs` then gives the time it took to connect, which is usually higher than the real ping.
