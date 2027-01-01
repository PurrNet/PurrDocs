---
description: Sign players in with the Game Center account they already use on iPhone, iPad, Mac and Apple TV.
---

# Game Center

Players on iPhone, iPad, Mac and Apple TV sign in with their Game Center account, without typing anything.

{% hint style="info" %}
**Coming soon.** You can't turn this on for your project yet. This page shows how it will work.
{% endhint %}

| | |
| --- | --- |
| Player id | `game-center:<hash>` |
| You need | An Apple Developer Program membership (paid) |
| In the browser | No |

## Set it up at Apple

Turn on Game Center for your app in App Store Connect, and copy the app's bundle ID.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Game Center**. Enter the bundle IDs of your iOS, macOS and tvOS apps, up to five. Press **Save** and turn it on.

## In the game

Right before you sign in, ask GameKit for a signature with `GKLocalPlayer.local.fetchItems(forIdentityVerificationSignature:)`. In Unity, Apple's GameKit plugin has this call. Pass what it answers:

```csharp
var identity = new GameCenterIdentity
{
    PublicKeyUrl = publicKeyUrl,
    Signature = signature,
    Salt = salt,
    Timestamp = timestamp,
    TeamPlayerId = teamPlayerId, // GKLocalPlayer.local.teamPlayerID
    BundleId = Application.identifier,
};

await PurrServices.auth.SignInAsync(
    SignIn.GameCenter(identity, displayName: alias));
```

## Good to know

* **Pass the player's alias as the name,** because Apple doesn't give it to a server.
* **A signature works for five minutes.** Ask for a new one for every sign-in.
* **Apple Arcade games** sign with another id, `gamePlayerID`, and can't use this.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [Apple](apple.md): Sign in with Apple, which also works in the browser.
