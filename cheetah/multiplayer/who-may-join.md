---
description: Let only some players into a match. Ask for a password, or check their Steam account.
---

# Choose who can join

Anyone who has your game can join a match. To let in only some players, write an **authenticator**. The joining game sends a proof, such as a password, and the host checks it.

You host and join [as before](where-a-match-is-played.md). The proof is sent for you, and nobody is in the match until the host accepts them.

## Ask for a password

The host sets a password for the room, and players type it to join:

{% tabs %}
{% tab title="Unity" %}
{% code title="RoomPassword.cs" %}
```csharp
using System;
using System.Threading.Tasks;
using PurrNet.Cheetah;
using UnityEngine;

public class Entry
{
    public string player;     // an ID that this computer keeps
    public string password;   // what they typed
}

public class RoomPassword : MatchAuthenticator<Entry>
{
    public static string password = "";   // your menu sets it

    // On the machine that joins
    protected override Task<Entry> GetClientPayload()
    {
        if (!PlayerPrefs.HasKey("player"))
            PlayerPrefs.SetString("player", Guid.NewGuid().ToString());

        var player = PlayerPrefs.GetString("player");
        var entry = new Entry { player = player, password = password };
        return Task.FromResult(entry);
    }

    // On the host
    protected override Task<AuthenticationResult>
        ValidateClientPayload(Entry entry)
    {
        var ok = !string.IsNullOrEmpty(entry.player)
            && entry.password == password;
        return Task.FromResult(ok
            ? AuthenticationResult.Accept(entry.player)
            : AuthenticationResult.Deny("Wrong password."));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% code title="room_password.gd" %}
```gdscript
class_name RoomPassword
extends MatchAuthenticator

static var password := ""    # your menu sets it


# On the machine that joins
func get_client_payload() -> String:
	var saved := ConfigFile.new()
	saved.load("user://player.cfg")
	if not saved.has_section_key("player", "id"):
		saved.set_value("player", "id", "%08x%08x" % [randi(), randi()])
		saved.save("user://player.cfg")
	var player: String = saved.get_value("player", "id")
	return JSON.stringify({ "player": player, "password": password })


# On the host
func validate_client_payload(payload: String) -> AuthenticationResult:
	var entry = JSON.parse_string(payload)
	if entry is Dictionary and entry.get("player") is String \
			and entry.player != "" and entry.get("password") == password:
		return AuthenticationResult.accept(entry.player)
	return AuthenticationResult.deny("Wrong password.")
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="RoomPassword.cs" %}
```csharp
using System;
using System.Threading.Tasks;
using Godot;
using PurrNet.Cheetah;

[assembly: Settings(authenticator = typeof(RoomPassword))]

public class Entry
{
    public string Player;     // an ID that this computer keeps
    public string Password;   // what they typed
}

public class RoomPassword : MatchAuthenticator<Entry>
{
    public static string Password = "";   // your menu sets it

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
        var player = saved.GetValue("player", "id").AsString();
        var entry = new Entry { Player = player, Password = Password };
        return Task.FromResult(entry);
    }

    // On the host
    protected override Task<AuthenticationResult>
        ValidateClientPayload(Entry entry)
    {
        var ok = !string.IsNullOrEmpty(entry.Player)
            && entry.Password == Password;
        return Task.FromResult(ok
            ? AuthenticationResult.Accept(entry.Player)
            : AuthenticationResult.Deny("Wrong password."));
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="auth.ts" %}
```ts
import { AuthenticationResult, MatchAuthenticator } from "@purrnet/cheetah";

export const room = { password: "" };   // your menu sets it

interface Entry {
    player: string;     // an ID that this browser keeps
    password: string;   // what they typed
}

export class RoomPassword extends MatchAuthenticator<Entry> {
    // On the page that joins
    getClientPayload(): Entry {
        const player = localStorage.getItem("player") ?? crypto.randomUUID();
        localStorage.setItem("player", player);
        return { player, password: room.password };
    }

    // On the host
    validateClientPayload(entry: Entry): AuthenticationResult {
        const known = typeof entry?.player === "string" && entry.player !== "";
        return known && entry.password === room.password
            ? AuthenticationResult.accept(entry.player)
            : AuthenticationResult.deny("Wrong password.");
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="RoomPassword.h" %}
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
	static inline FString Password;    // your menu sets it

