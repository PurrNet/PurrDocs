---
description: Change your code and values without stopping Play, go on where you stopped the last time, and see how fast your match really is.
---

# Change the game while you play

You don't have to stop Play to try another speed or a higher jump. Change the code and save, and the match goes on with it.

## Change code

{% tabs %}
{% tab title="Unity" %}
Change the code inside a `[Simulate]` method while the game plays, and save. A moment later the match runs it. Players, scores and positions stay as they are.

<figure><img src="../../.gitbook/assets/cheetah-change-code-in-play.gif" alt="A cube jumps low. The number 5 becomes 9 in its script, and it jumps higher, without leaving Play."><figcaption></figcaption></figure>

This works for `[Simulate]` and `[On<T>]` methods, commands, and the methods they call. You can also add a `[Simulate]` method.

The rest waits until you stop Play, and the Console says so:

* a new field, command, class or script file
* `Update`, `[View]` and `[Local]` methods, and ordinary scripts

Do you want all code to wait? Turn off **Apply simulated C#** in **Project Settings > PurrNet Cheetah**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
Save a simulated script while the game runs. A moment later the match runs it. Players, scores and positions stay as they are.

You can save your main scene too. A simulated node or a body that you added joins the match, and one that you removed leaves it. These wait for the next Play:

* a node with a joint, a simulated parent, or a field that points to another node
* a new position or Inspector value of a node that was there already
* a new field, when an ordinary script reads it
{% endtab %}
{% tab title="Three.js" %}
Save a simulated script while `npm run dev` runs. The page goes on with the new code, without a reload. Players, scores and positions stay as they are, and you can add fields too.

In a [Consensus](../multiplayer/consensus.md) room, the change waits until the page leaves the room.
{% endtab %}
{% tab title="Unreal" %}
Save your C++ while you play, or compile a Blueprint. A moment later the match runs it. You don't need Live Coding for simulated code. Players, scores and positions stay as they are.

A changed data asset, Data Table or Input Action changes in the match too.

If your change has an error, the match goes on without it, and the Output Log shows the line.
{% endtab %}
{% endtabs %}

Playing with others? They can get your change too. See [Edit code during a shared match](../multiplayer/shared-play.md).

{% tabs %}
{% tab title="Unity" %}
## Change values

Select an object in Play and change a field of its simulated script in the Inspector. The match goes on with the new value. See [Inspect the match in the editor](../unity/simulation-in-the-editor.md#read-and-change-values-in-play).

## See how fast your match really is

Play builds your simulated code in a way that makes changes quick, and some calls slower. For the speed of a finished game, press the orange button beside Play, **Play Optimized**. Press it again to stop.

A change in your code then takes several seconds longer. Your views and other scripts still run at the editor's speed, so make a build to measure those.

Is the button missing? In Unity 6000.3 and newer, right-click the main toolbar and turn on **Cheetah > Play Optimized**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
## Go on where you stopped

Are you working on one place in your game? Turn on **Project Settings > Cheetah > Debug > Resume Match**, and set the [Hosting Mode](../multiplayer/README.md#hosting-mode) to **Single Player**. The next Play goes on where you stopped the last one, with your code as it is now.

* **It starts from the beginning** after you change a scene, or a value in one.
* **To start over yourself**, choose **Project > Tools > Cheetah: Discard Saved Match**.
* **The last second can be missing.** The game saves its match once a second.
* **Does your game have a menu?** The match goes on when you start it there.
{% endtab %}
{% tab title="Unreal" %}
## Change values

Select a simulated Actor in Play. Change a value in its **Details**, or move it in the viewport. The match goes on with the change.

## Go on where you stopped

Are you working on one place in your game? Turn on **Editor Preferences > Plugins > PurrNet Cheetah > Resume the match in the next Play**, and set the [Hosting Mode](../multiplayer/README.md#hosting-mode) to **Single Player**. The next Play goes on where you stopped the last one, with your code as it is now.

It starts from the beginning after you change what's in the level. To start over yourself, press **Discard Saved Match**, in the same place.

## See how fast your match really is

Play builds your simulated code in a way that makes changes quick, and some calls slower. For the speed of a packaged game, press the orange button beside Play, **Play Optimized**. Press it again to stop.

A change in your code then takes several seconds longer. `VIEW_CALL()` methods and your other C++ and Blueprints still run at the editor's speed, so package the game to measure those.
{% endtab %}
{% endtabs %}

## Next

* [Edit code during a shared match](../multiplayer/shared-play.md): change the game while a friend is playing it with you.
* [Record, replay and go back in time](time-travel.md): play a match again, tick by tick.
