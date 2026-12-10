# Your own accounts (OpenID Connect)

Accept sign-ins from any service that issues OpenID Connect ID tokens: Auth0, Keycloak, Okta, or the accounts system you run.

| | |
| --- | --- |
| Player id | `oidc-<name>:<hash>` |
| You need | an issuer, and the client ID it issues tokens for |
| Browser sign-in | yes, if the issuer returns an ID token to the browser ("implicit") |

## On the dashboard

**Auth → Your own OpenID service → Add**:

- **Name**: lower-case letters, digits and hyphens. It becomes part of every player id from this service, so pick one you keep.
- **Issuer**: the https URL whose `/.well-known/openid-configuration` describes the service. It must be a public hostname.
- **Client IDs**: up to 5, comma-separated; browser sign-in uses the first.

Add the dashboard's redirect URI to the service, switch it on, and **Test sign-in**.

{% hint style="info" %}
Auth0's issuer ends in a slash (`https://<tenant>.auth0.com/`), and its application must allow "Implicit".
{% endhint %}

## In the game

```csharp
await PurrServices.instance.auth.SignInWithBrowserAsync("my-accounts", prompt => ShowCode(prompt));
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId("my-accounts", idToken));
```

## What is checked

The token's signature against the issuer's published keys (RS256 or ES256 only), its issuer, its audience, and that it has not expired and does not claim to live longer than 25 hours. Nothing secret is stored, and no token of the player's is kept.
