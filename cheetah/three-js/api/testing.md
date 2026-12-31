---
description: "API reference of Cheetah for the web. Pause a match, go back in time, and log."
---

# Testing and debugging

To learn how to use this, read [Test your game](../../testing/README.md) or [Record, replay and go back in time](../../testing/time-travel.md).

## HotReloadDetail

`interface HotReloadDetail`

Payload of the `purr:reload` custom event dispatched during Vite live hot reload.

| Property | What it is |
|---|---|
| `module?: string` | The address of the game module that was built again. |
| `game?: Game` | The new build of the game. |
| `typesHash?: string` | Identifies the new build. |
| `revision?: number` | Counts the builds since the dev server started. |

## TimeTravelOptions

`interface TimeTravelOptions`

Time travel options for [`Simulation.load`](session.md#simulation).

| Property | What it is |
|---|---|
| `keepSeconds?: number` | Seconds of recent ticks to keep for scrubbing and recording. 0 turns it off. |

## TravelInfo

`interface TravelInfo`

State of time travel and replay (`sim.travel`).

| Property | What it is |
|---|---|
| `state: "off" \| "none" \| "live" \| "paused" \| "replay"` | `"off"`, `"none"`, `"live"`, `"paused"` or `"replay"`. |
| `first: number` | First tick that can be shown. |
| `kept: number` | Oldest tick still kept in full. |
| `last: number` | Latest simulated tick. |
| `shown: number` | The tick on screen. |
| `tickRate: number` | Ticks a second. |
| `paused: boolean` | Whether the match is paused, with a kept tick on screen. |
| `replaying: boolean` | Whether a recording is on screen, not a match. |
| `playing: boolean` | Whether the recording goes on by itself. |
| `checked: number` | Replayed ticks checked against the recording. |
| `differs: number` | The first replayed tick this build gives another result for than the recording has, 0 for none. |
| `unreadable: number` | The first tick of the recording this build couldn't replay, 0 for none. |
| `otherBuild: number` | Which build made the recording. 0: this one. 1: another, with the same fields. 2: another, with other fields, so its hashes no longer apply. |
| `background: boolean` | Whether the match goes on behind what's shown, since others play in it. |
| `followed: number` | 0 for a match this machine runs alone. Else it's followed: 1 for another machine's or a Consensus room's, 2 for a sharded one, 3 for another machine's that can still be recorded here. |
| `hash: string` | Hash of the world at `shown`, in hex. Set when paused, replaying or after a check. |
| `expected: string` | The hash the recording has for the tick at `differs`, in hex. |
| `got: string` | The hash this build got there, in hex. |
| `why: string` | Why the match can't be paused now, or "". |
| `refused: string` | Why the last recording wasn't replayed, or "". |
| `fieldsReset: number` | For a recording of another build: how many fields changed type, and start at their defaults. |
| `entitiesDropped: number` | For a recording of another build: how many entities this one has no place for. |
| `tasksDropped: number` | For a recording of another build: how many waiting tasks were dropped, as their code changed. |
