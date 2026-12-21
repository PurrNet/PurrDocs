---
description: Let only the players you choose into a match, with an authenticator that checks a Steam account, a login or a password.
---

# Who may join a match

Out of the box, anyone who has your game can join a match. To let in only people you know (a Steam account, a login
on your site, a password), you write an **authenticator**: one class with two halves.

* The **joining machine** makes a proof of who the player is.
* The **machine that hosts** checks that proof, and returns the player's account, or the reason they can't join.

You keep joining matches the same way as before. The proof is sent for you, and a player is only in the match once the
check has accepted them.

## An authenticator for Steam

This check asks Steam's web API whether a player's ticket is real, and uses their Steam ID as the account:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System;
using System.Net.Http;
using System.Text.RegularExpressions;
using System.Threading.Tasks;

[assembly: Settings(authenticator = typeof(SteamAuth))]          // once, in any script

public class SteamAuth : MatchAuthenticator<string>
{
    static readonly HttpClient http = new HttpClient();

    // On the machine that joins
    protected override Task<string> GetClientPayload() => SteamTickets.ForWebApi("mygame");

    // On the machine that hosts
    protected override async Task<AuthenticationResult> ValidateClientPayload(string ticket)
    {
        var key = Environment.GetEnvironmentVariable("STEAM_KEY");
        var answer = await http.GetStringAsync("https://api.steampowered.com/ISteamUserAuth/AuthenticateUserTicket/v1/" +
            $"?key={key}&appid=480&identity=mygame&ticket={Uri.EscapeDataString(ticket)}");
        var player = Regex.Match(answer, "\"steamid\":\\s*\"(\\d+)\"");
        return player.Success ? AuthenticationResult.Accept(player.Groups[1].Value) : AuthenticationResult.Deny("Steam didn't recognise you.");
    }
}
```

The `[assembly: Settings(authenticator = ...)]` line turns the check on.

`SteamTickets.ForWebApi` is your own helper: with Facepunch.Steamworks, it is
`SteamUser.GetAuthTicketForWebApiAsync(identity)`, with its bytes as hexadecimal text. If `GetClientPayload` throws,
the join ends, and the exception's message is what the player reads.
{% endtab %}

{% tab title="Godot" %}
{% code title="steam_auth.gd" %}
```gdscript
class_name SteamAuth
extends MatchAuthenticator


# On the machine that joins
func get_client_payload() -> String:
	var ticket := await SteamTickets.for_web_api("mygame")
	if ticket == "":
		error = "Start Steam, then join."    # what the player reads
	return ticket


# On the machine that hosts
func validate_client_payload(ticket: String) -> AuthenticationResult:
	var http := HTTPRequest.new()
	(Engine.get_main_loop() as SceneTree).root.add_child(http)
	http.request("https://api.steampowered.com/ISteamUserAuth/AuthenticateUserTicket/v1/?key=%s&appid=480&identity=mygame&ticket=%s"
			% [OS.get_environment("STEAM_KEY"), ticket.uri_encode()])
	var answer: Array = await http.request_completed
	http.queue_free()
	var found := RegEx.create_from_string("\"steamid\":\\s*\"(\\d+)\"").search((answer[3] as PackedByteArray).get_string_from_utf8())
	return AuthenticationResult.accept(found.get_string(1)) if found else AuthenticationResult.deny("Steam didn't recognise you.")
```
{% endcode %}

To turn the check on, name the script in **Project Settings > Cheetah > Authenticator**
(`cheetah/authenticator="res://steam_auth.gd"`).

`SteamTickets.for_web_api` is your own helper: with GodotSteam, it is `Steam.getAuthTicketForWebApi(identity)` and the
signal that answers it. Setting `error` on the joining side gives the player a message to read.
{% endtab %}

{% tab title="Godot C#" %}
```csharp
using System;
using System.Net.Http;
using System.Text.RegularExpressions;
using System.Threading.Tasks;
using PurrNet.Cheetah;

[assembly: Settings(authenticator = typeof(SteamAuth))]          // once, in any script

public class SteamAuth : MatchAuthenticator<string>
{
    static readonly HttpClient http = new HttpClient();

    // On the machine that joins
    protected override Task<string> GetClientPayload() => SteamTickets.ForWebApi("mygame");

