---
description: Change simulated code while you play together, save, and everyone in the match gets the change without a new build.
---

# Edit code during a shared match

Play-test with your team and change the game as you go. Change some simulated code and save, and everyone in the match gets it: a new speed, a higher jump, a command that does something else. Nobody stops, builds or sends files around. This is called **Shared Play**.

## Try it

There's nothing to set up.

1. Host and join from your editors, with the same project.
2. Change the code inside a simulated method, and save.
3. The first time, the others are asked if they want to run your changes:
   * **This match**: yes, until the match ends.
   * **Always in this project**: yes, and don't ask again.
   * **No**: they keep their code. Your change waits until they leave, and you're told so.
4. Once everybody has built the change, you all get it in the same moment.

Undo it and save, and everyone goes back.

{% hint style="warning" %}
Say yes only to people you trust. Their code runs on your computer.
{% endhint %}

{% tabs %}
{% tab title="Unity" %}
The question appears in the Unity editor. Change your answer in **Project Settings > PurrNet Cheetah > Take the host's edits**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The question appears in the Godot editor, behind the game's window. To be asked again after **Always in this project**, delete `.godot/purr/take-host-edits`.
{% endtab %}
{% tab title="Three.js" %}
Each player runs `npm run dev` in the project, and opens the game from there. The question appears in the page. To be asked again after **Always in this project**, delete `node_modules/.purr/take-host-edits`.
{% endtab %}
{% tab title="Unreal" %}
Saved C++ and compiled Blueprints are both shared. The question appears as a notification in the Unreal editor, which can be behind the game's window. To be asked again after **Always in this project**, delete `Saved/Purr/TakeHostEdits.txt`.
{% endtab %}
{% endtabs %}

## Who can change the code

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
| The match | Who can change it |
|---|---|
| A [Consensus](consensus.md) room, which you get by default | Everybody who plays from their editor |
| One that a player hosts | The host. A change by anyone else arrives after they leave |

If several of you edit in a Consensus room, all changes are in the match together. Undo yours, and the others' stay. If two of you change the same lines, the last one to save wins, and their editor says so.
{% endtab %}
{% tab title="Three.js" %}
Only the host can, so set your [Hosting Mode](README.md#hosting-mode) to **Player Hosted**. In a [Consensus](consensus.md) room, your change waits until the page leaves the room. A guest's change waits the same way.
{% endtab %}
{% endtabs %}

## Good to know

* **Only code inside methods is shared.** A new field, file, scene, package or asset isn't, and you're told why. Share it through version control, and start again.
* **Views, sound and UI aren't shared.** They're only on your computer.
* **Your friends' files don't change.** They need version control to keep your change. Someone who stops Play and starts again has only their own code.
* **A finished build can't take changes.** If one is in the match, the change waits for everyone.

## Next

* [Change the game while you play](../testing/while-you-play.md): on your own.
* [Consensus](consensus.md): edit the same scene together, live.
