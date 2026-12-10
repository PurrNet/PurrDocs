# Microsoft

Players sign in with a Microsoft account: a personal one (Outlook, Xbox, Skype), and if you choose, a work or school one.

| | |
| --- | --- |
| Player id | `oidc-microsoft:<hash>`, or `oidc-microsoft-personal:<hash>` |
| You need | an Azure account (free) |
| Browser sign-in | yes |
| Tested with a real account | yes, with a personal account |

There are two rows on the dashboard:

- **Microsoft (personal, work and school accounts)**: anyone with any Microsoft account.
- **Microsoft (personal accounts only)**: personal accounts, no organisations.

## Set it up at Microsoft

1. Azure portal → **Microsoft Entra ID** → **App registrations** → **New registration**.
2. **Supported account types**: "Any Entra ID Tenant + Personal Microsoft accounts" (the wording changes between portal versions; pick the one that includes both).
3. **Redirect URI**: platform **Web**, the redirect URI from the dashboard's setup form.
4. Open **Authentication** (under Manage), its **Settings** tab, and turn on **ID tokens (used for implicit and hybrid flows)**. Save.
5. Copy the **Application (client) ID** from the app's Overview.

{% hint style="warning" %}
Microsoft accepts plain `http` redirect URIs only on `localhost`. Use your real `https` address everywhere else.
{% endhint %}

## On the dashboard

**Auth → Microsoft (...) → Set up**, paste the Application (client) ID, **Add**, switch it on, **Test sign-in**. The same client ID works for both rows.

## In the game

```csharp
await PurrServices.instance.auth.SignInWithBrowserAsync("microsoft", prompt => ShowCode(prompt));

// Or with an ID token from MSAL on the device.
await PurrServices.instance.auth.SignInAsync(SignIn.OpenId(OpenIdProviders.Microsoft, idToken));
```

## Good to know

- A player from an organisation is a different player from the same person's personal account, and players of two organisations never share an id.
- Microsoft's personal-account tokens are dated five minutes back and live 24 hours; that is expected.
