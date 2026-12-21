---
description: Use Cheetah's developer console from Unreal's own console in Play - cheetah help, Dev commands, local commands and F-key shortcuts.
---

# The console and dev commands

Cheetah's developer console lets you look around the match while it runs and call commands of your own, such as giving yourself ammo or changing the camera's field of view. In Unreal it has no window of its own: its commands live in Unreal's console, with Unreal's history, focus and completion.

[Cheats and developer tools](../simulated-code/developer-tools.md) explains the console for every engine: the built-in commands, how arguments are written, and which commands are left out of a release. This page is the Unreal quick reference.

## Using it in Play

Press Play, open Unreal's console as usual, and start each line with `cheetah`:

| Type | What it does |
|---|---|
| `cheetah help` | Lists the commands of this game, with their signatures |
| `cheetah <line>` | Runs any line of Cheetah's console, such as `cheetah hash`, `cheetah network` or `cheetah inspect 0` |
| `cheetah.<Command> <arguments>` | Runs one command by its own name, which Unreal's completion finds: `cheetah.GiveAmmo 30` |

The answer shows in the console. The `cheetah` commands appear once a match is running, and go when it stops.

## A development command

Add `Dev` to a command's mark, and it's listed in `cheetah help` and included only in development matches:

```cpp
COMMAND(WithOwnership, Dev) void GiveAmmo(int32 Amount);
```

Then type `cheetah.GiveAmmo 5*6` to give yourself 30. It's a real match command: the match fills in the sender, checks ownership, and runs it on a tick, as it does a command sent by a button.

In a Blueprint, tick **Dev** on the **Match Command** node after the Custom Event ([Blueprints](blueprints.md#development-commands)).

## A local command: tools for this machine

A camera, a HUD or a debug overlay changes only this machine. Mark the method `COMMAND(Dev, Local)` and `UFUNCTION()`, and write it in ordinary C++:

```cpp
COMMAND(Dev, Local) UFUNCTION() void SetFov(float Value);
```

`cheetah.SetFov 30*2` runs it at once, on this machine. It never enters the match, and nothing is sent.

* It can be on any class, simulated or not. The console calls it on the one live object of that class in the world. With none, it says `No live receiver for` the command; with several, `Several live receivers`. Make the method `static` to need no object at all.
* It takes numbers, `bool`, `FString`, vectors, rotations and enums.
* It has no sender and no ownership.

In a Blueprint, put a **Match Command** node right after a Custom Event that isn't replicated, and tick **Dev** and **Local** in its Details. Leave **With Ownership** off and **Sender** disconnected.

## Shortcuts on F1 to F12

Save a line on a function key with `bind`:

```
cheetah.bind F6 SetFov 75
```

Close the console and press **F6** to run it. What it did shows on the screen for a moment.

* A shortcut runs when you press its key with no **Shift**, **Ctrl**, **Alt** or **Cmd** held.
* Shortcuts are saved in `Saved/CheetahConsole.txt` in your project's folder, and last across restarts.
* A function key you bind is the console's from then on: the match no longer sees it as the player's input. Unbind it to give it back.

## Which builds have it

Play in the editor, and any build that isn't Shipping. A Shipping build has no `cheetah` console commands and no shortcuts.

{% hint style="info" %}
A local command in Unreal returns nothing, so unlike in the other engines it can't show a reply in the console.
{% endhint %}

## Next

* [Cheats and developer tools](../simulated-code/developer-tools.md): the built-in commands and how to write arguments.
* [The desync check](../testing/desync-check.md) and [time travel](../testing/time-travel.md): more tools for while you play.
