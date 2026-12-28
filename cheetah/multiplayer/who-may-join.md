---
description: Let only the players you choose into a match, by checking a password, a login or a Steam account.
---

# Choose who can join

Anyone who has your game can join a match. To let in only some players, write an **authenticator**. It is one class with two halves:

1. The **joining machine** sends a proof of who the player is, such as a password or a Steam ticket.
2. The **host** checks that proof. It returns the player's account, or the reason they can't join.

You host and join as before. The proof is sent for you, and a player is in the match only once the check accepts them.

{% hint style="info" %}
An authenticator needs a host, so it doesn't work in a [Consensus](consensus.md) room, the default kind of relay room. Use a Player Hosted room or a [dedicated server](where-a-match-is-played/dedicated-servers.md).
{% endhint %}

## Ask for a room password

The host types a password for the room, and only players who know it get in. This check needs no key or web service, so it is safe in a match that a player hosts.

Each machine keeps an ID of its own and sends it as the account, along with the password the player typed:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System;
using System.Threading.Tasks;
using PurrNet.Cheetah;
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

The `[assembly: Settings(authenticator = ...)]` line turns the check on.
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

To turn the check on, name the script in **Project Settings > Cheetah > Authenticator**.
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

The `[assembly: Settings(authenticator = ...)]` line turns the check on.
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

To turn the check on, name the module in `vite.config.ts`:

```ts
export default defineConfig({ plugins: [purr({ authenticator: "./src/auth.ts" })] });
```

Tabs on the same origin normally share `localStorage`, so they send the same ID here. Test separate players in separate browser profiles.

An invite URL with `?join=` starts the join during `Simulation.load`. Set the password and register `Session.onDisconnected` before loading, and don't call `Session.join`.
{% endtab %}
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "MatchAuthenticator.h"
#include "Misc/ConfigCacheIni.h"
#include "RoomPassword.generated.h"

UCLASS()
class URoomPassword : public UMatchAuthenticator
{
	GENERATED_BODY()

public:
	static inline FString Password;    // your menu sets it: the room's on the host, the one typed on a joining machine

	// On the machine that joins: its own id, a space and the password
	virtual void GetClientPayload_Implementation() override
	{
		FString Id;
		if (!GConfig->GetString(TEXT("Player"), TEXT("Id"), Id, GGameUserSettingsIni))
		{
			Id = FGuid::NewGuid().ToString();
			GConfig->SetString(TEXT("Player"), TEXT("Id"), *Id, GGameUserSettingsIni);
			GConfig->Flush(false, GGameUserSettingsIni);
		}
		SendPayload(Id + TEXT(" ") + Password);
	}

	// On the machine that hosts: the player's game, with the password they gave the room
	virtual void ValidateClientPayload_Implementation(const FString& Payload, FJoiningPlayer Player) override
	{
		FString Id, Typed;
		const bool bKnows = Payload.Split(TEXT(" "), &Id, &Typed) && !Id.IsEmpty() && Typed.Equals(Password);    // == ignores case
		if (bKnows) Accept(Player, Id);
		else Deny(Player, TEXT("Wrong password."));
	}
};
```

Name the class in **Project Settings > Plugins > PurrNet Cheetah > Authenticator**. In a Blueprint, make a class under **Match Authenticator** instead, with the events **Get Client Payload** and **Validate Client Payload**.
{% endtab %}
{% endtabs %}

Your menu sets the password: the room's on the host, and the typed one on a joining machine. It travels encrypted, to the host alone.

A password only proves that someone knows the password. Anyone who also knows another player's ID can take over that player's live connection. To know who a player really is, check an account with a trusted login service, as in the next example.

## Check a real account

This check asks an online service whether the proof is real, and uses the ID it returns as the player's account:

{% tabs %}
{% tab title="Unity" %}
It asks Steam's web API whether a player's ticket is real, and returns their Steam ID.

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
        var key = Environment.GetEnvironmentVariable("STEAM_KEY");
        var answer = await http.GetStringAsync("https://api.steampowered.com/ISteamUserAuth/AuthenticateUserTicket/v1/" +
            $"?key={key}&appid=480&identity=mygame&ticket={Uri.EscapeDataString(ticket)}");
        var player = Regex.Match(answer, "\"steamid\":\\s*\"(\\d+)\"");
        return player.Success ? AuthenticationResult.Accept(player.Groups[1].Value) : AuthenticationResult.Deny("Steam didn't recognise you.");
    }
}
```

