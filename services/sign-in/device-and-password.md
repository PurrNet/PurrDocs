# Device, username, email & password

The ways in that need no account with anyone else. Device and username need no setup; email needs it switched on.

## Device

The device's own identifier is the player. Nothing to type, nothing to set up.

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.Device(SystemInfo.deviceUniqueIdentifier));
```

Player id `system-uuid:<hash>`. The account is lost with the device unless the player [links](README.md#one-account-several-ways-in) another way in, so offer one before it matters.

## Username & password

```csharp
await PurrServices.instance.auth.SignInAsync(SignIn.NewPassword("whiskers", "a password")); // create
await PurrServices.instance.auth.SignInAsync(SignIn.Password("whiskers", "a password"));    // sign in
```

Player id `username-password:<hash>`. Passwords are stored only as hashes. A player who started on a device can add a username and password to the same account:

```csharp
await PurrServices.instance.links.LinkAsync(SignIn.NewPassword("whiskers", "a password"));
```

## Email & password

Switch **Email & password** on in the project's **Player sign-in** page. The player proves the address with a code PurrNet mails them before the account exists, so nobody can take an address that is not theirs:

```csharp
var auth = PurrServices.instance.auth;
await auth.RequestEmailCodeAsync("cat@example.com", EmailCodePurpose.Register);              // mails a code
await auth.SignInAsync(SignIn.NewEmail("cat@example.com", "a password", codeFromTheMail));    // create
await auth.SignInAsync(SignIn.Email("cat@example.com", "a password"));                       // sign in
```

A forgotten password:

```csharp
await auth.RequestEmailCodeAsync("cat@example.com", EmailCodePurpose.Reset);
await auth.ResetPasswordAsync("cat@example.com", codeFromTheMail, "a new password");
// every device signed in to the account is signed out; sign in with the new password
```

- The code request always answers the same, so it never tells anyone whether an address has an account. If the address already has one, the mail says so instead of sending a code.
- Codes look like `ABCD-EFGH`, last 15 minutes and allow 5 tries; asking again replaces the code. Too many requests answer `too_many_email_codes` or `rate_limited`.
- A wrong or expired code is `email_code_invalid`. Registering an address that already has an account gives the same answer.
- A wrong email or password is `wrong_email_or_password`, the same answer whether or not the address exists.
- Player id `email-password:<random>`: it says nothing about the address. Link it to an existing account with `links.LinkAsync(SignIn.NewEmail(...))`, again with a code.