	// On the machine that joins: an ID that this computer keeps, and the password
	virtual void GetClientPayload_Implementation() override
	{
		const TCHAR* Ini = *GGameUserSettingsIni;
		FString Id;
		if (!GConfig->GetString(TEXT("Player"), TEXT("Id"), Id, Ini))
		{
			Id = FGuid::NewGuid().ToString();
			GConfig->SetString(TEXT("Player"), TEXT("Id"), *Id, Ini);
			GConfig->Flush(false, Ini);
		}
		SendPayload(Id + TEXT(" ") + Password);
	}

	// On the host
	virtual void ValidateClientPayload_Implementation(
		const FString& Payload, FJoiningPlayer Player) override
	{
		FString Id, Typed;
		const bool bSplit = Payload.Split(TEXT(" "), &Id, &Typed);
		// Equals, because == ignores upper and lower case
		if (bSplit && !Id.IsEmpty() && Typed.Equals(Password)) Accept(Player, Id);
		else Deny(Player, TEXT("Wrong password."));
	}
};
```
{% endcode %}

In a Blueprint, make a class under **Match Authenticator**, with the events **Get Client Payload** and **Validate Client Payload**. Answer with the nodes **Send Payload**, **Fail Payload**, **Accept** and **Deny**.
{% endtab %}
{% endtabs %}

`Accept` takes the player's *account*: a text that is different for each player and never changes. If a player loses their connection and joins again with the same account, they get their place back.

## Turn it on

{% tabs %}
{% tab title="Unity" %}
1. Open **Project Settings > PurrNet Cheetah**, and set **Hosting Mode** to **Player Hosted**. The check needs a host, and by default a room has none.
2. In the same place, under **Match**, pick your class in **Authenticator**.
3. In your menu, set the password before you open or join a room:

```csharp
RoomPassword.password = password.text;
var result = await Session.JoinAsync(code.text);
```
{% endtab %}
{% tab title="Godot" %}
1. Set **Project Settings > Cheetah > Hosting Mode** to **Player Hosted**. The check needs a host, and by default a room has none.
2. In the same place, pick your script in **Authenticator**.
3. In your menu, set the password before you open or join a room:

```gdscript
RoomPassword.password = password.text
var result := await Session.join_async(code.text)
```
{% endtab %}
{% tab title="Godot C#" %}
1. Set **Project Settings > Cheetah > Hosting Mode** to **Player Hosted**. The check needs a host, and by default a room has none.
2. Keep the `[assembly: Settings(...)]` line above your class. If your game has one already, add `authenticator` [to it](settings.md).
3. In your menu, set the password before you open or join a room:

```csharp
RoomPassword.Password = Password.Text;
var result = await Session.JoinAsync(Code.Text);
```
{% endtab %}
{% tab title="Three.js" %}
1. Load the game with a host. The check needs one, and by default a room has none:

```ts
await Simulation.load(game, { hosting: "player-hosted" });
```

2. Name your file in `vite.config.ts`:

```ts
purr({ authenticator: "./src/auth.ts" })
```

3. In your menu, set the password before you open or join a room:

```ts
room.password = password.value;
const result = await Session.join(code.value);
```
{% endtab %}
{% tab title="Unreal" %}
1. In **Project Settings > Plugins > PurrNet Cheetah**, set **Hosting Mode** to **Player Hosted**. The check needs a host, and by default a room has none.
2. In the same place, pick your class in **Authenticator**.
3. In your menu, set the password before you open or join a room:

```cpp
URoomPassword::Password = PasswordBox->GetText().ToString();
Match()->Join(Code);
```
{% endtab %}
{% endtabs %}

With a wrong password, the join fails, and `result.message` is "Wrong password."

A [dedicated server](where-a-match-is-played/dedicated-servers.md) works too, instead of a Player Hosted room. It [runs the same class](who-may-join/details.md#on-a-dedicated-server).

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Unreal" %}
## Check a Steam account

A password doesn't tell you who someone is. This check asks Steam if the player's ticket is real, and uses their Steam ID as the account.

{% hint style="warning" %}
The check needs your secret Steam key. **When a player hosts, their computer has everything that is in your check.** So run this one on a [dedicated server](where-a-match-is-played/dedicated-servers.md), and set the key there as the environment variable `STEAM_KEY`.
{% endhint %}
{% endtab %}
{% tab title="Three.js" %}
## Check your site's login

A password doesn't tell you who someone is. If your site has accounts, send the player's login, and ask your site who it belongs to:
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
{% code title="SteamAuth.cs" %}
```csharp
using System;
using System.Net.Http;
using System.Text.RegularExpressions;
using System.Threading.Tasks;
using PurrNet.Cheetah;

public class SteamAuth : MatchAuthenticator<string>
{
    const string Url = "https://api.steampowered.com/" +
        "ISteamUserAuth/AuthenticateUserTicket/v1/?appid=480&identity=mygame";

