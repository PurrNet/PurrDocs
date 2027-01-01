---
description: Run many matches on one dedicated server, build the server from a command line, and see its other options.
---

# More about dedicated servers

[Dedicated servers](../dedicated-servers.md) shows how to build a server, start it and join it.

## Run many matches on one server

Without `--one-match`, a server runs as many matches as players ask for. The first player adds `/0` to the address, and gets a new match with a name of its own. The others join with that name:

{% tabs %}
{% tab title="Unity" %}
{% code title="ServerMenu.cs" %}
```csharp
public class ServerMenu : MonoBehaviour
{
    public Text line;

    public async void NewMatch()
    {
        var result = await Session.ConnectAsync("203.0.113.5/0");
        line.text = result.ok ? "Match: " + result.room : result.message;
    }

    public async void JoinMatch(string match)
    {
        var result = await Session.ConnectAsync(match);
        line.text = result.ok ? "Joined" : result.message;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="server_menu.gd" %}
```gdscript
extends Control

@onready var line := $Line as Label


func new_match() -> void:
	var result := await Session.connect_to_async("203.0.113.5/0")
	line.text = "Match: " + result.room if result.ok else result.message


func join_match(match_name: String) -> void:
	var result := await Session.connect_to_async(match_name)
	line.text = "Joined" if result.ok else result.message
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="ServerMenu.cs" %}
```csharp
public partial class ServerMenu : Control
{
    Label Line => GetNode<Label>("Line");

    public async void NewMatch()
    {
        var result = await Session.ConnectToAsync("203.0.113.5/0");
        Line.Text = result.Ok ? "Match: " + result.Room : result.Message;
    }

    public async void JoinMatch(string match)
    {
        var result = await Session.ConnectToAsync(match);
        Line.Text = result.Ok ? "Joined" : result.Message;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="server_menu.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

/** `server` is the code that the server printed. */
export async function newMatch(server: string): Promise<string> {
    const result = await Session.join(server + "/0");
    return result.ok ? "Match: " + result.room : result.message;
}

export async function joinMatch(match: string): Promise<string> {
    const result = await Session.join(match);
    return result.ok ? "Joined" : result.message;
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
```cpp
Match()->ConnectTo(TEXT("203.0.113.5/0"));   // a new match, which GetRoom() then names
Match()->ConnectTo(Name);                    // the others, with that name
```
{% endtab %}
{% endtabs %}

Send the name to the other players yourself, for example through your lobby.

{% tabs %}
{% tab title="Unity" %}
## Build it from a command line

```powershell
Unity.exe -batchmode -nographics -quit -projectPath <path> `
  -executeMethod PurrNet.Cheetah.Editor.PurrServerBuild.Batch `
  -purr-server-out <path/to/server> [-purr-server-debug] [-purr-server-linux]
```

* **`-purr-server-linux`** builds a Linux server.
* **`-purr-server-debug`** builds a server that the editor and Development Builds can join.

From an editor script of your own:

```csharp
using PurrNet.Cheetah.Editor;

// true: for built games. false: not for Linux
if (!PurrServerBuild.Build("Builds/Server/Game", true, false, out var error))
    Debug.LogError(error);
```
{% endtab %}
{% tab title="Three.js" %}
## Build it on a build machine

```sh
npx purr-server build --release --linux --out server-build
```
{% endtab %}
{% tab title="Unreal" %}
## Build it from a command line

```powershell
UnrealEditor-Cmd.exe <project>.uproject -run=PurrServer `
  -Map=/Game/Maps/Arena -Out=<path/to/server> [-Play] [-Linux]
```

* **`-Linux`** builds a Linux server.
* **`-Play`** builds a server that the editor can join.
{% endtab %}
{% endtabs %}

## Options of the server

| Option | What it does |
|---|---|
| `--port <n>` | The port it listens on. 7777 if you leave it out |
| `--one-match` | Everyone who joins plays in the same match |
| `--max-matches <n>` | How many matches it runs at the same time |
| `--max-connections <n>` | How many players can be connected |
| `--tick-rate <n>` | Runs its matches at another [tick rate](../../settings.md#the-tick-rate) than your game's setting |
| `--timeout <n>` | Seconds without an answer before a player is dropped |
| `--udp-only` | Players join by address only. Without it, the server also opens a room on PurrNet's relay |
| `--anonymous` | Anyone can join |
| `--authenticator <command>` | Your own program that [checks who joins](../../who-may-join/details.md#use-a-program-of-your-own) |
| `--record-matches <folder>` | Saves a recording of each match |
| `--help` | Lists every option |

{% tabs %}
{% tab title="Three.js" %}
`npx purr-server run --port 7777` builds the server and starts it in one step. It runs many matches, so players join with `/0`.

The server reads `tickRate`, `maxPlayers`, `title` and `authenticator` from `vite.config.ts`, as your page does.

## If you have several versions of Cheetah

The page and the server must be built by the same `purr`. Set the environment variable `PURR_COMMAND` to its path wherever you build either one:

```sh
PURR_COMMAND="D:/tools/purr/bin/purr.exe" npx purr-server build
```
{% endtab %}
{% tab title="Unity" %}
**Does your project use Lion's `NetworkManager`?** Join the server with `Session.ConnectAsync` all the same. The server doesn't use Lion.
{% endtab %}
{% tab title="Godot / Godot C#" %}
**Do you use `godot_network`?** Turn it off to join a server. It's only for matches between players.
{% endtab %}
{% endtabs %}
