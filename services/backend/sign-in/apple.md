# Apple

Players sign in with Sign in with Apple, in the browser or on Apple devices with Apple's ID token.

| | |
| --- | --- |
| Player id | `oidc-apple:<hash>` |
| You need | an Apple Developer Program membership (paid) |
| Browser sign-in | yes |
| Tested with a real account | pending |

We tested recorded Apple responses. Verification with a live Apple account is pending. Before release, test sign-in with your app’s Apple configuration.

## Set it up at Apple

1. In Certificates, Identifiers & Profiles, turn on **Sign in with Apple** for your app's identifier (its bundle ID).
2. For browser sign-in, create a **Services ID**, turn on Sign in with Apple for it, and add your domain and the dashboard's redirect URI as a return URL. Apple only accepts `https` return URLs on a domain you own.

## On the dashboard

**Auth → Apple → Set up**: client IDs are the **Services ID** first (browser sign-in uses it), then your app's **bundle ID** (Apple signs tokens on devices for it). **Add**, switch it on, **Test sign-in**.

## In the game

```csharp
// On Apple platforms: ASAuthorizationAppleIDCredential.identityToken, as a string.
await PurrServices.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Apple, identityToken));

// Anywhere else:
await PurrServices.auth.SignInWithBrowserAsync("apple", prompt => ShowCode(prompt));
```

## Good to know

- Apple gives the name only on a player's first sign-in, and never to a server: pass it as the display name yourself if you have it.
