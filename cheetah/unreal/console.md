---
description: Use Cheetah's developer console from Unreal's own console - run commands, write your own, and put them on F keys.
---

# The console and dev commands

While a match runs, you can look around it and call commands of your own, such as giving yourself ammo. In Unreal, Cheetah's commands live in Unreal's own console, with its history, focus and completion.

## Run a command

1. Press Play.
2. Open Unreal's console as usual.
3. Type `cheetah help`. It lists your game's commands, with their signatures.

| Type | What it does |
|---|---|
| `cheetah <line>` | Runs any line of Cheetah's console, such as `cheetah hash`, `cheetah network` or `cheetah inspect 0` |
| `cheetah.<Command> <arguments>` | Runs one command by its own name, which Unreal's completion finds: `cheetah.GiveAmmo 30` |

The answer shows in the console. The `cheetah` commands appear once a match is running, and go when it stops.

## Write a command that changes the match

Add `Dev` to a command's mark. It is then listed in `cheetah help`, and included only in development matches:

```cpp
COMMAND(WithOwnership, Dev) void GiveAmmo(int32 Amount);
```

Type `cheetah.GiveAmmo 5*6` to give yourself 30.

It is a real command, like one sent by a button. The match fills in the sender, checks ownership, and runs it on a tick.

In a Blueprint, tick **Dev** on the **Match Command** node after the Custom Event. See [Blueprints](blueprints.md#development-commands).

## Write a command that changes only this machine

Use this for a camera, a HUD or a debug overlay. Mark the method `COMMAND(Dev, Local)` and `UFUNCTION()`, and write it in ordinary C++:

```cpp
COMMAND(Dev, Local) UFUNCTION() void SetFov(float Value);
```

`cheetah.SetFov 30*2` runs it at once. Nothing is sent, and the match doesn't change.

* It can be on any class, simulated or not. The console calls it on the one live object of that class in the world. A `static` method needs no object.
* It takes numbers, `bool`, `FString`, vectors, rotations and enums.
* It has no sender and no ownership.
* It returns nothing, so it can't show a reply in the console.

In a Blueprint:

1. Make a Custom Event that isn't replicated.
2. Put a **Match Command** node right after it.
3. Tick **Dev** and **Local** in the node's Details.
4. Leave **With Ownership** off and **Sender** disconnected.

## Put a command on F1 to F12

Save a line on a function key with `bind`:

```
cheetah.bind F6 SetFov 75
```

Close the console and press **F6** to run it. The result shows on the screen for a moment.

* A shortcut runs only when **Shift**, **Ctrl**, **Alt** and **Cmd** aren't held.
* Shortcuts are saved in `Saved/CheetahConsole.txt` in your project's folder, and last across restarts.
* The match no longer sees a bound key as the player's input. Unbind it to give it back.

## Details

**Which builds have it.** Play in the editor, and any build that isn't Shipping. A Shipping build has no `cheetah` commands and no shortcuts.

**`No live receiver for` the command.** No object of the local command's class is in the world.

**`Several live receivers`.** There is more than one. Leave one, or make the method `static`.

## Next

* [Cheats and developer tools](../simulated-code/developer-tools.md): the built-in commands, how to write arguments, and what a release leaves out.
* [Find a desync](../testing/desync-check.md) and [Record, replay and go back in time](../testing/time-travel.md): more tools for while you play.
