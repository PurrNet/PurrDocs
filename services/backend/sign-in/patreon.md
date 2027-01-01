---
description: Sign players in with their Patreon account in the browser, or link it to the account they already have.
---

# Patreon

Players sign in with their Patreon account, or link it to the account they already have. They do that on Patreon's page in the browser, because Patreon has no SDK for games.

| | |
| --- | --- |
| Player id | `patreon:<hash>` |
| You need | A Patreon creator account (free) |
| In the browser | Yes |

## Set it up at Patreon

1. On [Patreon's client page](https://www.patreon.com/portal/registration/register-clients), press **Create Client** and choose API version 2.
2. Under **Redirect URIs**, add the redirect URI that the dashboard shows when you press **Set up**.
3. Copy the **Client ID** and the **Client Secret**.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Patreon**. Paste the client ID and the client secret, press **Save** and turn it on. **Test sign-in** tries it with your own account.

## In the game

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    SignInProviders.Patreon,
    prompt => codeLabel.text = prompt.userCode);
```

For a "Link Patreon" button, when the player is already signed in:

```csharp
await PurrServices.links.LinkWithBrowserAsync(
    SignInProviders.Patreon,
    prompt => codeLabel.text = prompt.userCode);
```

If your game opens Patreon's page itself, pass the code that Patreon answers with, and the redirect URI you used. That URI has to be on your Patreon client too:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.Patreon(code, redirectUri));
```

## Good to know

* **The player's name** is their full name on Patreon.
* **You can't read a player's membership tier** through this sign-in, so it can't unlock rewards for patrons.
* **Each code from Patreon works once.**

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Discord](discord.md): another account that many players have.
