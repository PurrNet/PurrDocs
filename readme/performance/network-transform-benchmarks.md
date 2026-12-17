# Network Transform benchmarks

PurrNet averaged 493.4 KiB/s for vertical movement and 1,887.8 KiB/s for combined position and rotation updates.

The [December 12, 2026 run](https://github.com/PurrNet/unity-netcode-benchmark/actions/runs/48948869003) used Unity 6000.5.4f1 with a dedicated server, 100 connections, 100 objects and a 20 Hz tick rate.

* **MoveY** moves each object up and down along the Y axis.
* **MoveWander** changes each object’s position and rotation as it steers around the scene.

## Server bandwidth

| Library | MoveY | MoveWander |
| --- | ---: | ---: |
| PurrNet 1.26.2-beta.11 | 493.4 KiB/s | 1,887.8 KiB/s |
| FishNet 4.7.3 | 1,250.8 KiB/s | 2,861.8 KiB/s |
| Mirror 96.0.1 | 2,493.0 KiB/s | 5,108.3 KiB/s |
| Netcode for GameObjects 2.13.2 (overloaded) | 3,746.6 KiB/s | 6,867.5 KiB/s |
| Photon Fusion 2.1.2 Stable 2279 | 2,853.1 KiB/s | 3,818.1 KiB/s |

The server sent data to all clients for 10 seconds per test. Bandwidth includes protocol overhead and retransmissions. Netcode for GameObjects fell below the 60 fps target, so its row shows a saturated server.

## Raw results

Choose **100 connections at 20 Hz** and **MoveY** or **MoveWander** in the per-test view. The state replication category also includes SyncVars, so its average differs from these movement tests.

See the [raw measurements](https://github.com/PurrNet/unity-netcode-benchmark/blob/2b0eb0d39e6ebba8799b26dc1e9c5235b6434cfd/docs/latest.json), [test setup](https://github.com/PurrNet/unity-netcode-benchmark/blob/2b0eb0d39e6ebba8799b26dc1e9c5235b6434cfd/README.md) and [live benchmark report](https://purrnet.github.io/unity-netcode-benchmark/).
