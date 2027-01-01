---
icon: key
description: Sign players in with their device, Steam, Google, a password or your own accounts, and let one player use several of them.
---

# Sign-in

A player signs in once, and every service knows them: saves, leaderboards, friends, lobbies and matchmaking. You can start with the device, which needs no account, and let players add Steam or Google later.

## Sign in with the device

Add **Device Sign-In** (**Add Component → PurrNet → Services**) to an object in your first scene. It signs the player in when the game starts, and calls **On Signed In** when it is done. There is nothing to set up and nothing to type.

[Device & password](device-and-password.md) shows the same from code.

## Sign in with an account

Turn on the ways in that you want on the dashboard, under **Players → Sign-in**. The game then passes what it got from Steam, Google or another service:

```csharp
var result = await PurrServices.auth.SignInAsync(
    SignIn.Steam(ticketHex));

if (result.success)
    Debug.Log($"Hello {PurrServices.auth.displayName}");
else
    Debug.LogError(result.error);
```

| Way in | From the game | In the browser |
| --- | --- | --- |
| [Device, username or email with a password](device-and-password.md) | Yes | |
| [Steam](steam.md) | Yes | Yes |
| [Google](google.md) | Yes | Yes |
| [Microsoft](microsoft.md) | Yes | Yes |
| [Twitch](twitch.md) | Yes | Yes |
| [Discord](discord.md) | Yes | |
| [Patreon](patreon.md) | Yes | Yes |
| [Meta Quest](meta-quest.md) | Yes | |
| [Facebook](facebook.md) | Yes | |
| [Epic Games](epic.md) | Yes | |
| [Battle.net](battle-net.md) | Yes | |
| [Your own accounts](your-own-openid.md) | Yes | Yes |
| [Your game server](game-server.md) | From your server | |
| [Apple](apple.md) | Coming soon | Coming soon |
| [Game Center](game-center.md) | Coming soon | |
| [Google Play Games](google-play-games.md) | Coming soon | |

## Sign in with the browser

With the browser, your game doesn't need the SDK of Steam or Google. It opens the sign-in page and shows a code. The player types the code on that page and signs in there:

```csharp
var result = await PurrServices.auth.SignInWithBrowserAsync(
    OpenIdProviders.Google,
    prompt => codeLabel.text = prompt.userCode);
```

Show the code in big letters, because the page doesn't have it. Show `prompt.url` too, in case the browser didn't open. The player has about 10 minutes and five tries.

## When the game starts again

The sign-in is saved on the device, so the player doesn't sign in every time. **Device Sign-In** takes care of that. If you sign in from code, check the saved session first:

```csharp
var auth = PurrServices.auth;
if (auth.isAuthenticated)
    await auth.ValidateSessionAsync();

if (!auth.isAuthenticated)
    ShowSignIn();
```

If the session has ended, `isAuthenticated` turns `false`. Without a connection it stays `true`, so a player who starts your game offline isn't signed out.

`PurrServices.auth.Logout()` signs the player out on this device.

## One account, several ways in

A player who started with the device can add another way in. From then on, both reach the same account and the same saves:

```csharp
await PurrServices.links.LinkAsync(
    SignIn.NewPassword("whiskers", "a password"));

await PurrServices.links.LinkWithBrowserAsync(
    OpenIdProviders.Google,
    prompt => codeLabel.text = prompt.userCode);
```

To list them, and to remove one:

```csharp
var links = await PurrServices.links.GetAsync();
foreach (var link in links.data.links)
    Debug.Log($"{link.provider}, first: {link.primary}");

await PurrServices.links.UnlinkAsync(oldLink.identityId);
```

## The player's name

`displayName` is the name other players see on leaderboards and in friend lists. Steam, Google, Microsoft, Facebook, Discord and Patreon give one. For the others, pass it yourself:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.Device(PurrDeviceSignIn.DeviceId(), "Mittens"));
```

Sign in again with another name to rename the player. A player who never had a name is called `Player_` and some letters. A name has 64 characters at most. Show it as plain text, not as rich text.

## Good to know

* **The player id never changes,** whatever the player adds later. It is `PurrServices.auth.playerId`.
* **Two accounts can't become one.** Adding a way in that already has its own account fails with `identity_in_use`.
* **The first way in stays.** Removing it fails with `primary_identity`. An account can have 10 ways in.
* **Removing a way in signs out everyone who used it,** on every device. That helps a player who sold or lost an account.
* **When a provider stops working,** its row on the **Sign-in** page turns red. Each row shows how many players got in during the last 24 hours, and why others didn't.

## Next

* [Device & password](device-and-password.md): sign in without an account from another service.
* [Steam](steam.md): the shortest setup of the platforms.
* [Player data](../player-data.md): save something for the player who signed in.
* [Deleting accounts](../accounts.md): the button that the app stores ask for.
