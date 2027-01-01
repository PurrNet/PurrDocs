---
description: How your check runs on a dedicated server, and what happens when a player joins twice, comes back or gets someone else's number.
---

# More about who can join

[Choose who can join](../who-may-join.md) shows how to write the check. This page is for looking things up.

## On a dedicated server

A [dedicated server](../where-a-match-is-played/dedicated-servers.md) runs the same class. The build puts a small program beside the server that runs your check. Copy all of it to your server machine:

```
my-server                  the server
my-server.auth/            the program that runs your check
my-server.authenticator    tells the server about it
```

The server starts the program for you, and your check can read the environment variables that you set for the server.

If the program can't start, the server says why and lets nobody in.

{% tabs %}
{% tab title="Unity" %}
* **The program doesn't have Unity in it.** If `ValidateClientPayload` calls `UnityEngine`, you get an error when you build (`PCS1100`). `GetClientPayload` can call anything, because it only runs in the game.
* **To keep code out of your players' builds,** put it in `#if UNITY_SERVER`.
* **On Linux,** a check that calls a web service needs OpenSSL and certificates. Ubuntu and Debian servers have them. In a container, run `apt-get install openssl ca-certificates`.
{% endtab %}
{% tab title="Godot" %}
* **The program is a copy of Godot without a window.** It runs your script with your project's autoloads.
* **It has the scripts that your class names,** by class name or by a path written in the code. It doesn't have files whose path you put together while the game runs.
* **The .NET version of Godot can't do this.** Write the check in C# there.
{% endtab %}
{% tab title="Godot C#" %}
* **The program doesn't have Godot in it.** If `ValidateClientPayload` calls Godot, you get an error when you build (`PCS1100`). `GetClientPayload` can call anything, because it only runs in the game.
* **On Linux,** a check that calls a web service needs OpenSSL and certificates. Ubuntu and Debian servers have them. In a container, run `apt-get install openssl ca-certificates`.
{% endtab %}
{% tab title="Three.js" %}
* **The program is Node.** There is no page, so use `window` and `document` only in `getClientPayload`.
* **To keep code out of your page,** put it in `if (import.meta.env.SSR)`.
{% endtab %}
{% tab title="Unreal" %}
* **The program is your project, packaged without a level.** It takes about 350 MB. Unreal builds it in the background and says when it's done.
* **Your check can use subsystems, HTTP requests and timers.** It can use an asset if your class names it in its code or its defaults.
* **To read its log from a Shipping build,** set `bUseLoggingInShipping = true;` in your `.Target.cs`.
* **To build a Linux server on Windows,** install Epic's [cross-compile toolchain](https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine), and Linux in the launcher's options for your engine. Start the server once before you release it, because the build can't try it on Windows.
{% endtab %}
{% endtabs %}

### Use a program of your own

The server can also ask a program that you write in any language:

```sh
my-server --port 7777 --authenticator "node check.mjs"
```

For each player who joins, the server writes one line to the program's input, and reads one line from its output:

| Line | Meaning |
|---|---|
| `check <id> <proof>` | The server asks about a player |
| `purr-auth accept <id> <account>` | Let them in |
| `purr-auth deny <id> <message>` | Refuse them, with a message to show |
| `purr-auth fail <id> ` | The check itself broke. The player can try again |

The proof, the account and the message are in base64. The server puts every other line in its log.

## When the same account joins twice

The new connection takes over the player, even when the match is full. In the match, nobody leaves or joins. The old connection is kicked with the message "Your account joined this match from another connection."

The host's own player can't be taken over. The second one is refused.

To keep the first connection instead, let your login service allow one login at a time, and refuse the second in your check.

## When the match is full

The host checks who a player is before it looks for a free place. So a player can pass your check and still get the reason `Full`.

To know who is in the match, use [the events for joining and leaving](../../simulated-code/events/built-in-events.md), not your check.

## When a player number is reused

When every place has been used once, a new player gets the number of the player who has been away the longest. So use the player number only while that player is in the match:

* **When a player leaves,** remove what belongs to their number, such as a private inventory.
* **When a player joins,** read [`rejoined`](../../simulated-code/events/built-in-events.md#players-who-come-back). It is false for a new player who got an old number, so create new data for them.
* **To keep someone's progress between matches,** store it under their account, on a server of yours.

## After the host leaves

With [host migration](../where-a-match-is-played/when-the-host-leaves.md), the new host checks every player again. The same account gets the same player number, on another computer too. This is also true for the old host:

1. Ana opens a room as player 1, and Ben joins as player 2.
2. Ana loses her connection. Ben is the host now, and still player 2.
3. Ana joins again with the same account. She is player 1 again, and Ben stays the host.

If your game destroyed Ana's character when she left, she doesn't get it back. Only her number is the same.

## Limits

* **The proof** can be up to 4,096 bytes, and a message up to 255 bytes. Each of its two methods can take 30 seconds.
* **The host is checked too.** When you open a room, your own game sends a proof and checks it. If it's refused, the room doesn't open.
* **If your check throws an error,** the player is refused, and the error is in the host's log.
* **A game can't change its account during a match.** To join the same match with another account, start the game again.
* **A player who closes the game without leaving** stays in the match until the [timeout](../settings.md), which is 5 seconds.
* **When players join by address, only the proof is encrypted.** The rest of the match isn't.
* **The check doesn't tell the player who the host is.**

{% tabs %}
{% tab title="Unity" %}
* **With Lion's [`NetworkManager`](../../unity/with-networkmanager.md),** the manager asks your check, unless you gave it an authenticator of its own.
{% endtab %}
{% endtabs %}
