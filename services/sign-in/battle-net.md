# Battle.net

Players sign in with their Battle.net account.

| | |
| --- | --- |
| Player id | `oidc-battlenet:<hash>` |
| You need | a Battle.net account with a **Battle.net Authenticator** attached (free) |
| Browser sign-in | no: the token comes from your game or launcher |
| Tested with a real account | yes |

## Set it up at Blizzard

{% hint style="warning" %}
**Login keeps looping back to the login page?** Blizzard's developer portal only lets in accounts with a **Battle.net Authenticator**, even though the same account signs in to battle.net normally, and it gives no error, just the login page again.

1. Sign in at [account.battle.net](https://account.battle.net) → **Security**. The account needs a phone number first (one that no other Battle.net account uses).
2. Install the **Battle.net Mobile** app, sign in, and attach the authenticator. The Security page then shows it as **Active**.
3. Open [develop.battle.net](https://develop.battle.net) and **sign in again** (an older login is not enough), approving it in the app.

If you use "Continue with Google" and it picks the wrong Google account, sign out of Google first or sign in with your Battle.net email and password.
{% endhint %}

[develop.battle.net](https://develop.battle.net) → **API Access** → **Create Client**. Copy the **Client ID**.

## On the dashboard

**Auth → Battle.net → Set up**, paste the Client ID, **Add**, switch it on.

## In the game

Sign the player in with Battle.net's OAuth flow with the `openid` scope, and send the `id_token` it returns:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.BattleNet, idToken));
```
