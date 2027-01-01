---
description: Put a web build of your game online for free, and send friends a link that opens it in your room.
---

# Invite friends with a link

Your friends click a link and they're in your room, playing in their browser. There's nothing to install. It's free, and you don't need an account.

{% tabs %}
{% tab title="Godot C#" %}
{% hint style="info" %}
Godot can't export C# games for the web, so there's no link to send. Give your friends a build, and [join with a room code](../where-a-match-is-played.md).
{% endhint %}
{% endtab %}
{% tab title="Unreal" %}
{% hint style="info" %}
Unreal has no web builds, so there's no link to send. Give your friends a build, and [join with a room code](../where-a-match-is-played.md).
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Three.js" %}
## Put your game online
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
1. Build your game for **Web**, for example into `Builds/Web`.
2. Save [publish-game.mjs](https://purrnet.dev/publish-game.mjs) in your project's folder. It needs [Node.js](https://nodejs.org) 18 or newer.
3. Open a terminal in that folder and publish the build:

```sh
node publish-game.mjs "Builds/Web" --title "My game"
```

It prints your game's link. To update the game, build and publish the same folder again. The link stays the same.

You can also publish from a window in Unity: see [Web games](../../../services/web-games.md#from-unity).
{% endtab %}
{% tab title="Godot" %}
1. Export your game with the **Web** preset, as `index.html` in a folder of its own, for example `builds/web`.
2. Save [publish-game.mjs](https://purrnet.dev/publish-game.mjs) in your project's folder. It needs [Node.js](https://nodejs.org) 18 or newer.
3. Open a terminal in that folder and publish the build:

```sh
node publish-game.mjs "builds/web" --title "My game"
```

It prints your game's link. To update the game, export and publish the same folder again. The link stays the same.
{% endtab %}
{% tab title="Three.js" %}
```sh
npm run share
```

This builds your game, puts it online and prints its link. To update the game, run it again. The link stays the same.

If you didn't start with `npm create purr`, save [publish-game.mjs](https://purrnet.dev/publish-game.mjs) in your project's folder, then run `npm run build` and `node publish-game.mjs dist --title "My game"`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Three.js" %}
## Send the link

1. Open your game's link and host a room.
2. Add `?join=` and the room's code to the link, and send it:

```
https://<your game>.purrgames.dev/?join=K7QF2M
```

Whoever opens it joins your room as the game starts. You don't write any code for this.

## Add an invite button
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
The [ready-made menu](../where-a-match-is-played.md) has one: in a web build, its **Copy Invite** button copies the link with the room's code.
{% endtab %}
{% tab title="Godot" %}
This copies the link with the room's code:

```gdscript
func _on_invite_pressed() -> void:
	var page: String = JavaScriptBridge.eval(
			"location.origin + location.pathname")
	DisplayServer.clipboard_set(page + "?join=" + Session.room)
```
{% endtab %}
{% tab title="Three.js" %}
A project from `npm create purr` has one: the **Invite** button opens a room and copies the link. To add it to another project, copy `src/invite.ts` and call `addInvite(sim)` once the game has loaded.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Three.js" %}
## Good to know

* **The link is temporary.** It's deleted when nobody has played the game for 7 days. To keep it, open the second link that the script printed and pick a project. Then [link that project](link-your-project.md) in your game and publish it again.
* **A room on a temporary link lasts up to an hour of play.** After that, host another one and send its link.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
* **To ask for a name before joining,** use another word in the link, such as `?invite=K7QF2M`. Read the code from `Application.absoluteURL`, and call `Session.JoinAsync(code)` when the player is ready.
{% endtab %}
{% tab title="Godot" %}
* **To ask for a name before joining,** use another word in the link, such as `?invite=K7QF2M`. Read the code with `JavaScriptBridge.eval("location.search")`, and call `Session.join_async(code)` when the player is ready.
{% endtab %}
{% tab title="Three.js" %}
* **To ask for a name before joining,** use another word in the link, such as `?invite=K7QF2M`. Read the code from `location.search`, and call `Session.join(code)` when the player is ready.
{% endtab %}
{% endtabs %}

## Next

* [Link your project](link-your-project.md): do this before you release your game.
* [Web games](../../../services/web-games.md): put your game on the games site, or let your AI assistant publish it.
