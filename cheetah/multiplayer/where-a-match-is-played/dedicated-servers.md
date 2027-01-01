---
description: Run the match as a small server program on your own machine, and let players join it by its address.
---

# Dedicated servers

A dedicated server runs the match on a machine of yours, with no player on it. Nobody can end the match by leaving, and no player's computer holds secrets, such as the cards of the other players.

{% tabs %}
{% tab title="Unity" %}
The server is a small program of its own. It doesn't need Unity.

## Try it in the editor

1. On your runner, set **Hosting Mode** to **Dedicated Server**.
2. Press **Play**. The editor builds the server, runs it on your computer and joins it.

You don't need more than this while you work on the game. When your code changes, the server starts again with it.

## Build the server

1. Open **Tools > PurrNet Cheetah > Build Dedicated Server...**.
2. In **Runs on**, pick your server machine's system. You can build a Linux server on any computer.
3. In **Output**, pick a folder of its own, and press **Build**.
{% endtab %}
{% tab title="Godot / Godot C#" %}
The server is a small program of its own. It doesn't need Godot.

## Try it in the editor

1. Set **Project Settings > Cheetah > Hosting Mode** to **Dedicated Server**.
2. Press **Play**. The editor builds the server, runs it on your computer and joins it.

You don't need more than this while you work on the game. When your code changes, the server starts again with it.

## Build the server

1. Open **Project > Tools > Cheetah: Build Dedicated Server...**.
2. In **Runs on**, pick your server machine's system. You can build a Linux server on any computer.
3. Pick a folder of its own, and save.
{% endtab %}
{% tab title="Three.js" %}
## Build the server

Run this in your project's folder:

```sh
npx purr-server build
```

The server is now in `dist/server`. Pages from `npm run dev` can join it. For the pages of `npm run build`, add `--release`. To build a Linux server on any computer, add `--linux`.
{% endtab %}
{% tab title="Unreal" %}
The server is a small program of its own. It doesn't need Unreal.

## Try it in the editor

1. Set **Project Settings > Plugins > PurrNet Cheetah > Hosting Mode** to **Dedicated Server**.
2. Press **Play**. The editor builds the server, runs it on your computer and joins it.

You don't need more than this while you work on the game. When your code changes, the server starts again with it.

## Build the server

1. Open the level that the server runs.
2. Choose **Tools > PurrNet > Build Dedicated Server > For Packaged Games...**. For a Linux server, pick the entry with **on Linux**.
3. Pick a folder of its own, and save.
{% endtab %}
{% endtabs %}

## Start the server

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
Copy the whole folder to your server machine and start the program:

```sh
chmod +x my-game-server
./my-game-server --port 7777 --one-match --udp-only --anonymous
```

| Option | What it does |
|---|---|
| `--port` | The UDP port that players connect to. Open it in the machine's firewall |
| `--one-match` | Everyone who joins plays in the same match |
| `--udp-only` | Players join by address, without PurrNet's relay |
| `--anonymous` | Anyone can join. Leave it out if your game [checks who joins](../who-may-join.md) |

`--help` lists the rest. On Windows, you don't need `chmod`.
{% endtab %}
{% tab title="Three.js" %}
Start the program in `dist/server`. It has your project's name:

```sh
dist/server/my-game-server --one-match --anonymous
```

It prints its room code, such as `purr: server room K7QF2M`.

* **`--one-match`**: everyone who joins plays in the same match.
* **`--anonymous`**: anyone can join. Leave it out if your game [checks who joins](../who-may-join.md).

`--help` lists the rest.
{% endtab %}
{% endtabs %}

## Join it

{% tabs %}
{% tab title="Unity" %}
In your menu, join by the server's address:

```csharp
var result = await Session.ConnectAsync("203.0.113.5");
```

If you use another port than 7777, add it: `Session.ConnectAsync("203.0.113.5", 9000)`.

**No menu?** Set **Address** on your runner to the server's address. Your built game then joins the server when it starts.
{% endtab %}
{% tab title="Godot" %}
In your menu, join by the server's address:

```gdscript
var result := await Session.connect_to_async("203.0.113.5")
```

If you use another port than 7777, add it: `Session.connect_to_async("203.0.113.5", 9000)`.

**No menu?** Set **Server Address** in **Project Settings > Cheetah > Testing** to the server's address. Your exported game then joins the server when it starts.
{% endtab %}
{% tab title="Godot C#" %}
In your menu, join by the server's address:

```csharp
var result = await Session.ConnectToAsync("203.0.113.5");
```

If you use another port than 7777, add it: `Session.ConnectToAsync("203.0.113.5", 9000)`.

**No menu?** Set **Server Address** in **Project Settings > Cheetah > Testing** to the server's address. Your exported game then joins the server when it starts.
{% endtab %}
{% tab title="Three.js" %}
Set the hosting mode when you load the game, and join with the code that the server printed:

```ts
await Simulation.load(game, { hosting: "dedicated-server" });
const result = await Session.join("K7QF2M");
```
{% endtab %}
{% tab title="Unreal" %}
In a Blueprint, use **Connect To Match** with the server's **Address**. In C++, with the [menu's](../where-a-match-is-played.md#write-your-own-menu) `Match()`:

```cpp
Match()->ConnectTo(TEXT("203.0.113.5"));
```

If you use another port than 7777, add it: `ConnectTo(TEXT("203.0.113.5"), 9000)`.

**No menu?** Set **Server Address**, below **Start Client Flags** in the same settings, to the server's address. Your packaged game then joins the server when it starts.
{% endtab %}
{% endtabs %}

## Good to know

* **Update the server and the game together.** After you change simulated code or a setting, build both again. Otherwise [the join is refused](../refused-joins.md).

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* **The editor can't join the server you built,** because it's a server for built games. To build one for the editor, change **Joined by**.
* **Linux servers** need Ubuntu 20.04, Debian 11 or newer. You don't install anything on them.
{% endtab %}
{% tab title="Three.js" %}
* **For a released game,** [link your project](link-your-project.md) and give its public key to the server too, in the environment variable `PURR_PROJECT_KEY`.
* **`npm run build` clears `dist`,** and the server in it. To keep the server elsewhere, build it with `--out server-build`.
* **Linux servers** need Ubuntu 20.04, Debian 11 or newer. You don't install anything on them.
{% endtab %}
{% tab title="Unreal" %}
* **The editor can't join the server you built,** because it's a server for packaged games. To build one for the editor, choose **For Play in the Editor...**.
* **A server runs one level.** A game joins it while that level plays.
* **Linux servers** need Ubuntu 20.04, Debian 11 or newer. You don't install anything on them.
{% endtab %}
{% endtabs %}

## Next

* [More about dedicated servers](dedicated-servers/details.md): run many matches on one server, or build it from a command line.
* [Choose who can join](../who-may-join.md): check players before the server lets them in.
* [Hide information from players](../hiding-state.md): keep secrets on the server.
