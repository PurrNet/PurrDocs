---
description: Build your match as a server program with no engine in it, start it where players can reach it, and join it.
---

# Dedicated servers

A dedicated server runs the match with no engine and no player in it, on a machine your players can reach. No player is
the host, so no player's machine holds the whole match. Use one when a game hides state from players (see
[Hiding state from players](../hiding-state.md)), when nobody should be able to end the match by leaving, or when you
want the match to run on hardware you control.

The server is a program built from your game's simulated code. One server can hold several matches: the first player
asks it for a new match, and the others join that match by name.

## Build the server

{% tabs %}
{% tab title="Unity" %}
The server runs without Unity or Lion. Clients connect to it directly with `Session.Connect`, even when their
project has a `NetworkManager` waiting to start.

Build it with **Tools > PurrNet Cheetah > Build Dedicated Server...**. In that window:

* Choose whether **Built players (release)** or **The editor's Play (debug)** join it. The other kind is refused.
* Choose Linux under **Runs on** to build a Linux server, on any system.

You can also build it in batch mode:

```powershell
Unity.exe -batchmode -nographics -quit -projectPath <path> `
  -executeMethod PurrNet.Cheetah.Editor.PurrServerBuild.Batch `
  -purr-server-out <path/to/server> [-purr-server-debug] [-purr-server-linux]
```

If your build tool can only run a static editor method, put the call in an editor script. For a Windows release
server, call `PurrNet.Cheetah.Editor.PurrServerBuild.Build("Builds/Server/Game", true, false, out var error)`. The two
booleans select a release build and a Linux target. If the call returns false, log `error` and exit the batch with a
nonzero code.

The server ticks at the **Tick Rate** of your build's scenes ([The tick rate](../settings.md#the-tick-rate)). Start it
with `--tick-rate <n>` to run at another.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Build it with **Project > Tools > Cheetah: Build Dedicated Server...**. In the dialog, choose whether exported games or
the editor's Play join it (the other kind is refused), and whether it runs on Windows or Linux.
{% endtab %}

{% tab title="Three.js" %}
Build and start it from the project's folder:

```sh
npx purr-server build                 # dist/server/<name>-server
npx purr-server run --port 7777       # builds and starts it, and prints its room
```

By default, Vite clears `dist` on each page build, `dist/server` included, and you don't want server files in the
published site anyway. To rebuild either side on its own, use `npx purr-server build --release --out server-build` and
publish only the page's `dist` folder. Rebuild both sides after you change simulated code or settings.

* For pages made with `vite build`, use `--release` to keep the server's symbols, or `--distribution` to strip them.
  For `vite dev`, leave out both flags.
* `--linux` builds a Linux server on any system.
* The server prints its room on stderr.

The server build reads the production Vite configuration, including `tickRate`, `maxPlayers`, `title` and the
authenticator. Options you give on the command line override those values. Keep the simulation settings the same as
the page's.

**Several Cheetah installations.** Set `PURR_COMMAND` to the absolute path of the same executable in every shell that
builds the page or the server. To pin it explicitly on Windows, use `purr({ purr: "D:/tools/purr/bin/purr.exe" })` in
the Vite plugins list, and run
`npx purr-server build --purr "D:/tools/purr/bin/purr.exe" --release --out server-build`. If either build fails, stop
before you launch the server: an executable left over from an earlier build can still start, and it will reject the new
page as a different simulation.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, **Tools** builds a level's match as a server program, and a game joins it by its address. The server can't
run your project's authenticator yet, and the names of these tools may still change.
{% endhint %}
{% endtab %}
{% endtabs %}

A Linux server can be built on any system. It runs on Ubuntu 20.04, Debian 11 and newer, with nothing to install. After
copying it there from Windows, run `chmod +x` on it once.

## Start the server

Start the built executable with these options:

* `--port <n>`: the port it listens on.
* `--anonymous`: anyone may make and join matches. A game with an [authenticator](../who-may-join.md) checks players
  instead, and doesn't need it.
* `--udp-only`: direct UDP, with no room on the relay.

`--help` lists the rest.

{% tabs %}
{% tab title="Three.js" %}
With the launcher, `npx purr-server run` uses the project's authenticator if you configured one. Otherwise it passes
`--anonymous` to the executable for you. Use `--no-anonymous` only if your own C code handles admission.

For a local relay, pass `--relay <url>` to `npx purr-server run`. When you start the built executable directly, set its
`PURR_RELAY` environment variable to that URL instead.
{% endtab %}
{% endtabs %}

A server built with an authenticator ships with a small program beside it that runs your check. See
[On a dedicated server](../who-may-join.md#on-a-dedicated-server).

## Join a match on the server

The first player asks the server for a new match by adding `/0` to its address. The server makes one, and the room
this player is then in names it. Everyone else joins that match by that room.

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

A join without `/<match>` at the end gets no match.

{% tabs %}
{% tab title="Unity" %}
`--connect 203.0.113.5:7777/0` in `PurrRunner.arguments` does the same as the first call.
{% endtab %}

{% tab title="Godot / Godot C#" %}
Leave Godot's UDP (`godot_network`) off to join a server: it is for matches between players.
{% endtab %}
{% endtabs %}

## Try it on your own machine

{% tabs %}
{% tab title="Unity" %}
For a game without an authenticator, start the server with `--port 7777 --anonymous --udp-only --frames 200000`.

1. Start one built player with `-batchmode -nographics`, and have it call `Session.Connect("127.0.0.1/0", 7777)` once.
2. Wait until `PurrRunner.current.room` is not empty, and pass that **exact string** to the second player's
   `Session.Connect(room, 7777)`. Sending `/0` again would create another match.
3. Check that each player sees the other's input.

Give each wait a deadline. The frame limit counts server updates, not time, so keep a separate wall-clock deadline
too.
{% endtab %}

{% tab title="Three.js" %}
With `PURR_HIDDEN=1`, pass `--frames <n>` to the launcher or to the executable. It counts server loop updates,
including idle ones. To stop after a specific match tick, check the tick in your test and keep a separate timeout.

[Testing your game](../../testing/README.md) shows how to join a local dedicated server from two pages.
{% endtab %}
{% endtabs %}

## Good to know

* **The server only takes one kind of build.** It is joined by the kind of build you picked when building it (release
  players or the editor's Play). The other kind is refused as a different simulation: see
  [When a join is refused](../refused-joins.md).
* **Rebuild both sides together.** A change to simulated code or settings needs a new server and new players.
