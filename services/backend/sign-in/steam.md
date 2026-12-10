# Steam

Players sign in with their Steam account: in the browser on Steam's own page, or in the game with a Steam ticket. Both give the same player.

| | |
| --- | --- |
| Player id | `steam:<steamid64>` |
| You need | nothing for browser sign-in; for in-game tickets, your App ID and a publisher Web API key |
| Browser sign-in | yes, with nothing set up |
| Tested with a real account | yes |

## Browser sign-in

Switch **Steam** on. That is all: players sign in on Steam's own page, and **Test with Steam** on the dashboard tries it with your account.

```csharp
await PurrServices.instance.auth.SignInWithBrowserAsync("steam", prompt => ShowCode(prompt));
```

## In-game tickets

For signing in without a browser, the game gets a Web API ticket from Steam and we ask Steam whose it is.

1. In Steamworks → **Users & Permissions** → **Manage Groups**, create or open a group that owns your app and copy its **Web API key**. It must be a **publisher** key: a personal key from steamcommunity.com does not work, and neither does Valve's test app 480.
2. Dashboard: **Auth → Steam → Settings**, enter your App ID and the key, **Save**, then **Check key with Steam**.
3. In the game, with Steamworks.NET installed:

```csharp
var result = await PurrSteamAuth.LoginAsync();
```

or get the ticket yourself with `SteamUser.GetAuthTicketForWebApi(AuthService.SteamTicketIdentity)` and pass its hex to `SignIn.Steam(ticketHex)`.

## Good to know

- The player's name is their Steam persona name.
- Family-shared copies are allowed by default (the player is the borrower). You can refuse accounts you banned as publisher, and accounts with a VAC ban.
- The key is stored encrypted and never shown again.
