# Epic Games

Players sign in with their Epic account, through Epic Account Services.

| | |
| --- | --- |
| Player id | `oidc-epic:<hash>` |
| You need | an Epic developer organization, a **domain you can verify**, and Epic's review of your application |
| Browser sign-in | no: the token comes from the EOS SDK |
| Tested with a real account | not yet |

{% hint style="danger" %}
**Budget days, not minutes.** Epic requires your application's website and privacy policy to be on a domain you have verified with Epic (with a DNS record), and reviews the application before players can use it. Start this early.
{% endhint %}

{% hint style="warning" %}
Not yet tested with a real Epic account: built from Epic's documentation and tested against recordings. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## Set it up at Epic

1. [dev.epicgames.com](https://dev.epicgames.com/portal) → your product → **Product Settings → Clients** → **Add New Client**, with a policy that allows Epic Account Services login. Copy its **Client ID**.
2. **Epic Account Services** → create an application: website and privacy policy URLs on your verified domain (they must match it exactly, including `www` or not), the **Basic Profile** permission, and the client from step 1 linked. Submit it for review.

## On the dashboard

**Auth → Epic Games → Set up**, paste the Client ID, **Add**, switch it on.

## In the game

After an Epic Account Services login with the EOS SDK, copy the ID token (`EOS_Auth_CopyIdToken`) and send it:

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Epic, idToken));
```
