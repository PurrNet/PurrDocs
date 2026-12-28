---
description: Build your match as a server program, start it where players can reach it, and join it.
---

# Dedicated servers

A dedicated server runs the match on a machine you control, with no engine and no player in it. Use one when:

* your game [hides information from players](../hiding-state.md), so no player's machine should hold the whole match
* nobody should be able to end the match by leaving
* you want the match to run on your own hardware

The server is a program built from your game's simulated code. One server can hold several matches.

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, **Tools** builds a level's match as a server program, and a game joins it by its address. The server can't
run your project's authenticator yet, and the names of these tools may still change.
{% endhint %}
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
## Test with a server as you make the game

While you work on the game, the editor can build the server and run it for you:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
1. On your `PurrRunner`, set **Hosting Mode** to **Dedicated Server**.
2. Leave **Editor** on in **Start Server Flags** and in **Start Client Flags**.
3. Press Play. The editor runs the server on this computer while you play, and your game joins it.

Built players on this computer join it too, by their **Client Build** flag. The server starts with the scenes that are open in the editor, and starts over when the game's code changes. If it stops, the Console says why.
{% endtab %}

{% tab title="Godot / Godot C#" %}
1. Set **Project Settings > Cheetah > Hosting Mode** to **Dedicated Server**.
2. In **Project Settings > Cheetah > Testing**, leave **Editor** on in **Start Server Flags** and in **Start Client Flags**.
3. Press Play. The editor runs the server on this computer while you play, and your game joins it.

The server starts over when the game's code changes. If it stops, the Output says why.
{% endtab %}

{% tab title="Unreal" %}
1. Set **Project Settings > Plugins > PurrNet Cheetah > Hosting Mode** to **Dedicated Server**.
2. Under **Testing** there, leave **Editor** on in **Start Server Flags** and in **Start Client Flags**.
3. Press Play. The editor builds the level's server and runs it on this computer while you play, and your game joins it.

The server starts over when the game's code changes. If it stops, the Output Log says why.
{% endtab %}
{% endtabs %}

## 1. Build the server

{% tabs %}
{% tab title="Unity" %}
1. Open **Tools > PurrNet Cheetah > Build Dedicated Server...**.
2. Choose who joins it: **Built players (release)** or **The editor's Play (debug)**. The other kind can't join.
3. To build a Linux server, choose Linux under **Runs on**. This works on any system.

