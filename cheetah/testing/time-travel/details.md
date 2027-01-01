---
description: Look up the calls that pause, rewind, record and replay a match, and what each value tells you.
---

# Every call and value of time travel

[Record, replay and go back in time](../time-travel.md) shows how to use these.

## Calls

{% tabs %}
{% tab title="Unity" %}
On `PurrRunner.current`:

| Call | What it does |
|---|---|
| `Pause()`, `Resume()` | Stops at the latest tick, and goes on. With a recording open, stops and plays it |
| `Step()` | One tick forward |
| `ShowTick(tick)` | Shows a tick, from `travel.first` to `travel.last` |
| `ContinueFromHere()` | The match goes on from the tick shown. The later ones are dropped, for every player |
| `Recording()`, `SaveRecording(path)` | The match from its start, as bytes or as a `.purrrec` file |
| `Replay(bytes)`, `ReplayFile(path)` | Opens a recording at its first tick, paused. The match waits |
| `EndReplay()` | Back to the match, paused where it was |
| `KeepTicks()` | Uses new values of `timeTravel` and `keepSeconds` in a match that already runs |

All but `Recording()` and `EndReplay()` return `false` if they can't. `Recording()` gives `null` if nothing was recorded.
{% endtab %}
{% tab title="Godot" %}
On `Purr`, or on `Session` in a test:

| Call | What it does |
|---|---|
| `set_time_travel(seconds)` | Keeps that many seconds. 0 keeps none |
| `pause()`, `resume()` | Stops at the latest tick, and goes on. With a recording open, stops and plays it |
| `step()` | One tick forward |
| `show_tick(tick)` | Shows a tick, from `travel().first` to `travel().last` |
| `continue_from_here()` | On the host: the match goes on from the tick shown. The later ones are dropped, for every player |
| `recording()`, `save_recording(path)` | The match from its start, as bytes or as a `.purrrec` file |
| `replay(bytes)` | Opens a recording at its first tick, paused. The match waits |
| `end_replay()` | Back to the match, paused where it was |

All but `recording()` and `end_replay()` return `false` if they can't.
{% endtab %}
{% tab title="Godot C#" %}
| Call | What it does |
|---|---|
| `Session.SetTimeTravel(seconds)` | Keeps that many seconds. 0 keeps none |
| `Session.Pause()`, `Session.Resume()` | Stops at the latest tick, and goes on. With a recording open, stops and plays it |
| `Session.Step()` | One tick forward |
| `Session.ShowTick(tick)` | Shows a tick, from `Travel().First` to `Travel().Last` |
| `Session.ContinueFromHere()` | The match goes on from the tick shown. The later ones are dropped, for every player |
| `Session.Recording()`, `Session.SaveRecording(path)` | The match from its start, as bytes or as a `.purrrec` file |
| `Session.Replay(bytes)` | Opens a recording at its first tick, paused. The match waits |
| `Session.EndReplay()` | Back to the match, paused where it was |

