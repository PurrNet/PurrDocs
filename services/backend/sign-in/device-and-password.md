---
description: Sign players in with their device, a username or an email address, without an account from another service.
---

# Device & password

These ways in need no account from Steam, Google or anyone else. The device and the username work right away. You turn the email on first.

| | Player id | Set up |
| --- | --- | --- |
| Device | `system-uuid:<hash>` | Nothing |
| Username | `username-password:<hash>` | Nothing |
| Email | `email-password:<random>` | Turn it on under **Players → Sign-in** |

## Device

The player types nothing. Add **Device Sign-In** (**Add Component → PurrNet → Services**) to an object in your first scene. It signs the player in when the game starts, and keeps a session from last time.

From code, it is one call:

```csharp
await PurrServices.auth.SignInAsync(
    SignIn.Device(PurrDeviceSignIn.DeviceId()));
```

`DeviceId()` works on every platform, WebGL included. In the editor, each copy of your project and each Multiplayer Play Mode player gets its own id, so you can test with several players on one computer.

{% hint style="warning" %}
A player who loses the device loses the account. Offer to [add another way in](README.md#one-account-several-ways-in) before that happens.
{% endhint %}

## Username & password

```csharp
var auth = PurrServices.auth;

// The first time
await auth.SignInAsync(SignIn.NewPassword("whiskers", "a password"));

// From then on
await auth.SignInAsync(SignIn.Password("whiskers", "a password"));
```

To give a username to a player who started with the device, use `LinkAsync`:

```csharp
await PurrServices.links.LinkAsync(
    SignIn.NewPassword("whiskers", "a password"));
```

## Email & password

The player gets a code by email, and creates the account with it:

```csharp
await auth.RequestEmailCodeAsync(
    "cat@example.com", EmailCodePurpose.Register);

await auth.SignInAsync(
    SignIn.NewEmail("cat@example.com", "a password", codeFromEmail));
```

From then on, they sign in with the address and the password:

```csharp
await auth.SignInAsync(SignIn.Email("cat@example.com", "a password"));
```

If they forget the password, a new code sets a new one. That signs them out on every device:

```csharp
await auth.RequestEmailCodeAsync(
    "cat@example.com", EmailCodePurpose.Reset);

await auth.ResetPasswordAsync(
    "cat@example.com", codeFromEmail, "a new password");
```

## Good to know

* **A code looks like `ABCD-EFGH`.** It works for 15 minutes and five tries. Asking again replaces it.
* **Errors don't say whether an address has an account.** A wrong password and an unknown address both answer `wrong_email_or_password`, and a wrong or old code answers `email_code_invalid`.
* **An address that already has an account** gets an email that says so, without a code.

## Next

* [Sign-in](README.md): the saved session, and adding a second way in.
* [Error codes](../limits-and-errors/error-codes.md#sign-in-and-links): everything a sign-in can answer.
