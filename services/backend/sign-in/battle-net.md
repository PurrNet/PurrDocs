---
description: Sign players in with their Battle.net account.
---

# Battle.net

Players sign in with their Battle.net account. Your game or launcher gets an ID token from Battle.net and passes it on.

| | |
| --- | --- |
| Player id | `oidc-battlenet:<hash>` |
| You need | A Battle.net account with a Battle.net Authenticator (free) |
| In the browser | No |

## Set it up at Blizzard

1. Sign in to the [Battle.net developer portal](https://develop.battle.net).
2. Go to **API Access → Create Client**.
3. Copy the **Client ID**.

{% hint style="info" %}
**Does the portal keep showing the login page?** It only lets in accounts with an authenticator, and doesn't say so. Go to **Security** at [account.battle.net](https://account.battle.net), add a phone number, and attach the authenticator with the **Battle.net Mobile** app. Then sign in to the portal again.
{% endhint %}

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Battle.net**. Paste the client ID, press **Add** and turn it on.

## In the game

Sign the player in with Battle.net's OAuth, with the scope `openid`. Then pass on the `id_token` it gives you:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.BattleNet, idToken, playerName));
```

## Good to know

* **Pass the player's name yourself,** or the player is called `Player_` and some letters.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [Steam](steam.md): sign players of the Steam version in.