All but `Recording()` and `EndReplay()` return `false` if they can't. A GDScript test uses [the same calls with GDScript's names](../pressing-keys/details.md#test-a-c-game-from-gdscript).
{% endtab %}
{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `sim.setTimeTravel(seconds)` | Keeps that many seconds. 0 keeps none |
| `sim.pause()`, `sim.resume()` | Stops at the latest tick, and goes on. With a recording open, stops and plays it |
| `sim.step()` | One tick forward |
| `sim.showTick(tick)` | Shows a tick, from `sim.travel.first` to `sim.travel.last` |
| `sim.continueFromHere()` | The match goes on from the tick shown. The later ones are dropped, for every player |
| `sim.recording()` | The match from its start, as bytes. `null` if nothing was recorded |
| `sim.replay(bytes)` | Opens a recording at its first tick, paused. The match waits |
| `sim.endReplay()` | Back to the match, paused where it was |

The calls that return a `boolean` return `false` if they can't.

After `showTick`, `sim.travel` is right immediately, but your objects show the tick after the next `sim.frame()`.
{% endtab %}
{% tab title="Unreal" %}
On `UPurrMatch`, from C++ only:

| Call | What it does |
|---|---|
| `KeepTicks(Seconds)` | Keeps that many seconds. 0 keeps none |
| `SetPaused(true)`, `SetPaused(false)` | Stops at the latest tick, and goes on. With a recording open, stops and plays it |
| `StepTick()` | One tick forward |
| `ShowTick(Tick)` | Shows a tick, from `GetTravel().First` to `GetTravel().Last` |
| `ContinueFromHere()` | The match goes on from the tick shown. The later ones are dropped, for every player |
| `SaveRecording(File)` | Writes the match from its start to a `.purrrec` file |
| `Replay(File, Why)` | Opens a recording at its first tick, paused. The match waits. `Why` says why it can't |
| `EndReplay()` | Back to the match, paused where it was |

All but `KeepTicks` and `EndReplay` return `false` if they can't.
{% endtab %}
{% endtabs %}

## Values

{% tabs %}
{% tab title="Unity" %}
`runner.travel` has them, as of the last call or frame:

| Field | What it is |
|---|---|
| `state` | `Off` (nothing is kept), `None` (no match to pause), `Live`, `Paused` or `Replay` |
| `first`, `last`, `shown` | The first and the last tick you can show, and the one you see |
| `kept` | The first tick that shows without a wait |
| `hash` | A number made from the world you see. The same world has the same number |
| `background` | 1 while the match goes on for others behind your pause |
| `why`, `refused` | Why the match can't pause, and why the last recording didn't open |
| `checkedTo` | In a replay, the last tick that was checked |
| `differs` | The first tick that came out differently, or 0. `expected` and `got` are the two hashes |
| `unreadable` | The first tick that this build can't replay, or 0 |
| `otherBuild` | 1: the recording is from other simulated code. 2: from other fields too, so nothing is checked |
{% endtab %}
{% tab title="Godot / Godot C#" %}
In GDScript, `Purr.travel()` is a dictionary with these. In C#, `Session.Travel()` has the same names with a capital, such as `Differs`:

| Key | What it is |
|---|---|
| `state` | 0 nothing is kept, 1 no match to pause, 2 live, 3 paused, 4 a recording |
| `first`, `last`, `shown` | The first and the last tick you can show, and the one you see |
| `kept` | The first tick that shows without a wait |
| `hash` | A number made from the world you see. The same world has the same number |
| `paused`, `replaying` | Whether you're paused, and whether a recording is open |
| `background` | True while the match goes on for others behind your pause |
| `why`, `refused` | Why the match can't pause, and why the last recording didn't open |
| `checked` | In a replay, the last tick that was checked |
| `differs` | The first tick that came out differently, or 0. `expected` and `got` are the two hashes |
| `unreadable` | The first tick that this build can't replay, or 0 |
| `other_build` | 1: the recording is from other simulated code. 2: from other fields too, so nothing is checked |

Only in GDScript:

| Key | What it is |
|---|---|
| `tick_rate`, `playing` | Ticks each second, and whether the recording plays |
| `followed` | 0 on the host, 1 on a guest with hidden state, 2 in a world split between servers, 3 on any other guest. Only 0 can continue from an earlier tick, and only 0 and 3 can save |
| `fields_reset`, `entities_dropped`, `tasks_dropped` | What was lost from a recording with other fields |

In a web export, the dictionary is empty until the page has loaded the match.
{% endtab %}
{% tab title="Three.js" %}
`sim.travel` has them:

| Field | What it is |
|---|---|
| `state` | `"off"` (nothing is kept), `"none"` (no match to pause), `"live"`, `"paused"` or `"replay"` |
| `first`, `last`, `shown` | The first and the last tick you can show, and the one you see |
| `kept` | The first tick that shows without a wait |
| `hash` | A number made from the world you see. The same world has the same number |
| `background` | True while the match goes on for others behind your pause |
| `why`, `refused` | Why the match can't pause, and why the last recording didn't open |
| `checked` | In a replay, the last tick that was checked |
| `differs` | The first tick that came out differently, or 0. `expected` and `got` are the two hashes |
| `unreadable` | The first tick that this build can't replay, or 0 |
| `otherBuild` | 1: the recording is from other simulated code. 2: from other fields too, so nothing is checked |
{% endtab %}
{% tab title="Unreal" %}
`GetTravel()` has them:

| Field | What it is |
|---|---|
| `State` | `Off` (nothing is kept), `None` (no match to pause), `Live`, `Paused` or `Replay` |
| `First`, `Last`, `Shown` | The first and the last tick you can show, and the one you see |
| `Kept` | The first tick that shows without a wait |
| `TickRate`, `bPlaying` | Ticks each second, and whether the recording plays |
| `Hash` | A number made from the world you see. The same world has the same number |
| `bBackground` | True while the match goes on for others behind your pause |
| `Why`, `Refused` | Why the match can't pause, and why the last recording didn't open |
| `Checked` | In a replay, the last tick that was checked |
| `Differs` | The first tick that came out differently, or 0. `Expected` and `Got` are the two hashes |
| `Unreadable` | The first tick that this build can't replay, or 0 |
| `OtherBuild` | 1: the recording is from other simulated code. 2: from other fields too, so nothing is checked |
{% endtab %}
{% endtabs %}

## Good to know

* **The hash is 0 while the match runs.** Pause and show a tick to read it.
* **Continuing changes the match for everyone.** Guests get the earlier world, and keep new ticks from there. The server's count of ticks goes on, so choose ticks by `first` and `last`.
{% tabs %}
{% tab title="Unity" %}
* **Events run again in a replay.** Your [local handlers](../../simulated-code/events.md) get them a second time, and a jump can skip some. For a count that follows what you see, count in a simulated field.
* **`[Local]` fields don't go back.** They stay as they are when you show an earlier tick.
{% endtab %}
{% endtabs %}

## Next

* [Record, replay and go back in time](../time-travel.md): play a match again, tick by tick.
* [Check that both players have the same world](../two-machines/same-world.md): compare every value in one line.
