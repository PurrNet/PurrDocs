# Battle.net

Players sign in with their Battle.net account.

| | |
| --- | --- |
| Player id | `oidc-battlenet:<hash>` |
| You need | a Battle.net developer account (free) |
| Browser sign-in | no: the token comes from your game or launcher |
| Tested with a real account | not yet |

{% hint style="warning" %}
Not yet tested with a real Battle.net account: built from Blizzard's documentation and tested against recordings. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## Set it up at Blizzard

[develop.battle.net](https://develop.battle.net) → **API Access** → **Create Client**. Copy the **Client ID**.

## On the dashboard

**Auth → Battle.net → Set up**, paste the Client ID, **Add**, switch it on.

## In the game

Sign the player in with Battle.net's OAuth flow with the `openid` scope, and send the `id_token` it returns:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.BattleNet, idToken));
```
