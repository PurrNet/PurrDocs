---
description: Change simulated code during a shared match, save, and every machine gets the edit without a new build.
---

# Edit code during a shared match

With **Shared Play**, the host changes simulated code and saves, and the edit goes into the running match on every machine. Nobody stops, builds or sends a build around. Use it to play-test with your team: a new speed, a different jump, a command that does something else.

## Play together

There is nothing to set up.

1. Host and join as usual, from the same project.
2. The host changes the code inside a simulated method and saves.
3. The first time, each other machine asks whether to run the host's edits. Choose an answer:
   * **This match** takes every edit until the match ends.
   * **Always in this project** never asks again on this machine.
   * **No** keeps the code you have. The host's edit waits until you leave, and the host is told.
4. Once every machine has built the edit, everyone switches to it together.

To go back, the host undoes the change and saves again.

{% hint style="warning" %}
Say yes only to someone you trust. Their code is compiled and run on your machine. Edits are only as protected as your match's connection.
{% endhint %}

{% tabs %}
{% tab title="Unity" %}
The question appears in the Unity editor. You can change your answer later in **Project Settings → PurrNet Cheetah → Take the host's edits**.
{% endtab %}

{% tab title="Godot / Godot C#" %}
The question appears in the Godot editor, behind the game's window. To be asked again after choosing **Always in this project**, delete `.godot/purr/take-host-edits`.
{% endtab %}

{% tab title="Three.js" %}
Each player runs the project's dev server and opens the game from it. The question appears in the page. The room, its code and the players stay as they were.

To be asked again after choosing **Always in this project**, delete `node_modules/.purr/take-host-edits`.
{% endtab %}

{% tab title="Unreal" %}
Saved C++ and compiled Blueprint graphs are both shared. The question is a notification over the Unreal editor. It can be behind the game's window. To be asked again after choosing **Always in this project**, delete `Saved/Purr/TakeHostEdits.txt`.
{% endtab %}
{% endtabs %}

## What you can change

* **You can change the code inside methods:** a speed calculation, or what a command does.
* **You can't add a field, file, scene, package or asset.** The edit is refused, and the host is told why. Share those through version control, and start a new match.
* **Code that only shows things isn't shared.** Views, sound and UI stay local to each machine.

## If an edit doesn't go in

* **A machine can't take it.** Anything that can't take an edit holds it back for everyone. That includes a player who answered **No**, and any built game in the match.
* **You aren't the host.** Only the host's changes are shared. Your own changes go in after you leave the match.

Your project's files are never changed. Shared Play isn't in exported games.
