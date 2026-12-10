# Twitch

Players sign in with their Twitch account.

| | |
| --- | --- |
| Player id | `oidc-twitch:<hash>` |
| You need | a Twitch account (free) |
| Browser sign-in | yes |
| Tested with a real account | yes |

## Set it up at Twitch

1. [dev.twitch.tv/console](https://dev.twitch.tv/console) → **Applications** → **Register Your Application**.
2. **OAuth Redirect URLs**: the redirect URI from the dashboard's setup form. **Category**: Game Integration. **Client type**: Confidential (the secret is not used).
3. Open the app with **Manage** and copy its **Client ID**.

## On the dashboard

**Auth → Twitch → Set up**, paste the Client ID, **Add**, switch it on, **Test sign-in**.

## In the game

```csharp
await PurrServices.instance.auth.SignInWithBrowserAsync("twitch", prompt => ShowCode(prompt));

// Or with an ID token from Twitch's OIDC flow in the game.
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Twitch, idToken));
```
