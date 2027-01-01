---
description: Sign players in with their Steam account, from the game with a Steam ticket or in the browser.
---

# Steam

Players sign in with their Steam account. A game that runs on Steam signs them in without asking anything. Anywhere else, they sign in on Steam's page in the browser. Both give the same player.

| | |
| --- | --- |
| Player id | `steam:<steamid64>` |
| You need | For the game: your App ID and a publisher Web API key. For the browser: nothing. |
| In the browser | Yes |

## Set it up at Steam

You only need this to sign in from the game:

1. In Steamworks, open **Users & Permissions → Manage Groups** and pick a group that owns your app, or create one.
2. Copy the group's **Web API key**. A personal key from steamcommunity.com doesn't work, and neither does the test app 480.

## Turn it on

On the dashboard, go to **Players → Sign-in** and turn **Steam** on. That is enough for the browser.

For the game, press **Settings**, enter your App ID and the key, press **Save**, and then **Check key with Steam**.

{% hint style="warning" %}
Saving a key turns off sign-in with the browser. If your game uses both, untick the two rules that block banned accounts and tick **Allow browser sign-in** before you save.
{% endhint %}

## In the game

With [Steamworks.NET](https://steamworks.github.io/) in your project, one call gets the ticket and signs the player in:

```csharp
var result = await PurrSteamAuth.LoginAsync();
```

With another Steam library, ask Steam for a Web API ticket for the identity `AuthService.SteamTicketIdentity`, and pass it on as hex:

```csharp
await PurrServices.auth.SignInAsync(SignIn.Steam(ticketHex));
```

In the browser:

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    SignInProviders.Steam,
    prompt => codeLabel.text = prompt.userCode);
```

## Good to know

* **The player's name** is their Steam name.
* **Family sharing** is allowed. The player is the one who borrowed the game. You can turn it off in the settings.
* **Banned accounts.** Accounts that you banned as the publisher are refused, and you can refuse accounts with a VAC ban too. Steam only tells us about bans with a ticket, so the browser is off while one of these rules is on.

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Payments with Steam](../payments/steam.md): sell items through the Steam wallet.
