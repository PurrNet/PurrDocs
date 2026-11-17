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
| Tested with a real account | not yet | not yet |

{% hint style="warning" %}
Not yet tested with a real Facebook account: built from Meta's documentation and tested against recordings. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## Set it up at Meta

1. [developers.facebook.com](https://developers.facebook.com) → **Create app**, use case "Authenticate and request data from users with Facebook Login".
2. **App settings → Basic**: copy the **App ID** and **App secret**.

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
