---
description: The few ideas behind Cheetah in plain words - the match, ticks, prediction and rollback - and why simulated code has rules.
---

# How Cheetah works

These five ideas explain almost everything else in the docs. The video covers the same ones.

{% embed url="https://youtu.be/K68FaBjMdlc" when="available" %}

## 1. The match is your shared game

A **match** is one running game. Every player's machine runs its own copy of it. You choose what's part of it:

* **Simulated** classes are part of the match, the same on every machine: players, enemies, bullets, the score.
* **Everything else is local.** It's ordinary code that runs on one machine: the camera, the HUD, menus, sounds.

## 2. Same keys, same result

The match runs in **ticks**: fixed steps of time, often 30 or 60 per second. On each tick:

```mermaid
flowchart LR
  A["Each player's keys"] --> B["The server puts them in order"]
  B --> C["Every machine runs the same code with them, and gets the same world"]
```

That's why you never write code to sync a field.

**One exception:** with a host or a dedicated server, you can [hide things from a player](multiplayer/hiding-state.md). That player's machine then runs the match without those objects.

The **server** can be a player's machine, your own server, or [PurrNet's relay](multiplayer/README.md), which is the default.

## 3. Your moves show instantly

Waiting for the server would make every key press feel late. So your machine doesn't wait. It uses your keys right away, and guesses that the other players keep doing what they were doing. This is **prediction**.

{% demo name="prediction" %}

A moment later, the other players' real keys arrive. If the guess was wrong, your machine goes back and plays those ticks again. This is **rollback**.

{% demo name="rollback" %}

This takes less than a frame, and the character then slides to its correct position. Cheetah does prediction and rollback for the whole match.

## 4. A tick can run more than once

Rollback runs some ticks again. That is safe for simulated code, because the match first goes back to how it was. Just remember two things:

* **Don't play sounds or particles in simulated code.** They would play twice. Put them in a *view*: see [Showing the match on screen](simulated-code/views.md).
* **Once the server confirms a tick, it is *verified*,** and can't change anymore. Play a hit sound right away, but only show "You win" once it's verified.

## 5. Local code changes the match with commands

Local code can read the match, but can't change it directly. When a player clicks a button, send a **command**. Every machine then runs it on the same tick. See [Commands](simulated-code/commands.md).

## What simulated code can't use

Simulated code must give the same result on every machine, so it can't use anything that differs between them:

* the clock, or the time since the last frame;
* your engine's random numbers (use the [match's own](simulated-code/random.md));
* files, or [data saved on this machine](simulated-code/saved-data.md);
* static or global variables that aren't part of the match;
* engine objects that aren't part of the match, such as an animator or a UI panel.

You don't need to memorize this. If you use one of these, you get an error on that line before the game starts, and it tells you what to write instead.

## Next

* **[Simulated scripts](simulated-code/simulated-scripts.md)**: what you can write in one.
* **[Player input](world/input/README.md)**: read each player's keys, buttons and sticks.
