# Game Center

Players on iPhone, iPad, Mac and Apple TV sign in with the Game Center account they already use.

| | |
| --- | --- |
| Player id | `game-center:<hash>` |
| You need | an Apple Developer Program membership (paid), Game Center enabled for your app |
| Browser sign-in | no |
| Tested with a real account | not yet |

{% hint style="warning" %}
Not yet tested with a real device: the check runs against Apple's real signing certificate, but no real device signature has been sent yet. Your first sign-in is that test; tell us if it fails.
{% endhint %}

## On the dashboard

**Auth → Game Center → Set up**: your app's **bundle IDs** (up to 5: the iOS, macOS and tvOS apps of the game). Nothing secret. **Save**, switch it on.

## In the game

Right before signing in, call GameKit's `GKLocalPlayer.local.fetchItems(forIdentityVerificationSignature:)` (in Unity, through Apple's GameKit plugin) and pass what it returns:

```csharp
var identity = new GameCenterIdentity
{
    PublicKeyUrl = publicKeyUrl,
    Signature = signature,
    Salt = salt,
    Timestamp = timestamp,
    TeamPlayerId = teamPlayerId,     // GKLocalPlayer.local.teamPlayerID
    BundleId = Application.identifier,
};
await PurrServices.instance.auth.SignInAsync(SignIn.GameCenter(identity, displayName: alias));
```

## Good to know

- A signature is accepted for 5 minutes (`GameCenterIdentity.MaxAgeMinutes`): fetch a new one for every sign-in.
- Apple gives a server no name: pass the player's alias as the display name.
- Apple Arcade games, which sign with `gamePlayerID`, are not supported.
- The certificate must be Apple's, served from Apple's Game Center host; if Apple changes the authority behind it, sign-in pauses until PurrNet updates.
