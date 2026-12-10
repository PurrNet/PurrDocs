# Google

Players sign in with their Google account, in the browser or in the game with Google's ID token.

| | |
| --- | --- |
| Player id | `oidc-google:<hash>` |
| You need | a Google Cloud project (free) |
| Browser sign-in | yes |
| Tested with a real account | yes |

## Set it up at Google

1. In Google Cloud Console, [create a project](https://console.cloud.google.com/projectcreate) for your game, or pick one.
2. Open [Google Auth Platform](https://console.cloud.google.com/auth/overview) and press **Get started**: your game's name, a support email, audience **External**, a contact email. This is what players see on Google's sign-in page.
3. Under **Audience → Test users**, add your own Google account. While the app is in *Testing*, only test users can sign in; everyone else gets an error from Google. Press **Publish app** there before you release.
4. **Clients → Create client**, type **Web application**. Under **Authorized redirect URIs**, add the redirect URI from the dashboard's setup form. Copy the **Client ID** (it ends in `.apps.googleusercontent.com`). The client secret is not needed.

## On the dashboard

**Auth → Google → Set up**, paste the Client ID, **Add**, switch it on, then **Test sign-in**.

If your Android or iOS app signs in with Google itself, add its client IDs too, comma-separated after the web one (up to 5). Browser sign-in uses the first.

## In the game

```csharp
// No token in the game: the player signs in in a browser.
await PurrServices.instance.auth.SignInWithBrowserAsync("google", prompt => ShowCode(prompt));

// Or with an ID token from Google Sign-In / Credential Manager on the device.
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Google, idToken));
```

## Good to know

- Google writes its issuer both as `https://accounts.google.com` and `accounts.google.com`; both are accepted and give the same player.
- Which client ID Google puts in an iOS app's token has not been confirmed. If an iOS sign-in is refused as "issued for a different application", add the iOS client ID to the list.
