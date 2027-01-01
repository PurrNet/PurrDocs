---
description: Send a refused client the reason, such as a wrong password or a full server, and show it in your PurrNet Lion game.
---

# Tell a player why they can't join

When your [authenticator](../authentication.md) refuses a client, it can send the reason, so your menu can show "Wrong password" or "Server full".

## Send a reason

Make a struct for the reason:

```csharp
using PurrNet.Packing;

public enum LoginError : byte
{
    WrongPassword,
    ServerFull
}

public struct LoginDenial : IPackedAuto
{
    public LoginError error;
    public string message;
}
```

Then derive from `AuthenticationBehaviour<TRequest, TDenial>`, and answer with `Accept` or `Deny`:

```csharp
using System.Threading.Tasks;
using PurrNet;
using PurrNet.Authentication;
using PurrNet.Transports;

[RegisterNetworkType(typeof(AuthenticationRequest<string>))]
public class RoomLogin : AuthenticationBehaviour<string, LoginDenial>
{
    public string password = "";

    protected override Task<AuthenticationRequest<string>> GetClientPayload()
    {
        var request = new AuthenticationRequest<string>(password);
        return Task.FromResult(request);
    }

    protected override Task<AuthenticationResponse<LoginDenial>>
        ValidateClientPayload(Connection conn, string payload)
    {
        var answer = AuthenticationResponse<LoginDenial>.Accept();

        if (payload != password)
        {
            answer = AuthenticationResponse<LoginDenial>.Deny(new LoginDenial
            {
                error = LoginError.WrongPassword,
                message = "Wrong password."
            });
        }

        return Task.FromResult(answer);
    }

    protected override void UnAuthenticateClient(Connection conn) { }
}
```

## Show it on the client

Subscribe to `onDeniedByServer` in your menu:

```csharp
roomLogin.onDeniedByServer += (kind, reason) =>
{
    if (reason.HasValue)
        ShowError(reason.Value.message);
    else
        ShowError($"Could not join: {kind}");
};
```

Inside the authenticator, you can override `OnDeniedByServer` instead.

Only your own `Deny` has a `reason`. Without one, `kind` tells you what happened:

| Kind | Why |
| --- | --- |
| `Timeout` | The check took longer than the authenticator's **Timeout**. |
| `AuthenticatorRejected` | Your check threw an error, or the client's PurrNet version differs and the [network rules](../network-rules/all-rules.md#other) say **Deny**. |

## Log it on the server

```csharp
networkManager.onAuthenticationDenied += (conn, kind, reason) =>
{
    Debug.Log($"Refused {conn}: {kind}");
};
```

Here `reason` is the raw data for the client, so you usually need only `kind`. Without an authenticator, a client with another version is refused with the kind `VersionMismatch`.

## Next

* [Authentication](../authentication.md): the check itself
* [Kick a player](../kicking-players.md): remove someone who is already in