    // On the machine that hosts
    protected override async Task<AuthenticationResult> ValidateClientPayload(string ticket)
    {
        var key = System.Environment.GetEnvironmentVariable("STEAM_KEY");
        var answer = await http.GetStringAsync("https://api.steampowered.com/ISteamUserAuth/AuthenticateUserTicket/v1/" +
            $"?key={key}&appid=480&identity=mygame&ticket={Uri.EscapeDataString(ticket)}");
        var player = Regex.Match(answer, "\"steamid\":\\s*\"(\\d+)\"");
        return player.Success ? AuthenticationResult.Accept(player.Groups[1].Value) : AuthenticationResult.Deny("Steam didn't recognise you.");
    }
}
```

The `[assembly: Settings(authenticator = ...)]` line turns the check on.

`SteamTickets.ForWebApi` is your own helper: with Facepunch.Steamworks, it is
`SteamUser.GetAuthTicketForWebApiAsync(identity)`, with its bytes as hexadecimal text. If `GetClientPayload` throws,
the join ends, and the exception's message is what the player reads.
{% endtab %}

{% tab title="Three.js" %}
A browser has no Steam, so this check uses your site's own login instead:

{% code title="auth.ts" %}
```ts
import { AuthenticationResult, MatchAuthenticator } from "@purrnet/cheetah";

export class LoginAuth extends MatchAuthenticator<string> {
    // On the page that joins: a browser has no Steam, so your site's own login
    getClientPayload(): string {
        const token = localStorage.getItem("login");
        if (!token) throw new Error("Sign in, then join.");      // what the player reads
        return token;
    }

    // On the machine that hosts
    async validateClientPayload(token: string): Promise<AuthenticationResult> {
        const answer = await fetch("https://login.example.com/me", { headers: { authorization: `Bearer ${token}` } });
        if (!answer.ok) return AuthenticationResult.deny("Sign in again.");
        return AuthenticationResult.accept((await answer.json()).id);
    }
}
```
{% endcode %}

To turn the check on, name the module in `vite.config.ts`:

```ts
export default defineConfig({ plugins: [purr({ authenticator: "./src/auth.ts" })] });
```
{% endtab %}
{% endtabs %}

## How the check works

* **The account is who the player is.** It must be unique to the player and never change, like a Steam ID. Someone who
  comes back with the same account gets the same player ID, as long as the match still holds their slot.
* **Don't trust the proof** until you've checked it. Anyone can send anything.
* **Each half may take its time**, up to 30 seconds. The proof can be up to 4,096 bytes, and it travels encrypted.
* **If the check throws**, the player is refused, and the error goes in the host's log.
* **The host checks itself too.** When you open a room with an authenticator, your own player makes a proof and your
  game checks it locally before anyone can join. If it is refused, you hear a denied disconnect with the reason, your
  solo match keeps running, and you can try again. Without an authenticator, opening skips this step.

{% tabs %}
{% tab title="Unity" %}
On Lion's `NetworkManager`, it is Lion that asks, before it gives the player a `PlayerID`. Cheetah gives the manager
this check by itself, unless you put an authenticator of your own on it. There, the host's own player is asked too.

On a player host, `ValidateClientPayload` runs on the game's main thread, between frames, as a coroutine would. It may
read the game's objects and call Unity. A check that waits for something should `await` it: a blocking call stops
the game's frames until it returns.
{% endtab %}
{% endtabs %}

## What the host can see

The check runs on the machine that hosts. **When a player hosts, they have your check's code and everything in it.**
So a key that must stay secret, like Steam's publisher key above, belongs on a server you run. Set it in that server's
environment, and never write it in the script. For matches that players host, use a check that needs no key.

### A room password

Because the check runs inside the host's game, it can read what the game holds, such as a password the host typed for
the room. In this example, each machine keeps an id of its own as the account, and the joining machine sends it along
with the password the player was given:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System;
using System.Threading.Tasks;
using UnityEngine;

[assembly: Settings(authenticator = typeof(RoomPassword))]          // once, in any script

public class Entry
{
    public string player;      // this machine's own id
    public string password;    // what the player typed to join
}

public class RoomPassword : MatchAuthenticator<Entry>
{
    public static string password = "";    // your menu sets it: the room's on the host, the one typed on a joining machine

    // On the machine that joins
    protected override Task<Entry> GetClientPayload()
    {
        if (!PlayerPrefs.HasKey("player")) PlayerPrefs.SetString("player", Guid.NewGuid().ToString());
        return Task.FromResult(new Entry { player = PlayerPrefs.GetString("player"), password = password });
    }

    // On the machine that hosts: the player's game, with the password they gave the room
    protected override Task<AuthenticationResult> ValidateClientPayload(Entry entry) =>
        Task.FromResult(!string.IsNullOrEmpty(entry.player) && entry.password == password
            ? AuthenticationResult.Accept(entry.player)
            : AuthenticationResult.Deny("Wrong password."));
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="room_password.gd" %}
```gdscript
class_name RoomPassword
extends MatchAuthenticator

