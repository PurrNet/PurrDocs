# Google Play Games

Players on Android sign in with their Play Games profile.

| | |
| --- | --- |
| Player id | `google-play-games:<hash>` |
| You need | a Google Play Console account (one-time fee) with Play Games Services set up |
| Browser sign-in | no |
| Tested with a real account | not yet |

{% hint style="warning" %}
Not yet tested with a real Play Games account: built from Google's documentation and tested against recordings. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## Set it up at Google

1. In Play Console → **Play Games Services** → **Configuration**, note your game's **application ID** (the number under its name).
2. Add a credential of type **Game server**. It points to a **Web application** OAuth client in Google Cloud: copy that client's **ID** and **secret**.

## On the dashboard

**Auth → Google Play Games → Set up**: application ID, web client ID, client secret. **Save**, then **Check with Google** (it tells a right secret from a wrong one without a player), and switch it on. The secret is stored encrypted and never shown again.

## In the game

Set up the Play Games plugin with the **web** client ID (not the Android one), then:

```csharp
PlayGamesPlatform.Instance.RequestServerSideAccess(false, async code =>
{
    await PurrServices.instance.auth.SignInAsync(SignIn.GooglePlayGames(code));
});
```

The code is single-use: request a new one for every sign-in. The player's name is their Play Games name.
