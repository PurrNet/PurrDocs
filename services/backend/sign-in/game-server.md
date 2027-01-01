---
icon: server
description: Let your own server sign a player in by an id from your own accounts, and hand the session to the game.
---

# Your game server

If you have your own accounts and your own server, the server can sign players in by any id you choose. It gives the session to the player's game. PlayFab calls this a server custom id.

| | |
| --- | --- |
| Player id | `server:<hash of your id>` |
| You need | A server with your project's [secret key](../README.md#three-keys-three-jobs) |
| In the browser | No |

## Turn it on

On the dashboard, go to **Players → Sign-in** and turn **Server sign-in** on.

{% hint style="warning" %}
Leave it off if you don't use it. While it is on, someone who has your secret key can sign in as any of these players. They can't reach players who signed in another way.
{% endhint %}

## On your server

```csharp
var secretKey = Environment.GetEnvironmentVariable("PURR_SECRET_KEY");
var signIn = ServerSignInClient.ForProject(secretKey);

var session = await signIn.SignInPlayerAsync("account-42", "Mittens");
if (session.success)
    SendToPlayer(session.data.sessionToken);
```

Send the token to that player's game only. The same id is always the same player.

## In the game

```csharp
await PurrServices.auth.UseSessionAsync(sessionToken);
```

The player is now signed in, like with every other way in.

## Good to know

* **An id has 1 to 128 characters:** letters, digits and `_ . : @ + -`.
* **Use the same scope on both sides.** `ForProject` uses `production`, unless you pass another [scope](../README.md#scopes).

## Next

* [Game servers](../game-servers.md): change a player's data, stats and items from your server.
* [Your own accounts](your-own-openid.md): if your accounts have OpenID Connect, you need no server for this.
