# Patreon

Players sign in with their Patreon account, or link it to the account they already have. Patreon has no game SDK, so the player approves on Patreon's own page in their browser. Your game never handles a Patreon token.

| | |
| --- | --- |
| Player id | `patreon:<hash>` |
| You need | a Patreon client (free, needs a Patreon creator account) |
| Browser sign-in | yes |
| Tested with a real account | yes |

## Set it up at Patreon

1. [patreon.com/portal/registration/register-clients](https://www.patreon.com/portal/registration/register-clients) → **Create Client**. Choose API version 2.
2. Under **Redirect URIs**, add the redirect URI the dashboard shows on **Auth → Patreon** (it ends in `/play/sign-in/app/patreon`).
3. Copy the **Client ID** and the **Client Secret**.

## On the dashboard

**Auth → Patreon → Set up**. Paste the Client ID and the Client Secret, **Save**, and switch it on. The secret is stored encrypted and never shown again. **Test sign-in** signs in with your own Patreon account in a popup and shows the player id it gives. It creates nothing.

## In the game

The usual way is the browser. Your game shows a short code, and the player approves on Patreon's page:

```csharp
var auth = PurrServices.instance.auth;
var result = await auth.SignInWithBrowserAsync(SignInProviders.Patreon,
    prompt => codeLabel.text = $"Enter {prompt.userCode} on the page that opened");
```

To add Patreon to a player who is already signed in, for example from a "Link Patreon" button:

```csharp
await PurrServices.instance.links.LinkWithBrowserAsync(SignInProviders.Patreon);
```

If your game runs Patreon's page itself (for example, a desktop game with its own local redirect), send the authorization code and the redirect URI it was sent to. That redirect URI must also be on your Patreon client:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.Patreon(code, redirectUri));
```

The player's name is their Patreon full name.

## Good to know

- The game never sends a Patreon access token. Patreon cannot say which app a token was issued to, so the server exchanges the code for your client instead. A code issued to another Patreon app is refused, and so is a code that was already used.
- Patreon accepts `http://localhost` redirect URIs, so you can try it on your own machine.
- Only the `identity` scope is asked for. Reading a player's membership tier, for in-game perks, is not built yet.
- The player id is the same in the browser and with a code. Signing in and linking reach the same player.
