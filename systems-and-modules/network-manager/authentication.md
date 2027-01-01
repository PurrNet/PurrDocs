---
description: Decide who may join your PurrNet Lion game, with a password, a ticket from your backend, or any other check.
---

# Authentication

An authenticator checks every client that connects, before it becomes a player. Use one for a password, a banned list, or a login that your backend verifies. Until a client passes, it has no `PlayerID`, sees no objects and receives no RPCs.

## Use a password

The ready-made **Simple Authenticator** component is enough to keep strangers out:

1. Add **Simple Authenticator** to your Network Manager's object and set its **Password**.
2. Drag it to **Authenticator** on the Network Manager.

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1).png" alt="The Network Manager with a Simple Authenticator in its Authenticator field"><figcaption></figcaption></figure>

Everyone with your build has this password. It stops other builds from joining, not other players.

## Write your own check

Derive from `AuthenticationBehaviour<T>`, where `T` is what the client sends. This one checks a password that players type in a menu:

```csharp
using System.Threading.Tasks;
using PurrNet;
using PurrNet.Authentication;
using PurrNet.Transports;

[RegisterNetworkType(typeof(AuthenticationRequest<string>))]
public class RoomPassword : AuthenticationBehaviour<string>
{
    // Set this from your menu before you host or join
    public string password = "";

    // The client: what to send
    protected override Task<AuthenticationRequest<string>> GetClientPayload()
    {
        var request = new AuthenticationRequest<string>(password);
        return Task.FromResult(request);
    }

    // The server: may this client join?
    protected override Task<AuthenticationResponse> ValidateClientPayload(
        Connection conn, string payload)
    {
        var ok = payload == password;
        return Task.FromResult(new AuthenticationResponse { success = ok });
    }

    // The server: this client has left
    protected override void UnAuthenticateClient(Connection conn) { }
}
```

Put it on the Network Manager like the Simple Authenticator.

Both methods return a `Task`, so you can `await` a web request in them, for example to verify a login ticket with your backend. To send more than one value, use a struct with `IPackedAuto` as `T`, in the attribute too.

## Good to know

* **Clients have 5 seconds.** Change **Timeout** on the authenticator if your check takes longer.
* **An error refuses the client.** If `ValidateClientPayload` throws, the client can't join.
* **The host is checked too**, as it's also a client.

## Next

* [Tell a player why they can't join](authentication/denial-reasons.md): "wrong password", "server full"
* [Check who connected](../../services/backend/game-servers.md#check-who-connected): verify a player's login with PurrNet's backend
* [Connection & Player Events](connection-and-player-events.md): what runs once a player is in