    static readonly HttpClient http = new HttpClient();

    // On the machine that joins
    protected override Task<string> GetClientPayload() =>
        SteamTickets.ForWebApi("mygame");

    // On the server
    protected override async Task<AuthenticationResult> ValidateClientPayload(
        string ticket)
    {
        var key = Environment.GetEnvironmentVariable("STEAM_KEY");
        var answer = await http.GetStringAsync(
            $"{Url}&key={key}&ticket={Uri.EscapeDataString(ticket)}");

        var player = Regex.Match(answer, "\"steamid\":\\s*\"(\\d+)\"");
        return player.Success
            ? AuthenticationResult.Accept(player.Groups[1].Value)
            : AuthenticationResult.Deny("Steam doesn't know you.");
    }
}
```
{% endcode %}

* Replace `480` with your game's app ID.
* You write `SteamTickets.ForWebApi`. With Facepunch.Steamworks, call `SteamUser.GetAuthTicketForWebApiAsync(identity)` and return its bytes as hexadecimal text.
* If `GetClientPayload` throws an exception, the join fails, and the player gets the exception's message.
{% endtab %}
{% tab title="Godot" %}
{% code title="steam_auth.gd" %}
```gdscript
class_name SteamAuth
extends MatchAuthenticator

const URL := "https://api.steampowered.com/ISteamUserAuth/" \
		+ "AuthenticateUserTicket/v1/?appid=480&identity=mygame"


# On the machine that joins
func get_client_payload() -> String:
	var ticket := await SteamTickets.for_web_api("mygame")
	if ticket == "":
		error = "Start Steam, then join."    # the player reads this
	return ticket


# On the server
func validate_client_payload(ticket: String) -> AuthenticationResult:
	var http := HTTPRequest.new()
	(Engine.get_main_loop() as SceneTree).root.add_child(http)
	var key := OS.get_environment("STEAM_KEY")
	http.request("%s&key=%s&ticket=%s" % [URL, key, ticket.uri_encode()])
	var answer: Array = await http.request_completed
	http.queue_free()

	var body := (answer[3] as PackedByteArray).get_string_from_utf8()
	var id := RegEx.create_from_string("\"steamid\":\\s*\"(\\d+)\"").search(body)
	if id == null:
		return AuthenticationResult.deny("Steam doesn't know you.")
	return AuthenticationResult.accept(id.get_string(1))
```
{% endcode %}

* Replace `480` with your game's app ID.
* You write `SteamTickets.for_web_api`. With GodotSteam, call `Steam.getAuthTicketForWebApi(identity)` and wait for the signal that has the ticket.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="SteamAuth.cs" %}
```csharp
using System;
using System.Net.Http;
using System.Text.RegularExpressions;
using System.Threading.Tasks;
using PurrNet.Cheetah;

public class SteamAuth : MatchAuthenticator<string>
{
    const string Url = "https://api.steampowered.com/" +
        "ISteamUserAuth/AuthenticateUserTicket/v1/?appid=480&identity=mygame";

    static readonly HttpClient http = new HttpClient();

    // On the machine that joins
    protected override Task<string> GetClientPayload() =>
        SteamTickets.ForWebApi("mygame");

    // On the server
    protected override async Task<AuthenticationResult> ValidateClientPayload(
        string ticket)
    {
        var key = System.Environment.GetEnvironmentVariable("STEAM_KEY");
        var answer = await http.GetStringAsync(
            $"{Url}&key={key}&ticket={Uri.EscapeDataString(ticket)}");

        var player = Regex.Match(answer, "\"steamid\":\\s*\"(\\d+)\"");
        return player.Success
            ? AuthenticationResult.Accept(player.Groups[1].Value)
            : AuthenticationResult.Deny("Steam doesn't know you.");
    }
}
```
{% endcode %}

* Name the class in your `[assembly: Settings(...)]` line: `authenticator = typeof(SteamAuth)`.
* Replace `480` with your game's app ID.
* You write `SteamTickets.ForWebApi`. With Facepunch.Steamworks, call `SteamUser.GetAuthTicketForWebApiAsync(identity)` and return its bytes as hexadecimal text.
* If `GetClientPayload` throws an exception, the join fails, and the player gets the exception's message.
{% endtab %}
{% tab title="Three.js" %}
{% code title="auth.ts" %}
```ts
import { AuthenticationResult, MatchAuthenticator } from "@purrnet/cheetah";

export class LoginAuth extends MatchAuthenticator<string> {
    // On the page that joins
    getClientPayload(): string {
        const token = localStorage.getItem("login");
        if (!token) throw new Error("Sign in, then join.");   // the player reads this
        return token;
    }

