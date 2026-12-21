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
| [Apple](apple.md) | Sign in with Apple | yes | pending |
| [Game Center](game-center.md) | Game Center on iPhone, iPad, Mac, Apple TV | no | pending |
| [Google Play Games](google-play-games.md) | their Play Games profile on Android | no | pending |
| [Meta Quest](meta-quest.md) | their Meta account on Quest | no | yes |
| [Facebook](facebook.md) | Facebook Login, or Limited Login on iOS | no | Facebook Login verified, Limited Login pending |
| [Epic Games](epic.md) | their Epic account | no | yes |
| [Battle.net](battle-net.md) | their Battle.net account | no | yes |
| [Your own accounts (OpenID)](your-own-openid.md) | your Auth0, Keycloak or own accounts | yes | yes, with a test issuer |
| [Your game server](game-server.md) | an id your server vouches for | n/a | yes |

**Pending** means we’ve tested parts of the sign-in flow using recorded responses or a signing certificate. Live verification with a real account or device is still pending. Before release, test sign-in on your target device.

## Signing in from the game

Every way in is a `SignIn`, made with the method for its provider. The same value signs in or links:

```csharp
var result = await PurrServices.auth.SignInAsync(SignIn.Steam(ticketHex));
if (!result.success) Debug.LogError(result.error);
```

A missing field is caught before anything is sent: `SignIn.Problem` says what is missing.

**Browser sign-in** is for services that have a sign-in page (Google, Microsoft, Twitch, Apple, Steam, your own OpenID service). The game holds no token at all: it shows the player a link and a short code, and the player signs in in any browser.

```csharp
var result = await PurrServices.auth.SignInWithBrowserAsync("google", prompt =>
    Debug.Log($"Open {prompt.url} and check the code {prompt.userCode}"));
```

## Coming back: the saved session

A successful sign-in is saved on the device (`PlayerPrefs`), so the next start of the game doesn't need the player to sign in again. Check it with the service before using it:

```csharp
if (PurrServices.auth.isAuthenticated)
{
    var check = await PurrServices.auth.ValidateSessionAsync();
    if (!check.success && !PurrServices.auth.isAuthenticated)
        ShowSignIn(); // the session is gone: sign in again
}
else ShowSignIn();
```

- When the service says the session is gone (401), `ValidateSessionAsync` forgets it, and `isAuthenticated` turns `false`.
- Any other failure (no network, a timeout, a busy service) keeps the session, so starting the game offline does not sign the player out. Try again later.
- On success, `playerId` and `displayName` are filled in again and `onLoggedIn` fires.

`PurrServices.auth.Logout()` forgets the session on this device, closes the player's lobby connections and fires `onLoggedOut`.

## The player's name

The name other players see (on leaderboards, to friends) comes from the sign-in:

- Steam and Discord give their own name; Epic gives none, so the player starts as `Player_<hash>`.
- For a device, username, Game Center, Meta Quest or your own accounts, pass `displayName` to the `SignIn` method. Without one, the name the account already has is kept, or a new account gets `Player_<hash>`.
- **To rename a player,** sign them in again with the new `displayName`: each sign-in stores the name it was given. The name is at most **64** characters.

Leaderboards show the new name after the player's next stats or leaderboard request ([Stats & leaderboards](../stats-and-leaderboards.md)). Show names as plain text, never as rich text.

A backend that signs players in itself (a [standalone backend](../README.md)) owns the name instead: rename with `PurrServices.account.SetDisplayNameAsync(name)` (1 to 64 characters; control characters are removed). With PurrNet sign-in that call answers 501, because the name belongs to the PurrNet account. After a rename, `PurrServices.backendAuth.displayName` is the name the backend kept.

### Unique player names (standalone backend)

To stop two players from having the same name, add a `players` section to the [access policy](../access-policy.md):

```json
"players": { "uniqueNames": true, "releaseAfter": 86400 }
```

- Names are compared ignoring case, look-alike forms (full-width letters) and invisible characters. Each player keeps the spelling they typed.
- `SetDisplayNameAsync` with a name another player holds fails with `PlayerDataErrors.NameTaken` (`name_taken`). Nothing changes.
- A sign-in never fails because of a name. A new player whose name is taken gets it with a short suffix, like `Ash #1f3a`. A returning player who signs in with someone else's name keeps their own.
- A rename frees the old name at once. With `releaseAfter` (seconds, up to 90 days) the player's last old name stays theirs that long first. Deleting the account frees its name.
- Turning it on keeps the duplicates you already have. Only names given from then on are checked.
- Player names have their own pool, separate from [entity names](../entities.md#unique-names), and renaming a player has no item cost.

## One account, several ways in

A player who started on one device can add another way in, and from then on reach the same account, with the same data, from anywhere:

```csharp
await PurrServices.links.LinkAsync(SignIn.NewPassword("whiskers", "a password"));
await PurrServices.links.LinkWithBrowserAsync("google", prompt => ShowCode(prompt));
```

The player id never changes: it stays the id of the way the account was created. A way in that already has an account of its own cannot be linked (409 `identity_in_use`); accounts are never merged. An account has at most **10** ways in.

To list and remove them:

```csharp
var links = await PurrServices.links.GetAsync();
foreach (var link in links.data.links)
    Debug.Log($"{link.provider} {(link.primary ? "(first)" : "")} since {link.linkedAt}");

await PurrServices.links.UnlinkAsync(someLink.identityId);
```

- **The first way in stays.** It can't be unlinked (409 `primary_identity`), so an account always has a way in.
- **Unlinking signs out what that way in opened,** on every device, at once: whoever holds a sold Steam account or a shared Google one stops playing as this player. If the game unlinks the way in it is itself signed in with, it is signed out too.
- A username and password, or an email and password, added as a link exists only as that link: unlinking it deletes those credentials.

## On the dashboard

The **Player sign-in** page lists every way in, one row each. **Set up** opens what that one needs; once it is set up, switch it on. Rows with a sign-in page have **Test sign-in**: you sign in with your own account in a popup, and it shows which player id you would get. It creates nothing.

Each row also says how sign-ins with it went in the last 24 hours: how many signed in, how many were refused and why, and how many players went to the provider's sign-in page and never came back. A row in red means nobody got in that way: usually the app was deleted at the provider, its client ID changed, or the redirect URI is missing.

{% hint style="info" %}
Services that send players back to a web page (Google, Microsoft, Twitch, Apple, your own OpenID service) need PurrNet's **redirect URI** in their settings. The setup form for each shows it with a copy button.
{% endhint %}