To build from a script or a build machine, see [Build in batch mode](#build-in-batch-mode).
{% endtab %}

{% tab title="Godot / Godot C#" %}
1. Open **Project > Tools > Cheetah: Build Dedicated Server...**.
2. Choose who joins it: exported games or the editor's Play. The other kind can't join.
3. Choose whether it runs on Windows or Linux.
{% endtab %}

{% tab title="Three.js" %}
Build and start it from the project's folder:

```sh
npx purr-server build                 # dist/server/<name>-server
npx purr-server run --port 7777       # builds and starts it, and prints its room
```

The server prints its room on stderr. These builds are joined by pages from `vite dev`. For pages made with `vite build`, add `--release`. See [Build options](#build-options).
{% endtab %}
{% endtabs %}

A Linux server runs on Ubuntu 20.04, Debian 11 and newer, with nothing to install. After you copy it there from Windows, run `chmod +x` on it once.

## Start the server

Start the built program with these options:

* `--port <n>`: the port it listens on.
* `--anonymous`: anyone may make and join matches. You don't need it if your game has an [authenticator](../who-may-join.md), which checks players instead.
* `--udp-only`: direct UDP, with no room on the relay.
* `--one-match`: the server runs a single match, for everybody who connects.

`--help` lists the rest.

{% tabs %}
{% tab title="Three.js" %}
`npx purr-server run` starts it for you. It uses the project's authenticator if you configured one. Otherwise it adds `--anonymous`. Use `--no-anonymous` only if your own C code decides who may join.
{% endtab %}
{% endtabs %}

## Join a match on the server

**With `--one-match`,** everybody joins with the server's address or room, and nothing after it. The first player who connects starts the match.

**Without it,** a server runs many matches, so players say which one:

1. The first player adds `/0` to the server's address. The server makes a new match, and the player's room now names it.
2. Everyone else joins with that room.

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class ServerLobby : MonoBehaviour
{
    public void First() => Session.Connect("203.0.113.5/0", 7777);   // /0 makes a match. PurrRunner.current.room then names it
    public void Others(string room) => Session.Connect(room, 7777);  // the others, with that name
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="server_lobby.gd" %}
```gdscript
extends Node


func first() -> void:
	Session.connect_to("203.0.113.5/0", 7777)       # /0 makes a match. Session.room then names it


func others(room: String) -> void:
	Session.connect_to(room, 7777)                  # the others, with that name
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="ServerLobby.cs" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class ServerLobby : Node
{
    public void First() => Session.ConnectTo("203.0.113.5/0", 7777);   // /0 makes a match. Session.Room then names it
    public void Others(string room) => Session.ConnectTo(room, 7777);  // the others, with that name
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="server_lobby.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

export function first(serverRoom: string) {
    Session.join(`${serverRoom}/0`);                // the room the server printed. /0 makes a match: Session.room then names it
}

export function others(room: string) {
    Session.join(room);                             // the others, with that name
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

A join without `/<match>` at the end gets no match, unless the server runs with `--one-match`.

{% tabs %}
{% tab title="Unity" %}
`--connect 203.0.113.5:7777/0` in `PurrRunner.arguments` does the same as the first call.

You can call `Session.Connect` even when the project has a Lion `NetworkManager` waiting to start. The server itself runs without Unity or Lion.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Leave Godot's UDP (`godot_network`) off to join a server. It is for matches between players.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Try it on your own machine

For a game without an authenticator, start the server with `--port 7777 --anonymous --udp-only --frames 200000`.

1. Start one built player with `-batchmode -nographics`, and have it call `Session.Connect("127.0.0.1/0", 7777)` once.
2. Wait until `PurrRunner.current.room` is not empty. Pass that **exact string** to the second player's `Session.Connect(room, 7777)`. Sending `/0` again would create another match.
3. Check that each player sees the other's input.

Give each wait a deadline. The frame limit counts server updates, not time, so keep a separate wall-clock deadline too.
{% endtab %}

{% tab title="Three.js" %}
## Try it on your own machine

[Testing your game](../../testing/README.md) shows how to join a local dedicated server from two pages.

To stop the server after a while, set `PURR_HIDDEN=1` and pass `--frames <n>` to the launcher or to the program. It counts server loop updates, idle ones too. To stop after a specific match tick, check the tick in your test and keep a separate timeout.
{% endtab %}
{% endtabs %}

## Details

* **Rebuild both sides together.** A change to simulated code or settings needs a new server and new players.
* **The server takes one kind of build.** The other kind is refused as a different simulation. See [Fix a refused join](../refused-joins.md).
* **With an authenticator,** the server ships with a small program beside it that runs your check. See [On a dedicated server](../who-may-join.md#on-a-dedicated-server).

{% tabs %}
{% tab title="Unity" %}
* **Tick rate.** The server uses the **Tick Rate** of your build's scenes ([The tick rate](../settings.md#the-tick-rate)). Start it with `--tick-rate <n>` to run at another.

### Build in batch mode

```powershell
Unity.exe -batchmode -nographics -quit -projectPath <path> `
  -executeMethod PurrNet.Cheetah.Editor.PurrServerBuild.Batch `
  -purr-server-out <path/to/server> [-purr-server-debug] [-purr-server-linux]
```

If your build tool can only run a static editor method, put the call in an editor script. For a Windows release server, call `PurrNet.Cheetah.Editor.PurrServerBuild.Build("Builds/Server/Game", true, false, out var error)`. The first boolean selects a release build and the second a Linux target. If the call returns false, log `error` and exit the batch with a nonzero code.
{% endtab %}

{% tab title="Three.js" %}
### Build options

* **Match the page.** For pages made with `vite build`, use `--release` to keep the server's symbols, or `--distribution` to strip them. For `vite dev`, leave out both flags.
* **Linux.** `--linux` builds a Linux server on any system.
* **Settings.** The build reads `tickRate`, `maxPlayers`, `title` and the authenticator from the production Vite configuration. Options on the command line override them. Keep the simulation settings the same as the page's.
* **Output folder.** By default, Vite clears `dist` on each page build, `dist/server` included. To rebuild either side on its own, use `npx purr-server build --release --out server-build`. Publish only the page's `dist` folder, so no server files are on your site.
* **Local relay.** Pass `--relay <url>` to `npx purr-server run`. If you start the built program directly, set its `PURR_RELAY` environment variable to that URL.

### Several Cheetah installations

The page and the server must be built by the same `purr`. Set `PURR_COMMAND` to the absolute path of the same executable in every shell that builds either one.

To pin it explicitly on Windows, use `purr({ purr: "D:/tools/purr/bin/purr.exe" })` in the Vite plugins list, and run `npx purr-server build --purr "D:/tools/purr/bin/purr.exe" --release --out server-build`.

If either build fails, stop before you launch the server. An executable left from an earlier build can still start, and it will reject the new page as a different simulation.
{% endtab %}
{% endtabs %}

## Next

* [Choose who can join](../who-may-join.md): check players before the server lets them in.
* [Hide information from players](../hiding-state.md): keep secrets on the server.
