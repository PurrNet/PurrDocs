---
description: Record a match, go back to an earlier moment, and check that a replay comes out the same.
---

# Record, replay and go back in time

You can pause a match, go back to an earlier moment and continue from there. You can also save a recording and replay it. While it replays, Cheetah checks that every tick comes out the same.

A *tick* is a fixed step of the match's time.

## Go back in time while you play

{% tabs %}
{% tab title="Unity" %}
Open **Tools > PurrNet Cheetah > Time Travel** and press Play.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Press Play and open the debugger's **Time Travel** tab. You can pause the match, step it, drag it back and continue from an earlier tick. You can also save or open a recording.

The **Cheetah** tab beside it shows where each tick's time goes, at your script's lines.
{% endtab %}
{% tab title="Three.js" %}
Call these on `sim`, the `Simulation` that `Simulation.load` returned:

1. `sim.setTimeTravel(10)` keeps the last ten seconds.
2. `sim.pause()` stops at the latest tick.
3. `sim.showTick(tick)` shows an earlier one.
4. `sim.continueFromHere()` plays on from the tick shown, or `sim.resume()` returns to the latest.
{% endtab %}
{% tab title="Unreal" %}
Open **Tools > Cheetah Time Travel** (in the menu's **PurrNet** section), and press Play in a level with simulated Actors. The window shows the match's tick, and a slider you drag to show an earlier one:

| Button | What it does |
|---|---|
| **Pause**, **Resume** | stops at the latest tick (other players keep playing), and goes on from it, or plays the recording |
| **Back**, **Step** | shows the previous tick; shows the next one, or runs one at the latest |
| **Continue From Here** | resumes the match from the tick shown and drops the later ones, for every player |
| **Save Recording...** | saves the match from its start as a `.purrrec` file (in the project's `Saved` folder unless you choose another) |
| **Open Recording...** | replays a `.purrrec` file and checks that this build gives the same results |
| **Back to the Match** | closes the recording and returns to the paused match |

**Keep** sets how many seconds you can go back, from 0 (time travel off) to 120. It starts at 10. It is also in **Editor Preferences > Plugins > PurrNet Cheetah > Time Travel > Keep Seconds**, and applies only to you, not to the project.

While the match plays, you can change a value in a simulated Actor's **Details**, or move it with the viewport's handles. The match changes too.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Pausing here stops only what this machine shows. If other players are connected, the match goes on behind it, and resuming shows its latest tick. To pause the game for everyone, use the [match's time scale](../simulated-code/time-scale.md).
{% endhint %}

## Test that a match replays the same

A replay test shows that your match gives the same result every time. The test plays for a while, saves the recording and notes the last tick's *hash*, a short number made from the whole world. Then it replays the recording and checks that every tick matches.

{% tabs %}
{% tab title="Unity" %}
{% code title="ReplayTests.cs" %}
```csharp
using System.Collections;
using NUnit.Framework;
using PurrNet.Cheetah;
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
        Session.Start();                                    // a match of this machine's own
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
From a node in the game:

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
The test saves the recording to a file, and reads what the replay found. `GetTravel().Hash` is the hash of the world shown:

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

Every call except `KeepTicks` and `EndReplay` returns `false` when it can't be done.
{% endtab %}
{% endtabs %}

If `differs` isn't 0, it is the first tick that came out differently. [Find a desync](desync-check.md) helps you find the field.

{% tabs %}
{% tab title="Godot / Godot C#" %}
### In a test script

This function does the same in a `SceneTree` test, for a GDScript or a C# game. It checks a solo recording against the same build:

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

1. After startup, call `Session.set_time_travel(60.0)`. It sets time travel on the runner you get from `root.get_node("Purr")`.
2. Play several ticks.
3. Before the final exit check, call `_check(await replay_matches(), "replayed the same match")`.
{% endtab %}
{% endtabs %}

## Choose how much to keep

{% tabs %}
{% tab title="Unity" %}
Set these on the runner. If the match is already running, call `KeepTicks()` afterwards to apply them:

* **`timeTravel`**: `PurrTimeTravel.Editor` (the default), `EditorAndPlayers` or `Off`. With `EditorAndPlayers`, built players record too, so a tester can send a recording with a bug report.
* **`keepSeconds`** (10): how many seconds of the latest ticks show at once. Earlier ticks are made again from the recording's start, which takes longer.

If the match wasn't being recorded, recording begins at `KeepTicks()`.
{% endtab %}
{% tab title="Godot" %}
`Purr.set_time_travel(seconds)` sets how many seconds of the latest ticks are kept. 0 keeps none. Call it once the match runs. Pausing needs it.
{% endtab %}
{% tab title="Godot C#" %}
`Session.SetTimeTravel(seconds)` sets how many seconds of the latest ticks are kept. 0 keeps none. Call it once the match runs. Pausing needs it.
{% endtab %}
{% tab title="Three.js" %}
`sim.setTimeTravel(seconds)` sets how many seconds of the latest ticks are kept. 0 keeps none. To keep them from the first tick, pass `timeTravel: { keepSeconds: 10 }` to `Simulation.load`.
{% endtab %}
{% tab title="Unreal" %}
`KeepTicks(Seconds)` sets how many seconds of the latest ticks are kept, and records the match. 0 keeps none. In the editor, the window's **Keep** setting does it for you.
{% endtab %}
{% endtabs %}

## Continue from an earlier tick

Continuing makes the tick you're showing the present. The later ticks are gone, for every player.

{% tabs %}
{% tab title="Unity" %}
Call `runner.ContinueFromHere()`.
{% endtab %}
{% tab title="Godot" %}
Call `Purr.continue_from_here()` on the host.
{% endtab %}
{% tab title="Godot C#" %}
Call `Session.ContinueFromHere()`.
{% endtab %}
{% tab title="Three.js" %}
Call `sim.continueFromHere()`.
{% endtab %}
{% tab title="Unreal" %}
Press **Continue From Here**, or call `ContinueFromHere()` on `UPurrMatch`.
{% endtab %}
{% endtabs %}

When the host continues, guests get the new world and start a new history from there.

The server keeps counting the ticks it already ran. So the *verified* tick, the last one the server confirmed, can be ahead of the last tick in the history, even in a solo test. To pick a tick, use the history's own range.

### Test it on one machine

Record a solo match from its start, and use a part with no player input or commands:

1. Pause at history tick 295. Show tick 270, wait for it, and save its hash. The hash must not be zero.
2. Show tick 175, wait for it, and continue from there. Check that the old later ticks are gone.
3. When the history reaches 295 again, pause and compare the hash at 270. With the same inputs and no edits in between, it should match.

The server can now report verified tick 415, because it also ran the 120 ticks you dropped.

### Test it on two machines

In a race, for example:

1. Have the host go back to before the finish and continue.
2. Wait until the connected guest shows the unfinished race, then finish again.
3. Check that each machine shows one trophy, even if its verified handler has run twice.
4. Rejoin from a fresh client. Check the trophy in the match's state, and don't wait for a past event.

If both machines see the whole world, compare hashes at the same history tick after the jump, once both have confirmed it. If players see different things, compare the public result, and check each player's private fields separately.

## Compare two machines

The same hash at the same tick means both machines have the same world. [Test with two machines](two-machines.md) has the full examples. Three rules:

* Compare only **the same verified tick of the same full world**.
* A hash of zero proves nothing. Pause and select a tick that both machines kept before you read the hash.
* If you [hide state from players](../multiplayer/hiding-state.md), their worlds differ. Compare the public fields instead, and check separately that private data stays hidden.

## Every call

{% tabs %}
{% tab title="Unity" %}
On `PurrRunner`:

| Call | What it does |
|---|---|
| `Pause()`, `Resume()` | stops the match at its latest tick, and lets it go on. While a recording shows: stops and plays it |
| `Step()` | one tick on |
| `ShowTick(tick)` | shows the world after `tick` ticks, from `Travel.first` to `Travel.last` |
| `ContinueFromHere()` | the match goes on from the tick shown, and the ticks after it are gone |
| `Recording()`, `SaveRecording(path)` | the match's recording as bytes, or written to a `.purrrec` file |
| `Replay(bytes)`, `ReplayFile(path)` | shows a recording from its first tick, paused; the match waits |
| `EndReplay()` | back to the match, paused where it was |

Every call except `Recording()` and `EndReplay()` returns `false` when it can't be done. `travel.why` says why the match can't pause. `travel.refused` says why the last recording wasn't accepted.

`runner.travel` (a `PurrTravel`) says where you are, as of the last call or frame:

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

`background` is 1 while the match goes on for other players behind a paused view.
{% endtab %}
{% tab title="Godot" %}
| Call | What it does |
|---|---|
| `Purr.pause()`, `Purr.resume()` | pauses and resumes solo play or replay. With other machines connected, freezes this machine's view while the match continues |
| `Purr.step()` | one tick on |
| `Purr.show_tick(tick)` | shows the world after `tick` ticks |
| `Purr.continue_from_here()` | the host resumes the match for everyone from the selected tick and discards later ticks |
| `Purr.recording()`, `Purr.save_recording(path)` | the match's recording as bytes, or written to a `.purrrec` file |
| `Purr.replay(bytes)` | shows a recording from its first tick, paused; the match waits |
| `Purr.end_replay()` | back to the match, paused where it was |

Every call except `recording()` and `end_replay()` returns `false` when it can't be done.

To pause the game for every player, set `Match.time_scale = 0` in simulated code. Ticks and commands keep running, so an undo command can still restore a move from the match's history.
{% endtab %}
{% tab title="Godot C#" %}
| Call | What it does |
|---|---|
| `Session.Pause()`, `Session.Resume()` | stops the match at its latest tick, and lets it go on. While a recording shows: stops and plays it |
| `Session.Step()` | one tick on |
| `Session.ShowTick(tick)` | shows the world after `tick` ticks |
| `Session.ContinueFromHere()` | the match goes on from the tick shown, and the ticks after it are gone |
| `Session.Recording()`, `Session.SaveRecording(path)` | the match's recording as bytes, or written to a `.purrrec` file |
| `Session.Replay(bytes)` | shows a recording from its first tick, paused; the match waits |
| `Session.EndReplay()` | back to the match, paused where it was |

Every call except `Recording()` and `EndReplay()` returns `false` when it can't be done. A GDScript test calls these on GDScript's `Session`, [with GDScript names](pressing-keys.md#test-a-c-game-from-gdscript).

`Session.Travel()` (a `TravelInfo`) says where you are:

* `State`, `First`, `Kept`, `Last`, `Shown`, `Paused` and `Replaying`
* `Hash`: the hash of the selected tick
* `Background`: true while the match goes on for other players behind a paused view
* while replaying: `Checked`, `Differs` (with `Expected` and `Got`), `Unreadable` and `OtherBuild`
* `Why`: why the match can't pause
* `Refused`: why the last recording wasn't accepted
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

Every call that returns a `boolean` returns `false` when it can't be done.

`sim.travel` says where you are:

* `state`: `"off"`, `"none"`, `"live"`, `"paused"` or `"replay"`
* `first`, `kept`, `last` and `shown`
* `hash`: the hash of the selected tick
* `background`: true while the match goes on for other players behind a paused view
* while replaying: `checked`, `differs` (with `expected` and `got`), `unreadable` and `otherBuild`
* `why`: why the match can't pause
* `refused`: why the last recording wasn't accepted

**Wait a frame before you read objects.** After `sim.showTick(tick)`, `sim.travel.shown` and `sim.travel.hash` are right at once. But the objects from `sim.entities(...)` still show the previous frame. Keep the match paused and let the page run its next `sim.frame()`. If your test drives the frame loop, call `sim.frame()` once. Waiting only for `sim.travel.shown === tick` can be too early.
{% endtab %}
{% tab title="Unreal" %}
These are C++ calls on the game instance's `UPurrMatch` subsystem. They have no Blueprint nodes.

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

`GetTravel()` (an `FPurrTravel`) says where you are:

* `State`: `Off`, `None`, `Live`, `Paused` or `Replay`
* `First`, `Kept`, `Last`, `Shown`, `TickRate` and `bPlaying`
* `bBackground`: true while the match goes on for other players behind a paused view. The window says so too.
* while replaying: `Differs` (with `Expected` and `Got`) and `Unreadable`
* `OtherBuild`: 1 when the recording's simulation code was different, 2 when its data was too, so nothing is checked
* `Why`: why the match can't pause
* `Refused`: why the last recording wasn't accepted
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot / Godot C#" %}
In a GDScript test, `root.get_node("Purr").travel()` returns this dictionary. In a Godot web export, it is currently empty.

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

{% tabs %}
{% tab title="Unity" %}
## Events you see twice

In a live match, a confirmed event isn't repeated. Playing a recording delivers its events again, to both `[On<T>, Local]` and `[On<T>, Local, Verified]` handlers. So if you hear a joint break live and then replay it, each handler has run twice for it.

* `ShowTick` can also deliver events when you return to a tick. Staying on that tick doesn't repeat them.
* A jump can skip the events between two ticks.
* `ShowTick` and `ContinueFromHere` don't rewind `[Local]` fields on a Unity object.

For a count that follows the world you see, add to a simulated field in the simulated event handler, and read it in `[View]`.
{% endtab %}
{% tab title="Godot" %}
## Change a script while playing

Save a simulated script while the game runs. The match goes on with the new code and keeps its state. Plain scripts can read a field you added after the next Play.
{% endtab %}
{% endtabs %}

## Next

* [Test with two machines](two-machines.md)
* [Save and restore the match](checkpoints.md)
