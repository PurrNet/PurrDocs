# 🏎️ Performance

PurrNet averaged 1,246.9 KiB/s for RPC broadcasts and 1,887.8 KiB/s for position and rotation updates in separate Unity server tests.

The [December 12, 2026 run](https://github.com/PurrNet/unity-netcode-benchmark/actions/runs/48948869003) used Unity 6000.5.4f1 with a dedicated server, 100 connections, 100 objects and a 20 Hz tick rate.

## Server bandwidth

| Test | Workload | Outgoing bandwidth |
| --- | --- | ---: |
| [RPC broadcasts](performance.md) | One float per object per tick | 1,246.9 KiB/s |
| [Network Transform](network-transform-benchmarks.md) | Objects moving and rotating on wandering paths | 1,887.8 KiB/s |

Each result measures total server traffic to all clients over a 10-second window. Both tests used PurrNet 1.26.2-beta.11. Your game’s traffic will depend on how often objects change and which clients receive updates.

[Open the live benchmark report](https://purrnet.github.io/unity-netcode-benchmark/) to compare tick rates, bandwidth, CPU time and memory allocation. The [run summary](https://github.com/PurrNet/unity-netcode-benchmark/blob/2b0eb0d39e6ebba8799b26dc1e9c5235b6434cfd/docs/latest.md) includes the library versions and results for each workload category.
