---
description: "API reference of Cheetah for Godot C#. Pause a match, go back in time, and log."
---

# Testing and debugging

To learn how to use this, read [Test your game](../../testing/README.md) or [Record, replay and go back in time](../../testing/time-travel.md).

## Debug

`static class Debug`

Logging and assertions. They don't affect the match.

| Method | What it does |
|---|---|
| `void Log(object message)` | Writes to the Output panel, in the match and in plain C#. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `void Assert(bool condition, string message = "")` | Reports an error with `message` if `condition` is false. The match goes on. |
{% endversion %}

## TravelInfo

`struct TravelInfo`

The state of time travel and replay ([`Session.Travel`](session.md#session)).

| Property | What it is |
|---|---|
| `int State` | 0: nothing is recorded. 1: there is no match to pause. 2: the match runs. 3: it's paused. 4: a recording is shown. |
| `int First` | The first tick you can show. |
| `int Kept` | The first tick that shows right away. Earlier ones are played again from the start, which takes longer. |
| `int Last` | The last tick you can show: the latest of the match, or the last of the recording. |
| `int Shown` | The tick shown now. |
| `int TickRate` | Ticks per second. |
| `bool Paused` | Whether the match is paused. |
| `bool Replaying` | Whether a recording is shown instead of the match. |
| `bool Playing` | Whether the recording shown is playing. |
| `int Checked` | In a recording: how many ticks were played again and compared with it. |
| `int Differs` | In a recording: the first tick that came out differently here, or 0. |
| `int Unreadable` | In a recording: the first tick this build can't play again, or 0. |
| `int OtherBuild` | 0 if the recording is from this build. 1 if its code was different, and 2 if its data was too, so ticks aren't compared. |
| `bool Background` | Whether the match goes on behind what's shown, because players on other machines are in it. |
| `int Followed` | 0 when this machine can record the match and go back in it. Otherwise it can only show earlier ticks. |
| `string Hash` | A number for the whole tick shown. Two machines with the same one have the same match. |
| `string Expected` | The recording's hash at the tick in `Differs`. |
| `string Got` | This build's hash at the tick in `Differs`. |
| `string Why` | Why the match can't be paused now, or "". |
| `string Refused` | Why the last recording given to `Replay` can't be shown, or "". |
| `int FieldsReset` | In a recording with other data: how many fields start at their defaults, because their type changed. |
| `int EntitiesDropped` | In a recording with other data: how many entities this build has no place for. |
| `int TasksDropped` | In a recording with other data: how many waiting tasks are gone, because their code changed. |
