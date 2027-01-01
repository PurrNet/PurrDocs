---
description: Server bandwidth of RPC broadcasts in PurrNet Lion, FishNet, Mirror, Netcode for GameObjects and Photon Fusion.
---

# RPC benchmarks

In this test, PurrNet Lion sent 2,000 RPC broadcasts per second with 1,246.9 KiB/s of server traffic.

The [December 12, 2026 run](https://github.com/PurrNet/unity-netcode-benchmark/actions/runs/48948869003) used Unity 6000.5.4f1 with a dedicated server, 100 connections, 100 objects and a 20 Hz tick rate. Every tick, each object sent one float to all 100 clients.

## Server bandwidth

| Library | SendRPC |
| --- | ---: |
| PurrNet 1.26.2-beta.11 | 1,246.9 KiB/s |
| FishNet 4.7.3 | 1,445.7 KiB/s |
| Mirror 96.0.1 | 3,054.3 KiB/s |
| Netcode for GameObjects 2.13.2 (overloaded) | 3,064.1 KiB/s |
| Photon Fusion 2.1.2 Stable 2279 | 3,883.6 KiB/s |

Each test ran for 10 seconds. Bandwidth includes protocol overhead and retransmissions. Netcode for GameObjects fell below the 60 fps target, so its row shows a saturated server.

## Raw results

Choose **100 connections at 20 Hz** and **SendRPC** in the per-test view. The messaging category also includes client inputs, so its average differs from this broadcast test.

See the [raw measurements](https://github.com/PurrNet/unity-netcode-benchmark/blob/2b0eb0d39e6ebba8799b26dc1e9c5235b6434cfd/docs/latest.json), [test setup](https://github.com/PurrNet/unity-netcode-benchmark/blob/2b0eb0d39e6ebba8799b26dc1e9c5235b6434cfd/README.md) and [live benchmark report](https://purrnet.github.io/unity-netcode-benchmark/).
