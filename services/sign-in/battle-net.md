# Battle.net

Players sign in with their Battle.net account.

| | |
| --- | --- |
| Player id | `oidc-battlenet:<hash>` |
| You need | a Battle.net developer account (free) |
| Browser sign-in | no: the token comes from your game or launcher |
| Tested with a real account | yes |

## Set it up at Blizzard

[develop.battle.net](https://develop.battle.net) → **API Access** → **Create Client**. Copy the **Client ID**.

{% hint style="info" %}
The developer portal needs a **Battle.net Authenticator** on your account. Without one its sign-in sends you back to the login page over and over. Attach the authenticator (Battle.net Mobile app) under **Account → Security**, then sign in to the portal again.
{% endhint %}

## On the dashboard

**Auth → Battle.net → Set up**, paste the Client ID, **Add**, switch it on.

## In the game

Sign the player in with Battle.net's OAuth flow with the `openid` scope, and send the `id_token` it returns:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.BattleNet, idToken));
```
