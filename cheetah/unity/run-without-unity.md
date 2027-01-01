---
description: Play your match from a command line in about a second, with the keys you list and the values you ask for.
---

# Run your game without Unity

`purr run` plays your match from a command line, with no editor. It presses the keys you list and prints the values you ask for. A small game takes about a second, so it's good for quick checks, build servers and AI agents.

It runs your simulated scripts, scenes, prefabs and physics. It doesn't run `[View]` methods, plain `MonoBehaviour`s, UI or sound. Use a [test in Unity](../testing/README.md) for those.

## 1. Find `purr`

`purr` is the program that builds your match. Unity downloads it the first time it needs it:

| System | Where it is |
|---|---|
| Windows | `%LOCALAPPDATA%\PurrNet\Cheetah\purr\<version>-<hash>\bin\purr.exe` |
| macOS, Linux | `~/.local/share/PurrNet/Cheetah/purr/<version>-<hash>/bin/purr` |

Use the folder with the version of your Cheetah package.

## 2. List the keys

Save this in your project's folder. Each line is a frame and what happens then. There are 60 frames in a second.

{% code title="keys.txt" %}
```
60 key d down
120 key d up
130 get Mover
130 get Transform.localPosition
140 quit
```
{% endcode %}

It holds D for a second, prints the fields and the position of [your first game](../getting-started/your-first-game.md)'s character, and stops.

## 3. Run it

In your project's folder, the one with `Assets` in it:

```bash
purr run Assets --assets Assets --script keys.txt
```

```
purr: get {"frame":130,"tick":128,"type":"Mover","entity":"1/1135439761500623739","value":{"speed":5}}
purr: get {"frame":130,"tick":128,"type":"Transform","entity":"1/1135439761500623739","value":{"localPosition":[5.0833335,0,0]}}
```

The same keys give the same values every time, on every computer. Two lines with the same `entity` are about the same object.

## Play with several players

This starts two players and joins them to one match, over a slow network that loses 2 packets in 100:

```bash
purr run Assets --assets Assets --script two.txt --players 2 --latency 80 --loss 2
```

Name the player after the frame:

{% code title="two.txt" %}
```
60 player 2 key d down
120 player 2 key d up
180 player 1 get Transform.localPosition
180 player 2 get Transform.localPosition
200 quit
```
{% endcode %}

Let the players stop moving before you compare their values. A guest runs a few ticks ahead of the host.

## Check that a change keeps the match the same

Record a match before you change your code, and replay it after:

```bash
purr run Assets --assets Assets --script keys.txt --record-match before.recording
purr run Assets --assets Assets --replay-match before.recording
```

The second command prints `SAME`, or the first tick that came out differently.

## Good to know

* **Unity compiles your C#.** After you change a script, let the open editor compile it, or run `PurrBuild.Batch` as [Run tests from the command line](../testing/running-tests.md) shows. `purr` warns you when a script is newer.
* **The match starts in the first scene** of the build's scene list.
* **Add `.purr/` to your `.gitignore`.** `purr` keeps its build in `Assets/.purr`.

## Next

* [Every line, option and answer](run-without-unity/commands.md): the mouse, a gamepad, checkpoints, a run that waits for you, and a text for AI agents.
* [Test your game](../testing/README.md): let a test press the keys for you.
