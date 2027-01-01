---
description: Add latency and packet loss to your PurrNet Lion game while you test, so it also plays well on a bad connection.
---

# Simulating latency

On your own PC, messages arrive instantly and none are lost. Add latency and packet loss while you test, to see your game the way online players will.

## Turn it on

The [UDP Transport](udp-transport.md) and the [Purr Transport](purr-transport.md) have a **Network Simulation** section in their inspector:

| Setting | What it does |
| --- | --- |
| **Simulate Latency** | Delays each message by a random time between **Min Latency** and **Max Latency**, in milliseconds. This happens in both directions, so 100 adds about 200 ms of ping. |
| **Simulate Packet Loss** | Loses packets at random, as often as **Packet Loss Chance** says, in percent. Reliable messages still arrive, but later. |
| **Include In Build** | Also works in development builds. Off: only in the editor. |

{% hint style="warning" %}
A release build always runs without the simulation, even with **Include In Build** on. Use a **Development Build**, or add the `SIMULATE_NETWORK` scripting define.
{% endhint %}

## Set it from code

For example, for automated tests:

```csharp
udpTransport.networkSimulation = new NetworkSimulation
{
    includeInBuild = true,
    simulateLatency = true,
    minLatency = 40,
    maxLatency = 80,
    simulatePacketLoss = true,
    packetLossChance = 5
};
```

## Good to know

* **Only Lion's traffic is slowed down.** To slow down everything your game sends, such as web requests, use a tool like [Clumsy](https://github.com/jagt/clumsy).

## Next

* [Show the ping](purr-transport/ping.md): check what the simulation does
* [PurrDiction](../../client-side-prediction/README.md): hide latency with client-side prediction
