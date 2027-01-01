---
description: Sign players in with their Twitch account.
---

# Twitch

Players sign in with their Twitch account, on any platform.

| | |
| --- | --- |
| Player id | `oidc-twitch:<hash>` |
| You need | A Twitch account (free) |
| In the browser | Yes |

## Set it up at Twitch

1. In the [Twitch developer console](https://dev.twitch.tv/console), go to **Applications → Register Your Application**.
2. Under **OAuth Redirect URLs**, add the redirect URI that the dashboard shows when you press **Set up**.
3. Choose the category **Game Integration** and the client type **Confidential**. You don't need the secret.
4. Open the app with **Manage** and copy its **Client ID**.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Twitch**. Paste the client ID, press **Add** and turn it on. **Test sign-in** tries it with your own account.

## In the game

```csharp
await PurrServices.auth.SignInWithBrowserAsync(
    OpenIdProviders.Twitch,
    prompt => codeLabel.text = prompt.userCode);
```

If your game runs Twitch's OpenID Connect sign-in itself, pass the ID token:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.Twitch, idToken));
```

## Good to know

* **Twitch doesn't give the player's name.** After a sign-in in the browser, the player is called `Player_` and some letters. From the game, pass a name as the third argument of `SignIn.OpenId`.

## Next

* [Sign-in](README.md): the code for the browser, the saved session, and adding a second way in.
* [Discord](discord.md): another account that many players have.