static var password := ""    # your menu sets it: the room's on the host, the one typed on a joining machine


# On the machine that joins
func get_client_payload() -> String:
	var saved := ConfigFile.new()
	saved.load("user://player.cfg")
	if not saved.has_section_key("player", "id"):
		saved.set_value("player", "id", "%08x%08x" % [randi(), randi()])
		saved.save("user://player.cfg")
	return JSON.stringify({ "player": saved.get_value("player", "id"), "password": password })


# On the machine that hosts: the player's game, with the password they gave the room
func validate_client_payload(payload: String) -> AuthenticationResult:
	var entry = JSON.parse_string(payload)
	if entry is Dictionary and entry.get("player") is String and entry.player != "" and entry.get("password") == password:
		return AuthenticationResult.accept(entry.player)
	return AuthenticationResult.deny("Wrong password.")
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
```csharp
using System;
using System.Threading.Tasks;
using Godot;
using PurrNet.Cheetah;

[assembly: Settings(authenticator = typeof(RoomPassword))]          // once, in any script

public class Entry
{
    public string player;      // this machine's own id
    public string password;    // what the player typed to join
}

public class RoomPassword : MatchAuthenticator<Entry>
{
    public static string password = "";    // your menu sets it: the room's on the host, the one typed on a joining machine

    // On the machine that joins
    protected override Task<Entry> GetClientPayload()
    {
        var saved = new ConfigFile();
        saved.Load("user://player.cfg");
        if (!saved.HasSectionKey("player", "id"))
        {
            saved.SetValue("player", "id", Guid.NewGuid().ToString());
            saved.Save("user://player.cfg");
        }
        return Task.FromResult(new Entry { player = saved.GetValue("player", "id").AsString(), password = password });
    }

    // On the machine that hosts: the player's game, with the password they gave the room
    protected override Task<AuthenticationResult> ValidateClientPayload(Entry entry) =>
        Task.FromResult(!string.IsNullOrEmpty(entry.player) && entry.password == password
            ? AuthenticationResult.Accept(entry.player)
            : AuthenticationResult.Deny("Wrong password."));
}
```
{% endtab %}

{% tab title="Three.js" %}
{% code title="auth.ts" %}
```ts
import { AuthenticationResult, MatchAuthenticator } from "@purrnet/cheetah";

// Your menu sets it: the room's on the host, the one typed on a joining page
export const room = { password: "" };

interface Entry {
    player: string;      // this browser's own id
    password: string;    // what the player typed to join
}

export class RoomPassword extends MatchAuthenticator<Entry> {
    // On the page that joins
    getClientPayload(): Entry {
        let player = localStorage.getItem("player");
        if (!player) localStorage.setItem("player", (player = crypto.randomUUID()));
        return { player, password: room.password };
    }

    // On the machine that hosts: the player's page, with the password they gave the room
    validateClientPayload(entry: Entry): AuthenticationResult {
        return typeof entry?.player === "string" && entry.player !== "" && entry.password === room.password
            ? AuthenticationResult.accept(entry.player)
            : AuthenticationResult.deny("Wrong password.");
    }
}
```
{% endcode %}

Tabs on the same origin normally share `localStorage`, so they send the same id here. Test separate players in
separate browser profiles.

An invite URL with `?join=` starts the join during `Simulation.load`. Set the password and register
`Session.onDisconnected` before loading. The invite already asks for a join, so skip `Session.join`.
{% endtab %}
{% endtabs %}

* The password travels encrypted, to the host alone.
* The password only proves that someone knows the password. Anyone who also knows another player's id can take over
  that player's live connection. For a verified identity, use the account returned by a trusted login service.

## On a dedicated server

A [dedicated server](where-a-match-is-played/dedicated-servers.md) runs the same class. The server has no engine in
it, so the build puts a small program beside it that does, and the server starts that program by itself:

```
my-server(.exe)
my-server.auth/            the program: ship it with the server
my-server.authenticator    names it
```

A server built for Linux gets the Linux version of that program, whatever system you build on. The first build
downloads it once. On the Linux machine, `chmod +x my-server` is still all you do.

Environment variables you give the server reach your check. A server built without an authenticator says so and stops,
unless you start the executable with `--anonymous` to let anyone in.

