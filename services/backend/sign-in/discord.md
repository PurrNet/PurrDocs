---
description: Sign players in with their Discord account, with an access token from the Discord Social SDK or OAuth2.
---

# Discord

Players sign in with their Discord account. Your game gets an access token from Discord and passes it on.

| | |
| --- | --- |
| Player id | `discord:<hash>` |
| You need | A Discord application (free) |
| In the browser | No |

## Set it up at Discord

1. In the [Discord developer portal](https://discord.com/developers/applications), press **New Application**.
2. Under **OAuth2 → Redirects**, add the redirect that your game's sign-in uses.
3. Copy the **Application ID** from **General Information**.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Discord**. Paste the application ID, press **Save** and turn it on.

## In the game

Get an access token with the scope `identify`, from the [Discord Social SDK](https://discord.com/developers/docs/discord-social-sdk/overview) or with OAuth2 and PKCE. Then pass it on:

```csharp
await PurrServices.auth.SignInAsync(SignIn.Discord(accessToken));
```

## Good to know

* **The player's name** is their Discord display name.
* **The token has to come from your application.** One from another application is refused, and so is one without the scope `identify`.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [Friends](../friends.md): let players add each other.
