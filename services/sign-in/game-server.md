---
icon: server
---

# Your game server

Your own server signs a player in by an id of its own accounts, like PlayFab's server custom id, and hands the session to the game.

| | |
| --- | --- |
| Player id | `server:<hash of your id>` |
| You need | a server of your own holding the project's **secret** key |
| Tested | yes |

## Switch it on only if you run such a server

With **Your game server** on, anyone holding the project's secret key can sign in as any of these players. It never reaches players of the other ways in: a `server:` id cannot be a Steam or Google player. It is off by default, so a leaked secret key does nothing to a game that never used it.

## On your server

```csharp
// The secret key comes from the server's environment: never ship it in a game build.
var server = new ServerSignInClient(serverUrl, Environment.GetEnvironmentVariable("PURR_SECRET_KEY"));
var session = await server.SignInPlayerAsync("account-42", "Mittens");
// Send session.data.sessionToken to that player's game only.
```

Ids are 1 to 128 characters: letters, digits and `_` `.` `:` `@` `+` `-`. The same id is the same player every time.

## In the game

```csharp
var result = await PurrServices.instance.auth.UseSessionAsync(sessionToken);
```

The game keeps the token only after PurrNet confirms it is a live session of this project.
