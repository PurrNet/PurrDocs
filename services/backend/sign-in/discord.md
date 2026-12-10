# Discord

Players sign in with their Discord account. The game sends a Discord access token; we ask Discord whose it is and which application it was issued to.

| | |
| --- | --- |
| Player id | `discord:<hash>` |
| You need | a Discord application (free) |
| Browser sign-in | no: the game gets the token |
| Tested with a real account | yes |

## Set it up at Discord

1. [discord.com/developers/applications](https://discord.com/developers/applications) → **New Application**.
2. **OAuth2** → **Redirects**: add the redirect your game's sign-in uses (the Discord Social SDK, or OAuth2 with PKCE).
3. Copy the **Application ID** from **General Information** (it is also the Client ID on the OAuth2 page).

## On the dashboard

**Auth → Discord → Set up**, paste the Application ID, **Save**, switch it on. No secret is stored: Discord checks the token itself.

## In the game

Get an OAuth2 access token with the **identify** scope, issued to your application, then:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.Discord(accessToken));
```

The player's name is their Discord display name.

## Good to know

- A token issued to another Discord application is refused, even for the same person.
- Without the `identify` scope Discord does not say who the player is, and the sign-in is refused.
