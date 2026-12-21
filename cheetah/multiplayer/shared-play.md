---
description: With Shared Play, the host saves a change to simulated code and it goes into the running match on every machine.
---

# Trying simulation edits together

Tuning a game with other people usually means stopping, building, sending the build around and starting again.
**Shared Play** skips that. While everyone plays the same match, the host changes simulated code and saves, and the
edit goes into the match on every machine. To go back, undo and save again.

It is meant for play-testing with your team: trying a new speed, a different jump, a command that does something else,
and feeling the result together straight away.

## Play together

Host and join as usual, from the same project. There is nothing to set up.

The first time the host saves a change, each other machine asks whether to run the host's edits:

* **This match** takes every edit until the match ends.
* **Always in this project** never asks again on this machine.
* **No** keeps the code you have. The host's edit waits until you leave, and the host is told so.

{% hint style="warning" %}
Say yes only to someone you trust: their code is compiled and run on your machine. Edits are only as protected as your
match's connection.
{% endhint %}

{% tabs %}
{% tab title="Unity" %}
The question appears in the Unity editor. You can change your answer later in
**Project Settings → PurrNet Cheetah → Take the host's edits**.
{% endtab %}

{% tab title="Godot / Godot C#" %}
The question appears in the Godot editor, behind the game's window. To be asked again after choosing
**Always in this project**, delete `.godot/purr/take-host-edits`.
{% endtab %}

{% tab title="Three.js" %}
Each player runs the project's dev server and opens the game from it. The question appears in the page. The room, its
code and the players stay as they were. To be asked again after choosing **Always in this project**, delete
`node_modules/.purr/take-host-edits`.
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, saved C++ and compiled graphs go into the match on the machine that saves them, but other machines in the
match don't take the build in yet.
{% endhint %}
{% endtab %}
{% endtabs %}

## When an edit goes in

An edit goes into the match once every machine has built it. So everyone switches to it together, and anything that
can't take it holds it back for all:

* A built game can't take edits, so having one in the match holds them back too.
* Only the host's changes are shared. Your own changes go in after you leave the match.
* Your project's files are never changed.

## What you can change

Change the code inside methods: a speed calculation, what a command does. Code that only shows things (views, sound,
UI) stays each machine's own.

A new field, file, scene, package or asset is refused, and the host is told why. Share those through version control,
and start a new match.

Shared Play isn't in exported games.
