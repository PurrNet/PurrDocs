---
icon: chart-column
description: See what your game sends over the network, how much it is and which object sends it, in the Editor or from a build.
---

# Bandwidth Profiler

The Bandwidth Profiler shows every RPC and broadcast that your game sends and receives, with its size and its source. Open it when your game sends too much, or to find out what sends it.

## Record in the Editor

1. Open **Tools > PurrNet > Analysis > Bandwidth Profiler**.
2. Press Play.
3. Select a bar in the graph to see what was sent in that tick.

<figure><img src="../.gitbook/assets/image (36).png" alt="The Bandwidth Profiler with a traffic graph and the details of one tick"><figcaption></figcaption></figure>

Open an entry to see its parameters. Click its object to find it in the Hierarchy:

<figure><img src="../.gitbook/assets/image (39).png" alt="An RPC in the profiler that points to its object in the Hierarchy"><figcaption></figcaption></figure>

## Record a build

1. Choose **Tools > PurrNet > Features > Enable Runtime Profiling** before you build.
2. Add a **Bandwidth Profiler To File** component to an object in your first scene.
3. Play the build. It writes the file into the folder it runs in.
4. Click **Load File** in the profiler and choose that file.

<figure><img src="../.gitbook/assets/image (41).png" alt="The Bandwidth Profiler To File component"><figcaption></figcaption></figure>

Turn the feature off again before you ship. When the file reaches its maximum size, the oldest half is removed.

## Dropped messages

An unreliable message that is too large for one packet is split up. If a part doesn't arrive, the profiler lists the message under **Dropped Messages** with a reason:

| Reason | What happened |
|---|---|
| `Expired` | A part never arrived |
| `SequencedStale` | A newer message arrived first |
| `Evicted`, `BudgetExceeded` | Too many split messages arrived together |

Make that message smaller, or send it on a reliable channel. See [Large unreliable messages](network-manager/large-unreliable-messages.md).

## Next

* [More about RPCs](remote-procedure-call-rpc/details.md): compress an RPC, or send only what changed.
* [Delta packing](bitpacker-serialization/delta-packers.md): send differences in your own code.
* [Simulating latency](transports/simulating-latency.md): test with a bad connection.
