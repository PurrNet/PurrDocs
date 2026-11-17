# Device, username & password

The two ways in that need no setup.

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
