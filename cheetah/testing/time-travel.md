---
description: Record a Cheetah match, show an earlier tick, replay a recording while checking every tick comes out the same, and continue from the past.
---

# Recording, replaying and going back in time

On the machine that runs the match, Cheetah can record every tick. With that recording you can pause the match, step
it one tick at a time, show the world as it was at an earlier tick, and continue playing from there. You can also
replay a recording while Cheetah checks that each tick comes out the same: the world after each replayed tick must
have the same hash it had when it was played.

In a test, that gives you two things. A replay check proves your match is deterministic from start to finish. And
showing a tick lets you read the world's hash at an exact tick, which is how two machines are compared in
[Testing with two machines](two-machines.md).

{% hint style="info" %}
Time travel controls only this machine. A guest inspecting an earlier tick can fall behind while the host keeps
playing. To pause gameplay for everyone, use the [match's time scale](../simulated-code/time-scale.md) instead.
{% endhint %}

## In the editor

{% tabs %}
{% tab title="Unity" %}
The editor's window for it is **Tools > PurrNet Cheetah > Time Travel**. A test does the same through `PurrRunner`.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The debugger's **Time Travel** tab pauses the match, steps it, drags it back and goes on from an earlier tick, and
saves or opens a recording. Its **Cheetah** tab shows where each tick's time goes, at your script's lines. A test does
the same from code.
{% endtab %}
{% tab title="Three.js" %}
A test does it through `sim`, the `Simulation` that `Simulation.load` returned.
{% endtab %}
{% tab title="Unreal" %}
Open **Tools > Cheetah Time Travel** (in the menu's **PurrNet** section) and press Play in a level with simulated Actors. The window shows the
tick the match is at, and a slider you drag to show an earlier one. Its buttons:

| Button | What it does |
|---|---|
| **Pause**, **Resume** | stops at the latest tick (other players keep playing), and goes on from it, or plays the recording |
| **Back**, **Step** | shows the previous tick; shows the next one, or runs one at the latest |
| **Continue From Here** | resumes the match from the tick shown and drops the later ones, for every player |
| **Save Recording...** | saves the match from its start as a `.purrrec` file (in the project's `Saved` folder unless you choose another) |
| **Open Recording...** | replays a `.purrrec` file and checks that this build gives the same results |
| **Back to the Match** | closes the recording and returns to the paused match |

**Keep** sets how many seconds of the match are kept to go back through, from 0 (time travel off) to 120. It is also
**Editor Preferences > Plugins > PurrNet Cheetah > Time Travel > Keep Seconds**, 10 to start with, and is your own
setting, not the project's.

While the match plays, a value you change in a simulated Actor's **Details**, or a move with the viewport's handles,
is changed in the match too.

From C++, the same calls are on the game instance's `UPurrMatch` subsystem.
{% endtab %}
{% endtabs %}

## A replay test

This test plays for a while, takes the recording, and notes the world's hash after the last tick. Then it replays the
recording, shows that same tick again, and checks that no tick came out differently and that the hash matches.

{% tabs %}
{% tab title="Unity" %}
{% code title="ReplayTests.cs" %}
```csharp
using System.Collections;
using NUnit.Framework;
using PurrNet.Cheetah.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.TestTools;

public class ReplayTests
{
    PurrRunner runner;

    [UnitySetUp]
    public IEnumerator Open()
    {
        yield return SceneManager.LoadSceneAsync("Arena");
        runner = Object.FindAnyObjectByType<PurrRunner>();
        if (runner == null) runner = new GameObject("Purr").AddComponent<PurrRunner>();
    }

    [UnityTearDown]
    public IEnumerator Close()
    {
        Object.Destroy(runner.gameObject);
        yield return null;
    }

    [UnityTest]
    public IEnumerator TheMatchReplaysTheSame()
    {
        yield return new WaitForSeconds(2);                  // play something

        Assert.IsTrue(runner.Pause(), runner.travel.why);
        byte[] recording = runner.Recording();               // the match from its start, null with nothing recorded
        uint last = runner.travel.last;
        Assert.IsTrue(runner.ShowTick(last));
        ulong played = runner.travel.hash;                   // the world after the last tick

        Assert.IsTrue(runner.Replay(recording), runner.travel.refused);
        yield return null;
        Assert.IsTrue(runner.ShowTick(last), $"Replay stopped at {runner.travel.checkedTo}, unreadable {runner.travel.unreadable}");
        yield return null;
        Assert.AreEqual(0u, runner.travel.differs, "the first tick that came out otherwise");
        Assert.AreEqual(0u, runner.travel.unreadable, "the first tick this build couldn't replay");
        Assert.AreEqual(runner.travel.last, runner.travel.checkedTo);
        Assert.AreEqual(played, runner.travel.hash);

        runner.EndReplay();                                  // back to the match, paused where it was
        runner.Resume();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
```gdscript
Purr.set_time_travel(10.0)                   # once the match runs: keep the last ten seconds, which pausing needs
# ... play something ...
if not Purr.pause():
	get_tree().quit(1)
	return
var recording := Purr.recording()            # the match from its start
var last: int = Purr.travel().last
if not Purr.show_tick(last):
	get_tree().quit(1)
	return
var played: String = Purr.travel().hash      # the world after the last tick

if not Purr.replay(recording):
	get_tree().quit(1)
	return
if not Purr.show_tick(last):
	get_tree().quit(1)
	return
await get_tree().process_frame
var travel := Purr.travel()
assert(travel.other_build == 0 and travel.checked == last)
assert(travel.differs == 0)                  # the first tick that came out otherwise, 0 for none
assert(travel.unreadable == 0)               # the first tick this build couldn't replay, 0 for none
assert(travel.hash == played)

Purr.end_replay()                            # back to the match, paused where it was
Purr.resume()
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
Session.SetTimeTravel(10f);                  // once the match runs: keep the last ten seconds, which pausing needs
// ... play something ...
if (!Session.Pause()) throw new System.InvalidOperationException("Session.Pause() failed");
byte[] recording = Session.Recording();      // the match from its start
int last = Session.Travel().Last;
if (!Session.ShowTick(last)) throw new System.InvalidOperationException("Session.ShowTick(last) failed");
string played = Session.Travel().Hash;       // the world after the last tick

if (!Session.Replay(recording)) throw new System.InvalidOperationException("Session.Replay(recording) failed");
if (!Session.ShowTick(last)) throw new System.InvalidOperationException("Session.ShowTick(last) failed");
// ... a frame later ...
var travel = Session.Travel();
if (travel.OtherBuild != 0 || travel.Checked != last || travel.Differs != 0 || travel.Unreadable != 0 || travel.Hash != played)
    throw new System.InvalidOperationException($"Replay differs at or before tick {last}");

Session.EndReplay();                         // back to the match, paused where it was
Session.Resume();
```
{% endtab %}
{% tab title="Three.js" %}
```ts
sim.setTimeTravel(10);                       // keep the last ten seconds (or `timeTravel` in Simulation.load)
// ... play something ...
sim.pause();
const recording = sim.recording()!;          // the match from its start, null with nothing recorded
if (!sim.showTick(sim.travel.last)) throw new Error("Cannot select the last tick");
sim.frame();
const played = sim.travel.hash;              // the world after the last tick
if (played === "0000000000000000") throw new Error("No snapshot hash available");

sim.replay(recording);
sim.showTick(sim.travel.last);               // every tick up to it is made again and checked
sim.frame();
const travel = sim.travel;
// travel.differs: the first tick that came out otherwise, 0 for none
// travel.unreadable: the first tick this build couldn't replay, 0 for none
// travel.hash === played

sim.endReplay();                             // back to the match, paused where it was
sim.resume();
```
{% endtab %}
{% tab title="Unreal" %}
Unreal has no call that gives the recording as bytes or the world's hash at a tick, so a replay test goes through a
file and reads what the replay found:

```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->KeepTicks(10);                        // keep the last ten seconds, which pausing needs (Play in the editor does it for you)
// ... play something ...
Match->SetPaused(true);
const FString File = FPaths::ProjectSavedDir() / TEXT("match.purrrec");
Match->SaveRecording(File);                  // the match from its start
const int32 Last = Match->GetTravel().Last;

FString Why;
if (!Match->Replay(File, Why)) { /* Why says what's wrong */ }
Match->ShowTick(Last);                       // every tick up to it is made again and checked
// ... a frame later ...
const FPurrTravel Travel = Match->GetTravel();
// Travel.Differs: the first tick that came out otherwise, 0 for none
// Travel.Unreadable: the first tick this build couldn't replay, 0 for none

Match->EndReplay();                          // back to the match, paused where it was
Match->SetPaused(false);
```

Each call but `KeepTicks` and `EndReplay` returns `false` when it can't be done.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
### In a Godot test script

In a native `SceneTree` test of either a GDScript or a C# game, call `Session.set_time_travel(60.0)` after startup.
This forwards to `set_time_travel` on the same runner you get from `root.get_node("Purr")`. Play several ticks, then
call `_check(await replay_matches(), "replayed the same match")` before the final exit check. This helper checks a solo
recording against the same build:

```gdscript
func replay_matches() -> bool:
	if not Session.pause():
		return false
	var last: int = Session.travel().last
	var bytes := Session.recording()
	if bytes.is_empty() or not Session.show_tick(last):
		Session.resume()
		return false
	await process_frame
	var played: String = Session.travel().hash
	if not Session.replay(bytes):
		Session.resume()
		return false
	var selected := Session.show_tick(last)
	await process_frame
	var result := Session.travel()
	Session.end_replay()
	Session.resume()
	return (selected and result.replaying and result.other_build == 0 and result.first < last
		and result.checked == last and result.differs == 0 and result.unreadable == 0
		and result.hash == played and played != "0000000000000000")
```
{% endtab %}
{% endtabs %}

## What is kept, and the calls

{% tabs %}
{% tab title="Unity" %}
What is kept is set on the runner:

- **`timeTravel`**: `PurrTimeTravel.Editor` (what a new runner has), `EditorAndPlayers` (built players too, so a
  tester's recording comes with a bug report) or `Off`.
- **`keepSeconds`** (10): how many seconds of the latest ticks show at once. Earlier ones are made again from the
  recording's start, which takes longer.
- **`KeepTicks()`** applies the two after you change them while the match runs. A match that wasn't recorded is
  recorded from then on.

| Call | What it does |
|---|---|
| `Pause()`, `Resume()` | stops the match at its latest tick, and lets it go on. While a recording shows: stops and plays it |
| `Step()` | one tick on |
| `ShowTick(tick)` | shows the world after `tick` ticks, from `Travel.first` to `Travel.last` |
| `ContinueFromHere()` | the match goes on from the tick shown, and the ticks after it are gone |
| `Recording()`, `SaveRecording(path)` | the match's recording as bytes, or written to a `.purrrec` file |
| `Replay(bytes)`, `ReplayFile(path)` | shows a recording from its first tick, paused; the match waits |
| `EndReplay()` | back to the match, paused where it was |

Each call except `Recording()` and `EndReplay()` returns `false` when it can't be done. `travel.why` says why the match
can't pause, and `travel.refused` why the last recording wasn't taken.

`runner.travel` (a `PurrTravel`) says where it is, as of the last call or frame:

| Field | What it is |
|---|---|
| `state` | `Off` (nothing is kept), `None` (no match it can pause), `Live`, `Paused` or `Replay` |
| `first`, `last`, `shown` | the first and last tick that show, and the one shown |
| `kept` | the first tick that shows at once |
| `hash` | the hash of the selected snapshot |
| `checkedTo` | replaying: how many ticks were made again and checked |
| `differs` | ...the first tick whose world wasn't the recording's, 0 for none. `expected` and `got` are its two hashes |
| `unreadable` | ...the first tick this build couldn't replay, 0 for none |
| `otherBuild` | the recording is from a build with other simulation code (1) or other data (2, whose ticks aren't checked) |
{% endtab %}
{% tab title="Godot" %}
`Purr.set_time_travel(seconds)` sets how many seconds of the latest ticks are kept, 0 for none. Call it once the match
runs, as pausing needs it.

| Call | What it does |
|---|---|
| `Purr.pause()`, `Purr.resume()` | pauses and resumes solo play or replay. With other machines connected, freezes this machine's view while the match continues |
| `Purr.step()` | one tick on |
| `Purr.show_tick(tick)` | shows the world after `tick` ticks |
| `Purr.continue_from_here()` | the host resumes the match for everyone from the selected tick and discards later ticks |
| `Purr.recording()`, `Purr.save_recording(path)` | the match's recording as bytes, or written to a `.purrrec` file |
| `Purr.replay(bytes)` | shows a recording from its first tick, paused; the match waits |
| `Purr.end_replay()` | back to the match, paused where it was |

Each call except `recording()` and `end_replay()` returns `false` when it can't be done.

For a shared gameplay pause, set `Match.time_scale = 0` in simulation. Ticks and commands keep running, so an undo
command can restore a move from the match's history while paused.
{% endtab %}
{% tab title="Godot C#" %}
`Session.SetTimeTravel(seconds)` sets how many seconds of the latest ticks are kept, 0 for none. Call it once the match
runs, as pausing needs it.

| Call | What it does |
|---|---|
| `Session.Pause()`, `Session.Resume()` | stops the match at its latest tick, and lets it go on. While a recording shows: stops and plays it |
| `Session.Step()` | one tick on |
| `Session.ShowTick(tick)` | shows the world after `tick` ticks |
| `Session.ContinueFromHere()` | the match goes on from the tick shown, and the ticks after it are gone |
| `Session.Recording()`, `Session.SaveRecording(path)` | the match's recording as bytes, or written to a `.purrrec` file |
| `Session.Replay(bytes)` | shows a recording from its first tick, paused; the match waits |
| `Session.EndReplay()` | back to the match, paused where it was |

Each call except `Recording()` and `EndReplay()` returns `false` when it can't be done.

`Session.Travel()` (a `TravelInfo`) says where it is: `State`, `First`, `Kept`, `Last`, `Shown`, `Paused`,
`Replaying`, `Hash` (the selected snapshot), and while replaying `Checked`, `Differs` (with `Expected` and `Got`),
`Unreadable` and `OtherBuild`. `Why` says why the match can't pause, and `Refused` why the last recording wasn't taken.

In a GDScript test, the same calls are on GDScript's `Session` with GDScript names (see
[Pressing keys and reading the match](pressing-keys.md)).
{% endtab %}
{% tab title="Three.js" %}
| Call | What it does |
|---|---|
| `sim.setTimeTravel(seconds)` | how many seconds of the latest ticks are kept, 0 for none |
| `sim.pause()`, `sim.resume()` | stops the match at its latest tick, and lets it go on. While a recording shows: stops and plays it |
| `sim.step()` | one tick on |
| `sim.showTick(tick)` | selects the world after `tick` ticks for the next frame |
| `sim.continueFromHere()` | the match goes on from the tick shown, and the ticks after it are gone |
| `sim.recording()` | the match's recording (`.purrrec`) as bytes, `null` with nothing recorded |
| `sim.replay(bytes)` | shows a recording from its first tick, paused; the match waits |
| `sim.endReplay()` | back to the match, paused where it was |

`Simulation.load` also takes `timeTravel: { keepSeconds: 10 }` as an option, to keep ticks from the first one.

Each call that returns a `boolean` returns `false` when it can't be done. `sim.travel` says where it is: `state`
(`"off"`, `"none"`, `"live"`, `"paused"` or `"replay"`), `first`, `kept`, `last`, `shown`, `hash` (the selected
snapshot), and while replaying `checked`, `differs` (with `expected` and `got`), `unreadable` and `otherBuild`. `why`
says why the match can't pause, and `refused` why the last recording wasn't taken.

After `sim.showTick(tick)` succeeds, you can read `sim.travel.shown` and `sim.travel.hash` immediately. But fields on
objects returned by `sim.entities(...)` still describe the previous frame. Keep the match paused and let the page run
its next `sim.frame()` before checking those fields. If your test drives the frame loop itself, call `sim.frame()`
once. In a browser test, waiting only for `sim.travel.shown === tick` can return before the page displays the selected
state.
{% endtab %}
{% tab title="Unreal" %}
| Call on `UPurrMatch` | What it does |
|---|---|
| `KeepTicks(Seconds)` | keeps the last `Seconds` of ticks to show again, and records the match. 0 for none |
| `SetPaused(true)`, `SetPaused(false)` | stops at the latest tick (others in the match play on), and goes on from it |
| `StepTick()` | one tick on |
| `ShowTick(Tick)` | shows the world after `Tick` ticks |
| `ContinueFromHere()` | the match goes on from the tick shown, for every player |
| `SaveRecording(File)` | writes the match from its start to a `.purrrec` file |
| `Replay(File, Why)` | shows a recording; `Why` says why it can't |
| `EndReplay()` | back to the match |

`GetTravel()` (an `FPurrTravel`) says where it is: `State` (`Off`, `None`, `Live`, `Paused` or `Replay`), `First`,
`Kept`, `Last`, `Shown`, `TickRate`, `bPlaying`, `bBackground`, and while replaying `Differs` (with `Expected` and
`Got`), `Unreadable` and `OtherBuild` (1: the recording's simulation code was other; 2: its data too, so nothing is
checked). `Why` says why the match can't pause, and `Refused` why the last recording wasn't taken. These are C++ calls;
they have no Blueprint nodes.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
In a native GDScript test, `root.get_node("Purr").travel()` returns this dictionary. The Godot web export currently
returns an empty dictionary.

| `Purr.travel()` keys | Meaning |
|---|---|
| `state` | 0 off, 1 no match available to pause, 2 live, 3 paused, 4 showing a recording. |
| `first`, `kept`, `last`, `shown` | First available tick, earliest tick ready immediately, latest tick, and selected tick. Earlier ticks back to `first` can be reconstructed. |
| `tick_rate`, `hash` | Ticks per second and the selected world's 16-digit hexadecimal hash. Live play returns zeroes. Pause and select a tick first. |
| `paused`, `replaying`, `playing` | Whether the display is paused, a recording is loaded, and the recording is advancing, respectively. A paused replay has both `paused` and `replaying` set. |
| `background` | The live match continues behind the selected tick. |
| `followed` | For a live match, 0 local host, 1 guest with hidden state, 2 sharded, 3 guest with the full world. Only 0 can continue from an earlier tick. Both 0 and 3 can save recordings. |
| `why`, `refused` | Why pausing is unavailable and why the last recording failed to open. Empty when there is no problem. |
| `checked`, `differs`, `unreadable` | Replay checked through this tick, first mismatch, and first tick that could not be replayed. The last two are zero if none. |
| `expected`, `got` | Recorded and replayed hashes at the first mismatch. |
| `other_build` | 0 same simulation, 1 changed simulation with the same layout, 2 changed data layout. Only 2 skips hash verification and leaves `checked` at `first`. |
| `fields_reset`, `entities_dropped`, `tasks_dropped` | With a changed layout, counts of fields reset to defaults, entities omitted and waiting tasks discarded during conversion. |
{% endtab %}
{% endtabs %}

## Comparing hashes across machines

A world's hash is a quick way to check that two machines agree, but only under the right conditions:

- Compare hashes only for **the same verified tick of the same full world**.
- With visibility filtering (see [Hiding state from players](../multiplayer/hiding-state.md)), the server holds
  private state and each player can have a different world. Compare the public fields that should agree instead, and
  check separately that private data stays hidden.
- **A zero live hash is not evidence of agreement.** Pause and select a tick kept by both machines before reading the
  hash.

[Testing with two machines](two-machines.md) shows full examples.

## Continue from an earlier tick

Continuing cuts off the later history and resumes play from the selected world.

The server keeps counting the ticks it has already processed, so the verified tick can be ahead of the latest tick in
the history, even in a solo test. Use the history's own range when selecting a snapshot.

When the host continues from an earlier tick, guests receive the replacement world and start a new history there. If
both machines see the whole world, compare hashes at the same history tick after the jump, once both machines have
confirmed it.

### Testing it on one machine

To test this without exporting a recording, start a solo match with history enabled from the start, and use a section
with no player input or commands:

1. Pause at history tick 295. Show tick 270, wait for that snapshot and save its nonzero hash.
2. Show tick 175, wait for it to appear, and continue from there. Check that the old future is gone.
3. When the history reaches 295 again, pause and compare the hash at 270. With identical inputs and no intervening
   edits it should match. The server can now report verified tick 415, because it also processed the 120 discarded
   ticks.

### Testing it with two machines

For a two-peer race test, have the host cut back to before the finish. Wait for the connected guest to show the
unfinished race before finishing again. Check that each peer shows one trophy, even if its verified handler has run
twice. Rejoin from a fresh client and check the trophy in the match's state, without waiting for a past event. If the
players have different visibility, compare the public result and check each player's private fields separately.

## Pausing with other machines in the match

With players on other machines in the match, pausing stops only what this machine shows. The match goes on behind it,
and resuming shows its latest tick.

{% tabs %}
{% tab title="Unity" %}
While it does, `background` is 1.
{% endtab %}
{% tab title="Godot / Three.js" %}
While it does, `background` is true.
{% endtab %}
{% tab title="Godot C#" %}
While it does, `Background` is true.
{% endtab %}
{% tab title="Unreal" %}
While it does, `bBackground` is true, and the window says the match keeps running for the others.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Counting events while travelling

In a live match, network rollback won't repeat a confirmed event. Playing a recording deliberately delivers events again,
to both `[On<T>, Local]` and `[On<T>, Local, Verified]` handlers. If you hear a joint break live and then play through
it once, each handler can count two calls for the same break.

`ShowTick` can also deliver events when you revisit a tick. Holding the same tick on screen doesn't repeat them, and a
jump can skip the events between the two ticks. Neither `ShowTick` nor `ContinueFromHere` rewinds `[Local]` fields on a
Unity object. For a count that follows the world you see, increment a simulated field in the simulated event handler
and read it in `[View]`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Changing a script while playing

Save a simulated script while the game runs, and the running match goes on with the new code, keeping its state. A
field you just added can be read by plain scripts after the next Play.
{% endtab %}
{% endtabs %}

## Next

- [Testing with two machines](two-machines.md)
- [Saving and restoring the match](checkpoints.md)