`SteamTickets.ForWebApi` is your own helper. With Facepunch.Steamworks, it is `SteamUser.GetAuthTicketForWebApiAsync(identity)`, with its bytes as hexadecimal text.

If `GetClientPayload` throws, the join ends, and the player reads the exception's message.
{% endtab %}

{% tab title="Godot" %}
It asks Steam's web API whether a player's ticket is real, and returns their Steam ID.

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

To turn the check on, name the script in **Project Settings > Cheetah > Authenticator** (`cheetah/authenticator="res://steam_auth.gd"`).

`SteamTickets.for_web_api` is your own helper. With GodotSteam, it is `Steam.getAuthTicketForWebApi(identity)` and the signal that answers it.

Setting `error` on the joining side gives the player a message to read.
{% endtab %}

{% tab title="Godot C#" %}
It asks Steam's web API whether a player's ticket is real, and returns their Steam ID.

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

`SteamTickets.ForWebApi` is your own helper. With Facepunch.Steamworks, it is `SteamUser.GetAuthTicketForWebApiAsync(identity)`, with its bytes as hexadecimal text.

If `GetClientPayload` throws, the join ends, and the player reads the exception's message.
{% endtab %}

{% tab title="Three.js" %}
A browser has no Steam, so this check uses your site's own login:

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

If `getClientPayload` throws, the player reads the error's message. You turn this check on in `vite.config.ts`, as above.
{% endtab %}
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "GenericPlatform/GenericPlatformHttp.h"
#include "HttpModule.h"
#include "Interfaces/IHttpResponse.h"
#include "Internationalization/Regex.h"
#include "MatchAuthenticator.h"
#include "SteamAuth.generated.h"

UCLASS()
class USteamAuth : public UMatchAuthenticator
{
	GENERATED_BODY()

	// On the machine that joins
	virtual void GetClientPayload_Implementation() override
	{
		SteamTickets::ForWebApi(TEXT("mygame"), [this](const FString& Ticket) { SendPayload(Ticket); });
	}

	// On the machine that hosts
	virtual void ValidateClientPayload_Implementation(const FString& Ticket, FJoiningPlayer Player) override
	{
		const FString Key = FPlatformMisc::GetEnvironmentVariable(TEXT("STEAM_KEY"));
		auto Request = FHttpModule::Get().CreateRequest();
		Request->SetURL(FString::Printf(TEXT("https://api.steampowered.com/ISteamUserAuth/AuthenticateUserTicket/v1/")
			TEXT("?key=%s&appid=480&identity=mygame&ticket=%s"), *Key, *FGenericPlatformHttp::UrlEncode(Ticket)));
		Request->OnProcessRequestComplete().BindWeakLambda(this, [this, Player](FHttpRequestPtr, FHttpResponsePtr Answer, bool bAnswered)
		{
			FRegexMatcher Id(FRegexPattern(TEXT("\"steamid\":\\s*\"(\\d+)\"")), bAnswered ? Answer->GetContentAsString() : FString());
			if (Id.FindNext()) Accept(Player, Id.GetCaptureGroup(1));
			else Deny(Player, TEXT("Steam didn't recognise you."));
		});
		Request->ProcessRequest();
	}
};
```

* Add `"HTTP"` to the modules in your `.Build.cs`.
* `SteamTickets::ForWebApi` is a function you write. With Unreal's Online Subsystem Steam plugin, it calls `GetLinkedAccountAuthToken(0, TEXT("WebAPI:mygame"), ...)` of the subsystem's `GetIdentityInterface()`. Its delegate gets the ticket in `TokenString`.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
**When a player hosts, they have your check's code and everything in it.** Keep a secret key, like Steam's publisher key, on a server you run. Set it in that server's environment, and never write it in the script. For matches that players host, use a check that needs no key.
{% endhint %}

## Rules for your check

* **Return an account that is unique and never changes,** like a Steam ID. Someone who comes back with the same account gets the same player ID, as long as the match still holds their slot.
* **Don't trust the proof** until you've checked it. Anyone can send anything.
* **Keep to the limits.** Each half may take up to 30 seconds. The proof can be up to 4,096 bytes.
* **If the check throws,** the player is refused, and the error goes in the host's log.
* **The host is checked too.** When you open a room, your own player makes a proof and your game checks it before anyone can join. If it is refused, you hear a denied disconnect with the reason. A match you were playing alone keeps running, and you can try again. A host with no player of its own has nobody to check, so its match opens without this step.

{% tabs %}
{% tab title="Unity" %}
On a player host, `ValidateClientPayload` runs on the game's main thread, between frames, as a coroutine would. It may read the game's objects and call Unity. If it waits for something, use `await`. A blocking call stops the game's frames until it returns.

**With Lion's `NetworkManager`,** Lion runs the check before it gives the player a `PlayerID`, and asks the host's own player too. Cheetah gives the manager this check, unless you put an authenticator of your own on it.
{% endtab %}
{% endtabs %}

## Show why a join failed

When a machine leaves a match, is removed from it or can't join it, your menu can show why. This hears all of them, whenever they happen. For the join you are making, you can also wait for the call: [Know how a join went](where-a-match-is-played.md#know-how-a-join-went).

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
			Session.start())    # Refused leaves you in no match: this menu plays alone then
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
            Session.Start();    // Refused leaves you in no match: this menu plays alone then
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
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "PurrMatch.h"
#include "MenuWidget.generated.h"

UCLASS()
class UMenuWidget : public UUserWidget
{
	GENERATED_BODY()

	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Why;

	virtual void NativeConstruct() override
	{
		Super::NativeConstruct();
		GetGameInstance()->GetSubsystem<UPurrMatch>()->OnDisconnected.AddUniqueDynamic(this, &UMenuWidget::Gone);
	}

	UFUNCTION()
	void Gone(EPurrDisconnectReason Reason, const FString& Message)
	{
		if (Reason == EPurrDisconnectReason::Denied) Why->SetText(FText::FromString(Message));    // "Steam didn't recognise you."
	}
};
```

