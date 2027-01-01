---
description: Sign players in with their Google account, in the browser or with Google's own sign-in on the device.
---

# Google

Players sign in with their Google account, on any platform.

| | |
| --- | --- |
| Player id | `oidc-google:<hash>` |
| You need | A Google Cloud project (free) |
| In the browser | Yes |

## Set it up at Google

1. In Google Cloud, [create a project](https://console.cloud.google.com/projectcreate) for your game, or pick one.
2. Open [Google Auth Platform](https://console.cloud.google.com/auth/overview) and press **Get started**. Enter your game's name and a support email, and choose the audience **External**. Players see this on Google's page.
3. Under **Audience → Test users**, add your own Google account.
4. Go to **Clients → Create client** and choose **Web application**. Under **Authorized redirect URIs**, add the redirect URI that the dashboard shows when you press **Set up**.
5. Copy the **Client ID**. It ends in `.apps.googleusercontent.com`. You don't need the client secret.

{% hint style="warning" %}
Until you press **Publish app** under **Audience**, only your test users can sign in. Do that before you release.
{% endhint %}

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Google**. Paste the client ID, press **Add** and turn it on. **Test sign-in** tries it with your own account.

## In the game

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    OpenIdProviders.Google,
    prompt => codeLabel.text = prompt.userCode);
```

If your Android or iOS app uses Google's own sign-in, pass the ID token it gives you:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.Google, idToken));
```

## Good to know

* **Android and iOS apps have their own client IDs.** If you use their ID tokens, add those IDs after the web one, with commas between them, up to five. The browser uses the first.
* **"Issued for a different application"** means that the token's client ID isn't in that list.

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Google Play Games](google-play-games.md): the Android player's Play Games profile.
