---
description: Sign Android players in with their Google Play Games profile.
---

# Google Play Games

Players on Android sign in with their Play Games profile, without typing anything.

{% hint style="info" %}
**Coming soon.** You can't turn this on for your project yet. This page shows how it will work.
{% endhint %}

| | |
| --- | --- |
| Player id | `google-play-games:<hash>` |
| You need | A Google Play Console account (one payment) |
| In the browser | No |

## Set it up at Google

1. In Play Console, open **Play Games Services → Configuration** and copy your game's **application ID**. It is the number under its name.
2. Add a credential of the type **Game server**. It uses a **Web application** OAuth client in Google Cloud. Copy that client's **ID** and **secret**.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Google Play Games**. Enter the application ID, the web client ID and the client secret, and press **Save**. **Check with Google** tells you whether the secret is right. Then turn it on.

## In the game

Set up the Play Games plugin with the web client ID, not the Android one. Then ask for a code and pass it on:

```csharp
PlayGamesPlatform.Instance.RequestServerSideAccess(false, async code =>
{
    await PurrServices.auth.SignInAsync(SignIn.GooglePlayGames(code));
});
```

## Good to know

* **The player's name** is their Play Games name.
* **A code works once.** Ask for a new one for every sign-in.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [Google](google.md): a Google account, on any platform.
