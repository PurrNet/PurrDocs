---
description: Sign players in with Sign in with Apple, on Apple devices or in the browser.
---

# Apple

Players sign in with their Apple Account, on Apple devices or in the browser.

{% hint style="info" %}
**Coming soon.** You can't turn this on for your project yet. This page shows how it will work.
{% endhint %}

| | |
| --- | --- |
| Player id | `oidc-apple:<hash>` |
| You need | An Apple Developer Program membership (paid) |
| In the browser | Yes |

## Set it up at Apple

1. In **Certificates, Identifiers & Profiles**, turn on **Sign in with Apple** for your app's identifier.
2. For the browser, also create a **Services ID** and turn on **Sign in with Apple** for it. Add your domain, and the redirect URI from the dashboard as the return URL. Apple only takes `https` addresses on a domain you own.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Apple**. Enter the Services ID, then a comma, then your app's bundle ID. The browser uses the first one, and your app's tokens use the second. Press **Add** and turn it on.

## In the game

On Apple devices, pass the `identityToken` of the `ASAuthorizationAppleIDCredential` as a string:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.Apple, identityToken, playerName));
```

Anywhere else, use the browser:

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    OpenIdProviders.Apple,
    prompt => codeLabel.text = prompt.userCode);
```

## Good to know

* **Apple gives the player's name once,** to your app, on their first sign-in. Pass it as `playerName` then.

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Deleting accounts](../accounts.md): Apple asks for a delete button in every app with accounts.
