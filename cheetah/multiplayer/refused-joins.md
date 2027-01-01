---
description: Look up the message you get when a room can't be opened or joined, and what to do about it.
---

# When you can't join

When a room can't be opened or joined, the game tells you why. The message is in `result.message`, as in [Host, join and leave](where-a-match-is-played.md#write-your-own-menu). Look it up here.

**Most of the time, the two games aren't the same build.** Build the game again, and run that build on every machine.

## "Different simulation"

Everyone in a match needs the same simulated code, scenes, settings and assets. The rest of the message names what differs:

| It mentions | What to do |
|---|---|
| `simulated code, scenes or settings` | One of them changed after a build. Build again, or play from the same project on both machines |
| `an asset the host's simulation reads` | A model, a terrain or another file changed after a build. Build again |
| `purr 0.4.1` or `the C files of package` | The games were built with different versions of Cheetah. Use the same one for both |
| `the game's own C files` | Your own `.c` files differ. Use the same ones for both |
| `reads DEBUG` | One is a debug build and the other isn't, and your simulated code has `#if DEBUG`. Build both the same way, or take it out |
| `reads STEAM` or `--define symbols` | A symbol, here `STEAM`, isn't the same in both builds. Set it for both |
| `a development build` | Your game has [developer commands](../simulated-code/developer-tools.md), which a release build leaves out. Build both the same way |
| `the server's build of the game` | Your [dedicated server](where-a-match-is-played/dedicated-servers.md) was built for the other kind of game: built games, or the editor. Build it again |

{% tabs %}
{% tab title="Unity" %}
Does it still say so after a new build?

* **Save your scenes.** The editor plays them as you see them, but a build uses them as you saved them.
* **Use the same Unity version on both machines.** Otherwise they can import the same model differently.
{% endtab %}
{% tab title="Three.js" %}
Does it still say so after a new build? Reload the page on every machine.
{% endtab %}
{% tab title="Unreal" %}
Does it still say so after a new build?

* **Save your level.** The editor plays it as you see it, but a packaged game uses it as you saved it.
* **Do you start a second machine with `-game`?** It uses the build of your last Play. Press **Play** again after a change.
{% endtab %}
{% endtabs %}

## The room doesn't open, or isn't found

These messages are about [Consensus rooms](consensus.md), which you get by default:

| It says | What to do |
|---|---|
| `Consensus needs a PurrNet project` or `publish this page to a temporary link` | [Link your project](where-a-match-is-played/link-your-project.md), and build again |
| `This build isn't registered` | Your project doesn't know this build. Sign in to purrnet.dev in the editor, and build again there. On a build machine, [set a token](where-a-match-is-played/link-your-project.md#good-to-know) |
| `No room with the code K7QF2M is running` | Check the code. If it's right, everyone left the room, or the two games don't have the same linked project |
| `The room K7QF2M has closed` | The match ended, or everyone left. Open a new room |
| `runs another build of the game` | Build again, and run that build on every machine |
| `Another room already has the code` | You chose the code yourself, and it's taken. Choose another one |
| `The relay is full` | Wait a moment and try again. Without a linked project, you can only have a few rooms open |

## The match is full or closed

For these, `result.reason` tells your code what happened:

{% tabs %}
{% tab title="Unity / Godot C# / Unreal" %}
| Reason | What happened |
|---|---|
| `Full` | There's no free place. You set the limit in the [match settings](settings.md) |
| `Closed` | The host closed the match to new players |
| `Denied` | The host's [check of who joins](who-may-join.md) didn't let the player in |
{% endtab %}
{% tab title="Godot" %}
| Reason | What happened |
|---|---|
| `FULL` | There's no free place. You set the limit in the [match settings](settings.md) |
| `CLOSED` | The host closed the match to new players |
| `DENIED` | The host's [check of who joins](who-may-join.md) didn't let the player in |
{% endtab %}
{% tab title="Three.js" %}
| Reason | What happened |
|---|---|
| `"full"` | There's no free place. You set the limit in the [match settings](settings.md) |
| `"closed"` | The host closed the match to new players |
| `"denied"` | The host's [check of who joins](who-may-join.md) didn't let the player in |
{% endtab %}
{% endtabs %}

[All the reasons](where-a-match-is-played/session.md#show-why-the-match-ended) lists the others, such as a kick.

## Good to know

* **The host's match goes on.** Its log has one warning for each game it turned away.
* **A debug build and a release build can play together,** unless your simulated code uses `#if DEBUG` or your game has developer commands.
