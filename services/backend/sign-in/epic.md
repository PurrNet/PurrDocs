---
description: Sign players in with their Epic Games account through Epic Account Services.
---

# Epic Games

Players sign in with their Epic Games account. Your game gets an ID token from the EOS SDK and passes it on.

| | |
| --- | --- |
| Player id | `oidc-epic:<hash>` |
| You need | An Epic developer organization, and a domain you can verify |
| In the browser | No |

{% hint style="warning" %}
**Plan ahead for your release.** Epic reviews your application before the public can use it, and wants your website and privacy policy on a domain you verified. You can test with your own accounts before that.
{% endhint %}

## Set it up at Epic

**Verify your domain** in the [Epic developer portal](https://dev.epicgames.com/portal):

1. Go to **Organization → Settings → Domains → Add Domain**. Type the domain exactly as your website uses it, with or without `www`.
2. Add the **Domain Secret** that Epic shows as a **TXT** record on the domain (name `@`).
3. Press **Check TXT record**.

**Create the client:**

1. In your product, go to **Product Settings → Clients** and accept the agreement.
2. Press **Add New Client**, with a new policy of the type **GameClient**.
3. Copy its **Client ID**. Your game's EOS SDK needs the secret, but PurrNet doesn't.

**Create the application:**

1. Go to **Epic Account Services → Create Application**. The organization's owner has to accept its agreement first.
2. Under **Brand settings**, enter the name, the website, the privacy policy and a logo of 128 × 128 pixels.
3. Under **Linked clients**, pick the client you created, and save.
4. Press **Submit for review** before you release.

## Turn it on

On the dashboard, go to **Players → Sign-in** and press **Set up** next to **Epic Games**. Paste the client ID, press **Add** and turn it on.

## In the game

Log in with Epic Account Services in the EOS SDK, with the scope `basic_profile`. Then copy the ID token with `EOS_Auth_CopyIdToken` and pass it on:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.OpenId(OpenIdProviders.Epic, idToken, playerName));
```

## Good to know

* **Epic's token doesn't have the player's name.** Pass it as `playerName`, or the player is called `Player_` and some letters.
* **Without `basic_profile`,** Epic shows the player a page about missing permissions first.
* **Lost the client's secret?** Epic shows it once. The page **SDK Download & Credentials** has it again under **Credentials header file**.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [EOS transport](../../../systems-and-modules/transports/eos-transport.md): connect players over Epic's network.
