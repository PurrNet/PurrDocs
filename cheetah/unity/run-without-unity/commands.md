---
description: Look up the lines of a purr run script, what it prints, its options and its exit codes, and give an AI agent what it needs.
---

# Every line, option and answer of `purr run`

[Run your game without Unity](../run-without-unity.md) shows how to start.

## Lines of a script

Frames count from 1, and the lines are in their order. End with `quit`.

| Line | What it does |
|---|---|
| `60 key d down`, `120 key d up` | Holds a key and lets go |
| `130 key space` | Taps a key |
| `210 mouse 640 360` | Puts the mouse there, in pixels from the top left |
| `211 button left down` | Holds a mouse button: `left`, `right`, `middle`, `back` or `forward`. Without `down`, a click |
| `220 move 40 -8` | Moves the mouse by that much |
| `230 scroll 0 -1` | Turns the wheel |
| `260 text hello` | Types characters |
| `300 touch 1 down 100 200` | A finger: `down`, `move` or `up` |
| `330 pad buttonSouth down` | A gamepad. Also `pad leftStick 0.5 1` and `pad rightTrigger 1` |
| `140 get Player.health` | Prints values of the match |
| `400 checkpoint save boss` | Saves the match in `Assets/checkpoints`. `checkpoint load boss` goes back to it |
| `300 player 2 drop` | Cuts a player's connection. `rejoin` brings it back, and `leave` leaves the match |
| `500 quit` | Ends the run |

* **Keys** have the names of the Input System: `a`, `space`, `enter`, `leftShift`, `upArrow`.
* **The screen** is 960 by 540, or what you give with `--size <width> <height>`.

## Ask for values

| Line | What it prints |
|---|---|
| `get Player.health` | That field of every `Player` |
| `get Player` | Every field of every `Player` |
| `get Transform.localPosition.x` | One part of a value |
| `get Time` | The match's clock |

Each object is one line, `purr: get` and then JSON:

| Key | What it is |
|---|---|
| `frame`, `tick` | When it was read |
| `player` | On whose computer, with `--players` |
| `type` | The class |
| `entity` | The object |
| `value` | Its fields. A vector is an array, an enum is its name, a reference is the other object's `entity` |

* **`"count":0`** means there's no such object yet. Ask from about frame 10, when the scene's objects are there.
* **For a field of a base class**, ask for that class. With `class Harvester : Unit`, use `get Unit.health`.

## Options

| Option | What it does |
|---|---|
| `--players 2` | Starts that many players in one match. `player 1` in a script is `PlayerID` 0 |
| `--latency 80`, `--jitter 20` | A delay each way, in milliseconds. `--latency 2:150` is for player 2 only |
| `--loss 2` | Loses that percentage of the packets |
| `--release --profile profile.json` | Measures the time of a frame and of each of your methods, at full speed |
| `--profile-warmup 60` | Leaves out the first 60 frames |
| `--record-match <file>`, `--replay-match <file>` | Records a match, and checks that it replays the same |
| `--interactive replay.txt` | Waits for your next line. See below |
| `--frames 500` | Ends the run after that many frames |

`purr help run` lists every option.

## Decide while it runs

With `--interactive`, the match waits between your lines, so a program can look before it presses the next key:

```bash
purr run Assets --assets Assets --interactive replay.txt
```

| You write | It answers |
|---|---|
| `step 59` | `purr: interactive ready 60`, after 59 more frames |
| `62 key d down` | `purr: interactive ok 60`. It presses the key at frame 62 |
| `get Player.cooldown` | The values, then `purr: interactive ok 60` |
| `clear` | Drops the keys that are still to come |
| `quit` | Ends the run |

It saves the keys in `replay.txt`, for `--script replay.txt`.

## Exit codes

| Code | What happened |
|---|---|
| 0 | The run ended as you asked |
| 1 | The build failed, or a replay came out differently |
| 2 | A wrong option, a wrong line, or a class or field that doesn't exist. The message lists the right ones |

## Tell an AI agent about it

Copy this into your project's `AGENTS.md` or `CLAUDE.md`, with your own path to `purr`:

```
## Checking gameplay without the Unity editor
- Run from the project's folder: <path to purr> run Assets --assets Assets --script check.txt
- check.txt has one event a line, frames in order, 60 a second, and must end with quit:
    60 key d down
    120 key d up
    130 get Player
    130 get Transform.localPosition
    140 quit
- Each answer is a stdout line: "purr: get " and JSON. Match objects by "entity".
- "count":0 means no such object at that frame. Exit code 2 means a wrong name or line: read stderr.
- After editing C#, compile first, or the old code plays (it warns):
    Unity -batchmode -nographics -quit -projectPath . -executeMethod PurrNet.Cheetah.Editor.PurrBuild.Batch
  If the project is open in an editor, ask me to focus that window so it compiles.
- Test multiplayer with: --players 2 --latency 80 --loss 2, and lines like "60 player 2 key a down".
- Only simulated code runs. [View] methods, UI and plain MonoBehaviours need a PlayMode test.
- Full guide: run-without-unity.md in the Documentation~ folder of the dev.purrnet.cheetah package.
```

## Next

* [Run tests from the command line and CI](../../testing/running-tests.md): on every change, with no window.