In a Blueprint, get the **Purr Match** subsystem and use **Bind Event to On Disconnected**.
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
{% tab title="Unreal" %}
| Reason | What happened |
|---|---|
| `Left` | This machine left |
| `TimedOut` | The host never answered, or stopped. `Message` gives the address and what to check |
| `WrongBuild` | The host runs another build of the game. `Message` says what differs |
| `ServerLeft` | The host left |
| `Failed` | The match couldn't start or be found |
| `Ended` | The match ended for everyone |
| `Kicked`, `Banned` | The host removed this player. `Message` is what it said |
| `Full` | The match is full |
| `Closed` | The host closed the match to new players |
| `Denied` | The check refused the player. `Message` is what it said |
{% endtab %}
{% endtabs %}

Joining, hosting or starting a match ends the match this machine was in, and that isn't a disconnect. So a menu that shows `message` in a label keeps showing it. A join that fails is heard once, as its failure.

For a build that differs, [Fix a refused join](refused-joins.md) explains each message.

## On a dedicated server

A [dedicated server](where-a-match-is-played/dedicated-servers.md) runs the same class. The server has no engine in it, so the build puts a small program beside it that runs your check. Copy all three to your server:

```
my-server(.exe)
my-server.auth/            the program: ship it with the server
my-server.authenticator    names it
```

The server starts that program for you. Environment variables you give the server reach your check.

* **On Linux,** the server gets the Linux version of the program, whatever system you build on. `chmod +x my-server` is still all you do. The first build downloads the program once.
* **Without an authenticator,** the server tells you and stops, unless you start it with `--anonymous` to let anyone in.

{% tabs %}
{% tab title="Unity" %}
The program is .NET (about 72 MB), with no Unity in it.

* `ValidateClientPayload` can't call `UnityEngine`. The build gives an error that names the line (`PCS1100`). `GetClientPayload` may call anything, because it only runs in the game.
* Code under `#if UNITY_SERVER` is only in the server's copy, so no player's build carries it.
* On Linux, a check that calls a web service needs the machine's OpenSSL and certificates. Ubuntu and Debian servers have them. In a bare container, run `apt-get install openssl ca-certificates`.
{% endtab %}

{% tab title="Godot" %}
The program is a copy of the Godot that builds the server (about 170 MB). It runs your script with no window and with the project's autoloads.

* It gets the scripts your authenticator names by class or by a literal path. A file it only finds through a path built at run time isn't copied.
* A Godot with .NET can't be copied this way. Write the authenticator in C# there.
{% endtab %}

{% tab title="Godot C#" %}
The program is .NET (about 72 MB), with no Godot in it.

* `ValidateClientPayload` can't call `Godot`. The build gives an error that names the line (`PCS1100`). `GetClientPayload` may call anything, because it only runs in the game.
* On Linux, a check that calls a web service needs the machine's OpenSSL and certificates. Ubuntu and Debian servers have them. In a bare container, run `apt-get install openssl ca-certificates`.
{% endtab %}

