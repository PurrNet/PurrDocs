# Meta Quest

Players on Quest sign in with their Meta account.

| | |
| --- | --- |
| Player id | `meta-quest:<hash>` |
| You need | a Meta Horizon developer app with the **User ID** feature from Data Use Checkup |
| Browser sign-in | no |
| Tested with a real account | not yet |

{% hint style="warning" %}
Not yet tested with a real headset: built from Meta's documentation and tested against recordings. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## Set it up at Meta

1. In the Meta developer dashboard, open your app's **API** page and copy the **App ID** and **App Secret**.
2. Complete **Data Use Checkup** for the **User ID** feature. Without it, Quest reports every user id as `0`, and those sign-ins are refused.

## On the dashboard

**Auth → Meta Quest → Set up**: App ID and App Secret, **Save**, switch it on. The secret is stored encrypted.

## In the game

Right before signing in, get the user id (`Users.GetLoggedInUser()`) and a nonce (`Users.GetUserProof()`) from the Platform SDK:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.MetaQuest(userId, nonce, displayName: alias));
```

## Good to know

- Meta gives a server no name: pass the player's alias as the display name.
- Meta documents only its success answer, so a wrong App Secret looks like a refused sign-in for every player. If every Quest sign-in fails, check the secret first.
