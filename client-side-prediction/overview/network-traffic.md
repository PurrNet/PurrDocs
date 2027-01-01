---
description: >-
  What PurrDiction sends each tick, what happens to lost packets, and how to
  measure and lower the bandwidth.
---

# What PurrDiction sends

Clients send input. The server sends the state that changed. You rarely need to think about either, but this page helps when you want to lower the bandwidth.

## From the client: input

Each tick, the client uploads its newest input together with the last few ticks before it. When a packet is lost, the next one fills the gap, so nothing has to be sent again.

* The upload covers 5 ticks at 30 ticks per second and 7 at 60. This doesn't grow with latency.
* An input that is the same as the tick before costs about one bit. A held key or an idle player is nearly free.

Keep `INPUT` small, and leave out fields that change every tick without a reason. When one field changes, the whole input is sent, in each of the 5 to 7 uploads that cover its tick. For a value between -1 and 1, such as a stick, use `NormalizedFloat`. It takes at most 15 bits instead of 32.

## From the server: state

The server sends each client one ordered, reliable stream of updates. An update holds only what changed since the one before, plus the inputs of the other players, which clients need to replay.

A client gets the complete state when it joins, or when it can't use an update. In that case it asks the server for the complete state by itself.

## Send fewer updates

**Server Update Rate** on the Prediction Manager sets how many updates per second the server sends. The default is 0, which means one per tick. With a lower number, clients simulate the ticks in between with the inputs that come with the next update. This saves bandwidth, and corrections arrive a little later.

[Predicted Visibility](../predicted-visibility.md) saves more in a big world: a player then gets only the objects they can see.

## Measure it

Open **Tools > PurrDiction > Analysis > Profiler** and press Play. Select a tick to see how many bits each script's state and input took, on this side of the connection.

From code, the Prediction Manager counts what your client uploads:

| Property | What it counts |
| --- | --- |
| `inputSendsTotal` | Uploads sent |
| `inputBytesSentTotal` | Bytes in those uploads |
| `inputTicksSentTotal` | Ticks of input in those uploads |
| `inputRedundancyTickCount` | How many ticks one upload covers |
| `inputHistorySystems` | Predicted scripts that have input |

## Next

* [Input handling](../input-handling.md): read input and keep it small.
* [Disposable collections](../disposable-collections.md): lists in your state.
* [Simulating latency](../../systems-and-modules/transports/simulating-latency.md): test with a real connection's delay and loss.