{% tab title="Three.js" %}
The program is Node (about 90 MB) with your module as one file. `npx purr-server build` reads the authenticator from `vite.config.ts`.

* There's no page on the server, so keep `window` and `document` inside `getClientPayload`.
* Code under `if (import.meta.env.SSR)` is only in the server's copy, so a page never carries it.
* The `npx purr-server run` launcher adds `--anonymous` for you when there is no authenticator, so leave it out there.
{% endtab %}

{% tab title="Unreal" %}
* **For packaged games,** the program is your project, packaged with no level in it (about 350 MB). Unreal builds it while the editor goes on, and says when it's done.
* **For Play in the Editor,** the server starts your editor's own program with no window. It runs on this machine only.
* **What your check can use.** It runs in your game's own Game Instance with no level open, so subsystems, HTTP requests and timers work. An asset is there if your class names it in its code or defaults.
* **To read its log in a Shipping build,** set `bUseLoggingInShipping = true;` in your `.Target.cs`.
* **For a Linux server built on Windows,** Unreal needs to package for Linux. Install Epic's [cross-compile toolchain](https://dev.epicgames.com/documentation/en-us/unreal-engine/linux-development-requirements-for-unreal-engine), and Linux in the launcher's options for your engine. Start that server once before you ship it, because the build can't try it on Windows.
{% endtab %}
{% endtabs %}

## When a player number is reused

A new account can get the player number of someone who left. Clean up when a player leaves:

* **When a player leaves,** release their reservations. Remove private inventory and permissions attached to their player number.
* **When a player joins,** create a fresh player record.
* **Keep shared progress on the match,** like a ferry's cargo and route.
* **Keep a person's own progress in trusted storage,** under a verified account. The join event only gives the simulation a player number. That number can't tell it whether the same account came back. A shared password doesn't prove ownership, and neither does a token stored in public match state.

Cheetah gives a new arrival an unused slot first. Once every slot has been used, it can give away the eligible slot whose player has been away the longest. There is no minimum hold time. In a three-player room, if player 3 leaves and a fourth account joins, that account can become player 3 at once. The old cookie no longer identifies that slot.

## Details

### When the same account joins twice

If you accept the same account on a second connection, that connection takes over the same player, even in a full match.

* The match sees no leave or join event for the switch.
* The host sends the old connection a kick with the message "Your account joined this match from another connection." If that packet doesn't arrive, the old connection can still time out.
* The current host keeps their player. A remote attempt to take that slot is denied.

To keep the first connection instead, have your login service allow one active login, and deny a second one in your check. Allow the original login to reconnect. Don't mark an account as playing only because its proof passed.

### When a check passes but the match is full

In a match hosted by Cheetah, the host checks the proof **before it looks for a free player slot**. So a new account can pass your check and still hear `Full`.

Build your list of players from the player join and leave events, keyed by player ID. The order in which proofs pass doesn't tell you which player ID each account will get.

### Recovering a player after host migration

After [host migration](where-a-match-is-played/when-the-host-leaves.md), the new host checks the proof of every returning player again, the original host's included. The same verified account gets the same player ID, even on a fresh machine, as long as the last handover still holds that slot.

For example:

1. Ana opens a room as player 1, and Ben joins as player 2.
2. Ana loses her connection. Ben takes over as host, still as player 2.
3. Ana rejoins the same room with a fresh proof for the same account. She gets player 1 back if the slot is still hers. Ben stays the host.

Getting the player number back doesn't restore the game's state. If your leave handler destroyed Ana's character and cleared her basket, they stay gone. To test a migration, give Ana a distinctive item before the disconnect, and check both her ID and the item when she returns.

### Limits

* **A guest can disappear without leaving.** In a standalone match, the host drops a connected guest after five seconds without hearing from it. Leave explicitly for a prompt disconnect. A test that kills a guest process should wait for the game's leave handler, and allow extra time for the timeout.
* **One account per run of the game.** If a game was in a match as one account, it can't join that same match as another until the game starts again.
* **Only the proof is encrypted** on a plain UDP connection, not the match itself.
* **The check proves the player to the host.** It doesn't prove the host to the player.

## Next

* [Fix a refused join](refused-joins.md): what each "Different simulation" message means.
* [Dedicated servers](where-a-match-is-played/dedicated-servers.md): keep your check and its key on your own machine.
* [Host, join and leave](where-a-match-is-played.md): kick, ban and close the match.
