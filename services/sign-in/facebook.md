# Facebook

Two ways, for two kinds of device:

- **Facebook Login** (Android, PC, web): the game sends a user access token.
- **Limited Login** (iOS): the game sends an ID token.

They are different providers, so the same person gets two players unless they link the two.

| | Facebook Login | Limited Login |
| --- | --- | --- |
| Player id | `facebook:<hash>` | `oidc-facebook:<hash>` |
| Dashboard row | Facebook | Facebook (Limited Login, iOS) |
| You need | App ID and App secret | App ID |
| Tested with a real account | yes | not yet |

{% hint style="warning" %}
Limited Login is not yet tested with a real iPhone: built from Meta's documentation and tested against recordings. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## Set it up at Meta

1. [developers.facebook.com](https://developers.facebook.com) → **Create app**, use case "Authenticate and request data from users with Facebook Login". You can skip connecting a business portfolio.
2. **App settings → Basic**: copy the **App ID** and **App secret**.

{% hint style="info" %}
**First time on Meta for Developers?** Registering asks you to verify your account with a mobile number (or a credit card). Meta also asks for your Facebook password again when you create the app and when you press **Show** on the App secret: look for the password box if a button seems to do nothing.

While the app is in **development** mode only people with a role on it (you, and anyone you add under **App roles**) can sign in, and the consent screen shows a "Submit for Login Review" notice; that is expected. Publish the app before players use it.
{% endhint %}

## Facebook Login

Dashboard: **Auth → Facebook → Set up**, App ID and App secret, **Save**, switch it on. We ask Facebook whether the token is valid and was issued to your app.

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.Facebook(AccessToken.CurrentAccessToken.TokenString));
```

## Limited Login (iOS)

Dashboard: **Auth → Facebook (Limited Login, iOS) → Set up**, the App ID as the client ID, **Add**, switch it on.

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Facebook, authenticationToken));
```