{% tabs %}
{% tab title="Unity" %}
The program is .NET (about 72 MB), with no Unity in it. The build refuses a check that calls `UnityEngine`, and names
the line (`PCS1100`). `GetClientPayload` may call anything, because it only runs in the game. Code under
`#if UNITY_SERVER` is only in the server's copy, so no player's build carries it.

On Linux, a check that calls a web service needs the machine's OpenSSL and certificates. Ubuntu and Debian servers
have them. In a bare container, run `apt-get install openssl ca-certificates`.
{% endtab %}

{% tab title="Godot" %}
The program is a copy of the Godot that builds the server (about 170 MB), running your script with no window and with
the project's autoloads. It gets the scripts your authenticator names by class or by a literal path. A file it only
finds through a path built at run time isn't copied.

A Godot with .NET can't be copied this way: write the authenticator in C# there.
{% endtab %}

{% tab title="Godot C#" %}
The program is .NET (about 72 MB), with no Godot in it. The build refuses a check that calls `Godot`, and names the
line (`PCS1100`). `GetClientPayload` may call anything, because it only runs in the game.

On Linux, a check that calls a web service needs the machine's OpenSSL and certificates. Ubuntu and Debian servers
have them. In a bare container, run `apt-get install openssl ca-certificates`.
{% endtab %}

{% tab title="Three.js" %}
The program is Node (about 90 MB) with your module as one file. `npx purr-server build` reads the authenticator from
`vite.config.ts`. There's no page on the server, so keep `window` and `document` inside `getClientPayload`. Code under
`if (import.meta.env.SSR)` is only in the server's copy, so a page never carries it.

The `npx purr-server run` launcher adds `--anonymous` for you when there is no authenticator, so leave it out there.
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
In Unreal, a match your game hosts checks who joins, but a dedicated server can't run the authenticator yet. The names
may still change.
{% endhint %}
{% endtab %}
{% endtabs %}

## Show why a join failed

When a machine leaves a match, is removed from it or can't join it, your menu can show why:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet.Cheetah;
using UnityEngine;

public class Menu : MonoBehaviour
{
    public UnityEngine.UI.Text why;

    void OnEnable() => Session.Disconnected += Gone;
    void OnDisable() => Session.Disconnected -= Gone;

    void Gone(DisconnectReason reason, string message)
    {
        if (reason == DisconnectReason.Denied) why.text = message;    // "Steam didn't recognise you."
    }
}
```

A simulated class can hear it as an event of the match too, in a static method:
`[On<Events.Disconnected>, Local] static void Gone(Events.Disconnected gone)`, with `gone.reason` and `gone.message`.
{% endtab %}

{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
extends Control


func _ready() -> void:
	Session.disconnected.connect(func(reason: Session.Reason, message: String) -> void:
		if reason == Session.Reason.DENIED:
			($Why as Label).text = message    # "Steam didn't recognise you."
		elif reason == Session.Reason.FULL or reason == Session.Reason.CLOSED:
			($Why as Label).text = message
			Session.start())    # This menu returns to solo after a room refusal.
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
```csharp
using Godot;
using PurrNet.Cheetah;

public partial class Menu : Control
{
    public override void _Ready() => Session.Disconnected += Gone;
    public override void _ExitTree() => Session.Disconnected -= Gone;

    void Gone(DisconnectReason reason, string message)
    {
        GetNode<Label>("Why").Text = message;
        if (reason == DisconnectReason.Full || reason == DisconnectReason.Closed)
            Session.Start();    // This menu returns to solo after a room refusal.
    }
}
```

A simulated class can hear it as an event of the match too, in a static method:
`[On<Events.Disconnected>, Local] static void Gone(Events.Disconnected gone)`, with `gone.Reason` and `gone.Message`.
{% endtab %}

{% tab title="Three.js" %}
{% code title="lobby.ts" %}
```ts
import { Session } from "@purrnet/cheetah";