    // On the host
    async validateClientPayload(token: string): Promise<AuthenticationResult> {
        const answer = await fetch("https://login.example.com/me", {
            headers: { authorization: `Bearer ${token}` },
        });
        if (!answer.ok) return AuthenticationResult.deny("Sign in again.");
        return AuthenticationResult.accept((await answer.json()).id);
    }
}
```
{% endcode %}

When a player hosts, their browser gets the login of everyone who joins. If that can do harm, run the check on a [dedicated server](where-a-match-is-played/dedicated-servers.md), or let your site give out a token that is only good for joining.
{% endtab %}
{% tab title="Unreal" %}
{% code title="SteamAuth.h" %}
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
		SteamTickets::ForWebApi(TEXT("mygame"),
			[this](const FString& Ticket) { SendPayload(Ticket); });
	}

	// On the server
	virtual void ValidateClientPayload_Implementation(
		const FString& Ticket, FJoiningPlayer Player) override
	{
		FString Url = TEXT("https://api.steampowered.com/ISteamUserAuth/")
			TEXT("AuthenticateUserTicket/v1/?appid=480&identity=mygame");
		Url += TEXT("&key=");
		Url += FPlatformMisc::GetEnvironmentVariable(TEXT("STEAM_KEY"));
		Url += TEXT("&ticket=") + FGenericPlatformHttp::UrlEncode(Ticket);

		auto Request = FHttpModule::Get().CreateRequest();
		Request->SetURL(Url);
		Request->OnProcessRequestComplete().BindWeakLambda(this,
			[this, Player](FHttpRequestPtr, FHttpResponsePtr Answer, bool bOk)
			{
				const FString Body = bOk ? Answer->GetContentAsString() : FString();
				const FRegexPattern Id(TEXT("\"steamid\":\\s*\"(\\d+)\""));
				FRegexMatcher Found(Id, Body);
				if (Found.FindNext()) Accept(Player, Found.GetCaptureGroup(1));
				else Deny(Player, TEXT("Steam doesn't know you."));
			});
		Request->ProcessRequest();
	}
};
```
{% endcode %}

* Replace `480` with your game's app ID, and add `"HTTP"` to the modules in your `.Build.cs`.
* You write `SteamTickets::ForWebApi`. With the Online Subsystem Steam plugin, call `GetLinkedAccountAuthToken(0, TEXT("WebAPI:mygame"), ...)` of the subsystem's `GetIdentityInterface()`. Its delegate gets the ticket in `TokenString`.
* If you don't get a ticket, call `FailPayload(TEXT("Start Steam, then join."))`. The join fails, and the player gets this message.
{% endtab %}
{% endtabs %}

## Good to know

* **Don't trust what you get** until you've checked it. A cheater can send anything.
* **A password only proves that someone knows it.** A player who also knows another player's ID can take their place.
* **The proof is sent encrypted,** and only the host can read it. It can be up to 4,096 bytes long.
* **Each of the two methods has 30 seconds,** so it can ask a web service.

{% tabs %}
{% tab title="Unity" %}
* **Your check can read the scene and call Unity** when a player hosts. Use `await` for anything slow, or the host's game freezes while it waits.
* **Do you test with two editors on one computer?** They share their `PlayerPrefs`, so both send the same ID, and the host refuses the second player. While you test, send `Guid.NewGuid().ToString()` each time.
{% endtab %}
{% tab title="Godot / Godot C#" %}
* **Do you test with two windows on one computer?** They share `user://`, so both send the same ID, and the host refuses the second player. While you test, send a new ID each time.
{% endtab %}
{% tab title="Three.js" %}
* **Do you test with two tabs?** They share their `localStorage`, so both send the same ID, and the host refuses the second player. Use a private window for the second one.
* **An [invite link](where-a-match-is-played/invite-link.md) joins while the page loads.** Set the password before `Simulation.load`.
{% endtab %}
{% tab title="Unreal" %}
* **You can answer later,** for example when a web service has answered. Return, and call `Accept` or `Deny` then. Waiting inside the function freezes the host's game.
* **Do you test with two windows on one computer?** They share their settings file, so both send the same ID, and the host refuses the second player. While you test, send a new `FGuid` each time.
{% endtab %}
{% endtabs %}

## Next

* [More about who can join](who-may-join/details.md): dedicated servers, and players who join twice or come back.
* [Show why the match ended](where-a-match-is-played/session.md#show-why-the-match-ended): all the reasons.
* [When you can't join](refused-joins.md): what each message means.
