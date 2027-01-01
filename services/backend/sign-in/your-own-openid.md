---
description: Sign players in with Auth0, Keycloak, Okta or your studio's own accounts, through OpenID Connect.
---

# Your own accounts (OpenID Connect)

If your studio already has accounts for its players, use them to sign in. Any service that gives out OpenID Connect ID tokens works, such as Auth0, Keycloak, Okta, or one you run yourself.

| | |
| --- | --- |
| Player id | `oidc-<name>:<hash>` |
| You need | The service's issuer address and a client ID |
| In the browser | Yes, if the service can answer with an ID token (implicit flow) |

## Set it up at your service

Create an application for your game and copy its client ID. For the browser, also:

1. Allow the implicit flow with an ID token. Auth0 calls it **Implicit**.
2. Add the redirect URI that the dashboard shows when you press **Set up**.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Your own OpenID service**. Fill in:

| Field | |
| --- | --- |
| **Name** | Up to 20 lower-case letters, digits and hyphens, like `my-accounts`. It is part of every player id and can't change later. |
| **Issuer** | The service's `https` address. `/.well-known/openid-configuration` has to work after it. Auth0's ends in a slash. |
| **Client IDs** | Up to five, with commas between them. The browser uses the first. |

Press **Add** and turn it on. **Test sign-in** tries it with your own account.

## In the game

Use the name you chose:

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    "my-accounts",
    prompt => codeLabel.text = prompt.userCode);
```

If your game already has an ID token, pass that:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId("my-accounts", idToken));
```

## Good to know

* **The player's name** is the token's `name`, if it has one.
* **Tokens have to be signed with RS256 or ES256,** and can be valid for 25 hours at most.
* **The issuer has to be reachable from the internet,** so an address in your own network doesn't work.

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Your game server](game-server.md): if your accounts have no OpenID Connect.
