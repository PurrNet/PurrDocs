# Epic Games

Players sign in with their Epic account, through Epic Account Services.

| | |
| --- | --- |
| Player id | `oidc-epic:<hash>` |
| You need | an Epic developer organization, a **domain you can verify**, and Epic's review of your application before release |
| Browser sign-in | no: the token comes from the EOS SDK |
| Tested with a real account | yes |

{% hint style="warning" %}
**Plan ahead for release.** Epic requires your application's website and privacy policy to be on a domain you have verified with Epic (with a DNS record), and reviews the application's brand before the public can use it. You can test before the review: a draft application signs in your own accounts, after an "Unverified Application" notice.
{% endhint %}

## Set it up at Epic

{% hint style="info" %}
**Before you start, in this order:**

1. **Verify your domain.** [dev.epicgames.com](https://dev.epicgames.com/portal) → **Organization → Settings → Domains → Add Domain**. Type the domain exactly as your website and privacy policy use it (`yourstudio.com` and `www.yourstudio.com` are different). Epic shows a 64-character **Domain Secret**: add it at your DNS host as a **TXT** record on the domain itself (name `@`), then press **Check TXT record**. It shows **Verified** once the record is public, usually within minutes. The record changes nothing about your website or email.
2. **Accept the agreements.** Opening **Product Settings → Clients** the first time asks you to accept the Epic Online Services agreement (**Review & accept**). The organization's owner also accepts the Epic Account Services agreement (**Organization → Agreements**).

If you sign in to the portal with Google and it picks the wrong Google account without asking, sign out of Google first or use "Use another account" on Google's page.
{% endhint %}

1. Your product → **Product Settings → Clients** → **Add New Client**. Under **Client policy** add a new one of type **GameClient**. Copy its **Client ID**. (Epic shows a client's secret only once; the **SDK Download & Credentials** page can show it again: **Credentials header file**, pick the client, **I understand**. Your game's EOS SDK needs it; PurrNet does not.)
2. **Epic Account Services** → **Create Application**, then fill its three tabs:
   - **Brand settings**: name, website and privacy policy URLs on your verified domain (they must match it exactly, including `www` or not), and a 128 × 128 logo (.png or .jpg, at most 64 KB). **Save draft.**
   - **Permissions**: **Basic Profile** is always on. **Save changes.**
   - **Linked clients**: pick the client from step 1. **Save changes.**

   The draft works for testing right away. **Submit for review** before release.

## On the dashboard

**Auth → Epic Games → Set up**, paste the Client ID, **Add**, switch it on.

## In the game

After an Epic Account Services login with the EOS SDK, copy the ID token (`EOS_Auth_CopyIdToken`) and send it:

```csharp
await PurrServices.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Epic, idToken));
```

## Good to know

- Request the `basic_profile` scope with `openid`. Without it Epic shows players a "Missing Permissions" page first.
- Epic's ID token carries no display name, so the player starts as `Player_<hash>`. Set a name from the game ([the player's name](README.md#the-players-name)).
- Epic's ID tokens last two hours. A player stays signed in to PurrNet with the session the sign-in gave them, not the token.
