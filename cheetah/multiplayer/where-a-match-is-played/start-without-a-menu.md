---
description: While you test, let pressing Play start a match, and turn that off when your game has a menu.
---

# Start without a menu

While you test, you don't need a menu. When you press Play, a match starts, and a second copy of your game joins it by itself.

{% tabs %}
{% tab title="Unity" %}
This is the job of the *runner*. To add one to your scene, choose **GameObject > PurrNet Cheetah > Runner**.

[Your first game](../../getting-started/your-first-game.md#5-add-a-second-player) shows how to open a second editor. A build that you start on the same computer joins too. In the default Consensus mode, builds need a [linked project](link-your-project.md) for this.
{% endtab %}
{% tab title="Godot / Godot C#" %}
To run two copies:

1. Open **Debug > Customize Run Instances...**, tick **Enable Multiple Instances** and set it to 2.
2. Press **Play**. Two windows open, and both players are in the same match.
{% endtab %}
{% tab title="Three.js" %}
To start a match when the page loads:

```ts
const sim = await Simulation.load(game, { start: true });
```

Without `start: true`, nothing starts until you call `Session.open()`, `Session.join(code)` or `Session.start()`.
{% endtab %}
{% tab title="Unreal" %}
To run two copies, press **Play**, then pick **Standalone Game** in the menu beside it. Both players are in the same match.
{% endtab %}
{% endtabs %}

## Turn it off when you have a menu

{% tabs %}
{% tab title="Unity" %}
On the runner, set **Auto Start** to **Nothing**. If it shows **Start Server Flags** and **Start Client Flags** instead, set both to **None**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In **Project Settings > Cheetah > Testing**, untick everything in **Start Server Flags** and **Start Client Flags**.
{% endtab %}
{% tab title="Three.js" %}
Remove `start: true`.
{% endtab %}
{% tab title="Unreal" %}
In **Project Settings > Plugins > PurrNet Cheetah**, under **Testing**, clear **Start Server Flags** and **Start Client Flags**.
{% endtab %}
{% endtabs %}

Also do this before you release your game. Otherwise, it starts a match before the player presses a button.

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
## Choose which copies start a match

**Start Server Flags** says which copies of your game host the match. **Start Client Flags** says which copies join it. You can pick from these:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
| Choice | What it is | On by default for |
|---|---|---|
| **Editor** | The editor, when you press Play | Both |
| **Clone** | Another editor on a copy of the project (ParrelSync, Multiplayer Play Mode) | Client |
| **Client Build** | A build with a window | Client |
| **Server Build** | A server build, or a build that you run with `-batchmode` | Server |
{% endtab %}

{% tab title="Godot / Godot C#" %}
| Choice | What it is | On by default for |
|---|---|---|
| **Editor** | A game you run from the editor | Both |
| **Client Build** | An exported game with a window | Client |
| **Server Build** | An exported game run with `--headless`, or exported as a dedicated server | Server |
{% endtab %}

{% tab title="Unreal" %}
| Choice | What it is | On by default for |
|---|---|---|
| **Editor** | Play in the editor | Both |
| **Standalone Game** | **Standalone Game** in the menu beside Play | Client |
| **Client Build** | A packaged game with a window | Client |
| **Server Build** | A packaged server, or a packaged game that draws nothing | Server |
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
What the flags do depends on the [Hosting Mode](../README.md#hosting-mode):

* **Consensus**: nobody hosts, so both flags do the same. The first copy opens a match, and the others join it.
* **Player Hosted**: a copy with both flags hosts and plays. A copy with only the server flag hosts without a player of its own, and waits until someone joins.
* **Dedicated Server**: the server flag makes the editor [build your server and run it](dedicated-servers.md) while you play. Copies with the client flag join it.
* **Single Player**: each copy plays alone, without a network.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
In Consensus and Single Player, the runner shows one setting, **Auto Start**, instead of the two.

## Play with a teammate

Your editor, its clones and your builds meet in the same match. A development build on your phone joins it too. A teammate's editor doesn't, so send them your code:

1. Press Play, and copy the **Join Code** from your runner.
2. Your teammate presses Play, then **Leave** (or **Stop Hosting**) on their runner.
3. They paste your code into **Join Code** and press **Join**.

You both need the same version of the game.

## See what the match is doing

* **The runner's Inspector** shows if you host, joined, play alone or aren't in a match. It also lists the players, and has buttons to host, join and leave.
* **The editor's main toolbar** shows the same, with the same buttons.
* **A simulated object** shows its **Owner** when you select it in Play.
* **Cheetah Statistics** shows the ping, the traffic and more on the screen, also in builds. Add it with **Add Component > PurrNet Cheetah**.

## If something goes wrong

* **A build doesn't join.** Build it again. Every copy must be the same version of the game.
* **The room can't open.** The Console says why, and you play alone until it is fixed.
* **Nothing starts.** Your scene has no runner. While you play, Cheetah creates one for you: select it and press **Add Runner to Scene**.
* **You use Lion's `NetworkManager`.** Set the start flags there. The runner's flags aren't used.
{% endtab %}
{% tab title="Godot / Godot C#" %}
In Dedicated Server, set the address to join in **Server Address** and **Server Port**, next to the flags.

A test that you run with `--script` ignores the flags. Call `Session.start()` in it.
{% endtab %}
{% tab title="Unreal" %}
In Dedicated Server, set the address to join in **Server Address** and **Server Port**, next to the flags.

The flags also apply to each level that your code opens, unless your code asked for a match first.
{% endtab %}
{% endtabs %}

## Next

* [Host, join and leave](../where-a-match-is-played.md): write the menu.
* [Invite friends with a link](invite-link.md): let friends play in their browser.
