---
icon: key
---

# Sign-in

Every PurrNet service (lobbies, matchmaking, player data) knows a player by the session they get when they sign in. You choose which ways in your game offers on the dashboard's **Player sign-in** page, and the game signs the player in with PurrServices.

## The ways in

| Way in | Players use | Browser sign-in | Tested with a real account |
| ------ | ----------- | --------------- | -------------------------- |
| [Device, username & password](device-and-password.md) | nothing, or a name and password | n/a | yes |
| [Steam](steam.md) | their Steam account | yes | yes |
| [Google](google.md) | their Google account | yes | yes |
| [Microsoft](microsoft.md) | a personal, work or school Microsoft account | yes | yes |
| [Twitch](twitch.md) | their Twitch account | yes | yes |
| [Discord](discord.md) | their Discord account | no | yes |
| [Patreon](patreon.md) | their Patreon account | yes | yes |
| [Apple](apple.md) | Sign in with Apple | yes | not yet |
| [Game Center](game-center.md) | Game Center on iPhone, iPad, Mac, Apple TV | no | not yet |
| [Google Play Games](google-play-games.md) | their Play Games profile on Android | no | not yet |
| [Meta Quest](meta-quest.md) | their Meta account on Quest | no | yes |
| [Facebook](facebook.md) | Facebook Login, or Limited Login on iOS | no | Facebook Login: yes; Limited Login: not yet |
| [Epic Games](epic.md) | their Epic account | no | yes |
| [Battle.net](battle-net.md) | their Battle.net account | no | yes |
| [Your own accounts (OpenID)](your-own-openid.md) | your Auth0, Keycloak or own accounts | yes | yes, with a test issuer |
| [Your game server](game-server.md) | an id your server vouches for | n/a | yes |

"Not yet" means the check is built and tested against recordings of the service, but nobody has signed in through the real service yet. Your first sign-in is that test; tell us if it fails.

## Signing in from the game

Every way in is a `SignIn`, made with the method for its provider. The same value signs in or links:

```csharp
var purr = PurrServices.instance;
var result = await purr.auth.SignInAsync(SignIn.Steam(ticketHex));
if (!result.success) Debug.LogError(result.error);
```

A missing field is caught before anything is sent: `SignIn.Problem` says what is missing.

**Browser sign-in** is for services that have a sign-in page (Google, Microsoft, Twitch, Apple, Steam, your own OpenID service). The game holds no token at all: it shows the player a link and a short code, and the player signs in in any browser.

```csharp
var result = await purr.auth.SignInWithBrowserAsync("google", prompt =>
    Debug.Log($"Open {prompt.url} and check the code {prompt.userCode}"));
```

## One account, several ways in

A player who started on one device can add another way in, and from then on reach the same account, with the same data, from anywhere:

```csharp
await purr.links.LinkAsync(SignIn.NewPassword("whiskers", "a password"));
await purr.links.LinkWithBrowserAsync("google", prompt => ShowCode(prompt));
```

The player id never changes: it stays the id of the way the account was created. A way in that already has an account of its own cannot be linked; accounts are never merged.

## On the dashboard

The **Player sign-in** page lists every way in, one row each. **Set up** opens what that one needs; once it is set up, switch it on. Rows with a sign-in page have **Test sign-in**: you sign in with your own account in a popup, and it shows which player id you would get. It creates nothing.

Each row also says how sign-ins with it went in the last 24 hours: how many signed in, how many were refused and why, and how many players went to the provider's sign-in page and never came back. A row in red means nobody got in that way: usually the app was deleted at the provider, its client ID changed, or the redirect URI is missing.

{% hint style="info" %}
Services that send players back to a web page (Google, Microsoft, Twitch, Apple, your own OpenID service) need PurrNet's **redirect URI** in their settings. The setup form for each shows it with a copy button.
{% endhint %}
