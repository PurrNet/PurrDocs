---
description: Sign players in with Facebook Login on Android, PC and the web.
---

# Facebook

Players sign in with their Facebook account. Your game gets an access token from Facebook's SDK and passes it on.

| | |
| --- | --- |
| Player id | `facebook:<hash>` |
| You need | A Meta developer account (free) |
| In the browser | No |

## Set it up at Meta

1. At [Meta for Developers](https://developers.facebook.com), press **Create app** and choose the use case for logging in with Facebook. You can skip the business portfolio.
2. Under **App settings → Basic**, copy the **App ID** and the **App secret**.

{% hint style="warning" %}
While the app is in development mode, only you and the people under **App roles** can sign in. Publish it before you release.
{% endhint %}

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Facebook**. Enter the App ID and the App secret, press **Save** and turn it on.

## In the game

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.Facebook(AccessToken.CurrentAccessToken.TokenString));
```

## Limited Login on iOS

On iOS, Facebook's SDK can use Limited Login, which gives another kind of token. It has its own row, **Facebook (Limited Login, iOS)**, which is **coming soon**: you can't turn it on yet. The game will pass the token like this:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.Facebook, authenticationToken));
```

## Good to know

* **The player's name** is their name on Facebook.
* **Limited Login gives another player id,** `oidc-facebook:<hash>`. Someone who uses both has two accounts, unless they [link](README.md#one-account-several-ways-in) them.
* **A new Meta developer account** has to be verified with a phone number or a credit card. If a button on Meta's page seems to do nothing, look for a box that asks for your password.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [Google](google.md): an account that also works in the browser.
