---
description: Sign players in with a personal Microsoft account, or with a work or school account too.
---

# Microsoft

Players sign in with the Microsoft account they use for Xbox, Outlook or Windows. You can allow work and school accounts too.

| | |
| --- | --- |
| Player id | `oidc-microsoft:<hash>`, or `oidc-microsoft-personal:<hash>` |
| You need | An Azure account (free) |
| In the browser | Yes |

## Set it up at Microsoft

1. In the Azure portal, go to **Microsoft Entra ID → App registrations → New registration**.
2. For the supported account types, pick the one that has both Entra ID tenants and personal Microsoft accounts.
3. For the redirect URI, choose the platform **Web** and add the redirect URI that the dashboard shows when you press **Set up**.
4. Open **Authentication → Settings**, turn on **ID tokens (used for implicit and hybrid flows)** and save.
5. Copy the **Application (client) ID** from the app's overview.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to one of the two rows:

* **Microsoft (personal, work and school accounts)** lets in anyone with a Microsoft account.
* **Microsoft (personal accounts only)** leaves out companies and schools.

Paste the client ID, press **Add** and turn it on. **Test sign-in** tries it with your own account.

## In the game

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    OpenIdProviders.Microsoft,
    prompt => codeLabel.text = prompt.userCode);
```

If your game gets an ID token from MSAL, pass that:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.Microsoft, idToken));
```

For the row with personal accounts only, use `OpenIdProviders.MicrosoftPersonal`.

## Good to know

* **The two rows give different player ids.** Choose one and keep it.
* **Work and personal accounts are different players,** even when they belong to the same person.
* **Redirect URIs need `https`.** Microsoft takes plain `http` only for `localhost`.

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Player data](../player-data.md): save something for the player who signed in.