Session.onDisconnected(({ reason, message }) => {
    if (reason === "denied") document.querySelector("#why")!.textContent = message;    // "Sign in again."
});
```
{% endcode %}
{% endtab %}
{% endtabs %}

These are the reasons you can hear:

{% tabs %}
{% tab title="Unity / Godot C#" %}
| Reason | What happened |
|---|---|
| `Left` | This machine left |
| `TimedOut` | The host never answered, or stopped answering. `message` says the address and what to check |
| `WrongBuild` | The host runs another build of the game. `message` says what differs |
| `ServerLeft` | The host left |
| `Failed` | The match couldn't start or be found |
| `Ended` | The match ended for everyone |
| `Kicked`, `Banned` | The host removed this player. `message` is what it said |
| `Full` | The match is full |
| `Closed` | The host closed the match to new players |
| `Denied` | The check refused the player. `message` is what it said |
{% endtab %}

{% tab title="Godot" %}
| Reason | What happened |
|---|---|
| `LEFT` | This machine left |
| `TIMED_OUT` | The host never answered, or stopped answering. `message` says the address and what to check |
| `WRONG_BUILD` | The host runs another build of the game. `message` says what differs |
| `SERVER_LEFT` | The host left |
| `FAILED` | The match couldn't start or be found |
| `ENDED` | The match ended for everyone |
| `KICKED`, `BANNED` | The host removed this player. `message` is what it said |
| `FULL` | The match is full |
| `CLOSED` | The host closed the match to new players |
| `DENIED` | The check refused the player. `message` is what it said |
{% endtab %}

{% tab title="Three.js" %}
| Reason | What happened |
|---|---|
| `"left"` | This machine left |
| `"timed-out"` | The host never answered, or stopped answering. `message` says the address and what to check |
| `"wrong-build"` | The host runs another build of the game. `message` says what differs |
| `"server-left"` | The host left |
| `"failed"` | The match couldn't start or be found |
| `"ended"` | The match ended for everyone |
| `"kicked"`, `"banned"` | The host removed this player. `message` is what it said |
| `"full"` | The match is full |
| `"closed"` | The host closed the match to new players |
| `"denied"` | The check refused the player. `message` is what it said |
{% endtab %}
{% endtabs %}

Joining, hosting or starting a match ends the match this machine was in silently: that isn't a disconnect, so
a menu that writes `message` in a label keeps showing it. Leaving, a kick, a refused join and a failure are heard,
each with its reason, and a join that fails is heard once, as its failure.

For a join refused because the builds differ, [When a join is refused](refused-joins.md) explains each message.

## Recovering a player after host migration

Opening a room binds the original host's verified account to their player. After
[host migration](where-a-match-is-played/when-the-host-leaves.md), the new host checks the proof of every returning
player again, the original host's included. The same verified account gets the same player ID, even on a fresh
machine, as long as the last handover still holds that slot.

For example, Ana opens a room as player 1 and Ben joins as player 2. Ana loses her connection, and Ben takes over as
host, still as player 2. Ana rejoins the same room and presents a fresh proof for the same account. She gets player 1
back if the slot is still hers. Ben stays the host.

Check the game's state separately from the player number. If your leave handler destroyed Ana's character and cleared
her basket, getting player 1 back won't restore either. In a migration test, give Ana a distinctive item before the
disconnect, and check both her ID and the item when she returns.

## When a player number is reused

Cheetah gives a new arrival an unused slot first. Once every slot has been used, it can give away the eligible slot
whose player has been away the longest. There is no minimum hold time: in a three-player room, if player 3 leaves and a
fourth account joins, that account can become player 3 at once. The old cookie no longer identifies that slot.

* When a player leaves, release their reservations and remove private inventory and permissions attached to their
  player number. When a player joins, create a fresh player record. Keep shared progress, like a ferry's cargo and
  route, on the match.
* For progress that belongs to a person across connections, use trusted storage keyed by a verified account. The join
  event gives the simulation a player number, and that number alone can't tell it whether the same account came back.
  Neither a shared password nor a token stored in public match state proves ownership.

## When the same account joins twice

In a match hosted by Cheetah, the host checks the proof **before it looks for a free player slot**. So a new account
can pass your check and still hear `Full`. Build your roster from the player join and leave events, keyed by player ID.
The order in which proofs pass doesn't tell you which player ID each account will get.

The current host keeps their player: a remote attempt to take that slot is denied. For a guest, if you accept the same
account on a second connection while the first is playing, the second connection takes over the same player, even in a
full match. The match sees no leave or join event for that switch. The host sends the old connection a kick with the
message "Your account joined this match from another connection." If that packet doesn't arrive, the old connection
can still time out.

To keep the first connection instead, have your login service enforce one active login, and deny a second one in your
check. Allow the original login to reconnect. Avoid marking an account as playing just because its proof passed.

## Good to know

* **A guest can disappear without leaving.** In a standalone match, the host drops a connected guest after five seconds
  without hearing from it. Leave explicitly for a prompt disconnect. A test that kills a guest process should wait for
  the game's leave handler, and allow extra time for the host to process the timeout.
* **One account per run of the game.** A game that was in a match as one account, and tries that same match as another,
  is denied until the game starts again.
* **Only the proof is encrypted** on a plain UDP connection, not the match itself. The check proves the player to the
  host. It doesn't prove the host to the player.
