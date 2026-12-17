---
icon: user-xmark
---

# Deleting & exporting accounts

Apple and Google Play require a game with accounts to let a player delete their account from inside the game, guest (device) accounts included. Data protection law (the GDPR, for one) gives players the right to a copy of their data. PurrNet Services does the deleting and the copying; putting the button in your game is your part.

{% hint style="info" %}
This page describes what the service does. It is not legal advice: check the current store rules and the laws that apply to your game.
{% endhint %}

## Deleting from the game

```csharp
var deleted = await PurrServices.account.DeleteAsync();
if (deleted.success)
{
    // The player is signed out. Tell them it is done.
    if (deleted.data.kept > 0) ShowWhatWasKept(deleted.data.retained);
}
else
{
    Debug.LogError($"{deleted.errorCode}: {deleted.error}"); // try again: nothing is half-gone for good
}
```

It removes every value and every file held for the player, including what your server wrote and what was hidden from the player, every [stat](stats-and-leaderboards.md) and the name they had on leaderboards, every [entity](entities.md) with what it holds, every [friend](friends.md), request, follow and block on both sides, and then the account itself with its sign-ins and sessions. It works for every way in, device sign-in included. There is no "deactivate".

The answer (`PlayerDeleteResult`):

| Field | |
| --- | --- |
| `deleted` | `true` |
| `account` | whether there was an account to remove |
| `kept` | how many items the access policy kept; 0 unless you [chose to keep something](#keeping-something-after-a-deletion) |
| `retained` | those items counted by reason (`legal`, `security`, `fraud_prevention`), never named |

One thing about the player outlives their account: another player's **block** of them, kept without their id, so deleting an account and signing in again doesn't lift every block on it. See [Friends](friends.md#deleting-accounts).

Deletion happens during the request: a success is the confirmation, so show it to the player. If the data was deleted but the account could not be removed yet, the answer is 502 or 503 `account_not_deleted`: send the same request again. The same goes for 503 `not_recorded`, and for 503 `storage_unavailable` (the player's files could not all be removed from storage yet; the account is kept until they are). A deletion that began while one of the player's uploads was still on its way answers 503 `file_removal_pending` until that upload can no longer land (at most 15 minutes): send it again after the `Retry-After` seconds, and it removes those bytes and finishes. Sending it again is always safe.

### The button: a danger zone, not one click

Put **Delete account** somewhere easy to find, but never one click from gone. Put it in a closed "danger zone" section, and enable the button only when the player has typed the account's name, the way a repository is deleted on GitHub. The stores accept confirmation steps but refuse games that make deletion unnecessarily hard: one section to open and one name to type, no support ticket, no waiting period.

```csharp
var auth = PurrServices.auth;
bool DeleteIsConfirmed() =>
    auth.isAuthenticated && !string.IsNullOrEmpty(auth.displayName) && confirmField.text == auth.displayName;
```

## Keeping something after a deletion

**Nothing is kept by default.** To keep something, add `retain` to a rule of the [access policy](access-policy.md), with one of the three reasons the stores accept:

| `retain` | For |
| --- | --- |
| `legal` | a law or regulator requires keeping it |
| `security` | security |
| `fraud_prevention` | for example a ban, so that deleting the account and signing up again does not lift it |

```json
{ "match": "private.ban", "player": "none", "retain": "fraud_prevention" }
```

- No other reason is accepted. Never use it for progress, currency or anything else that is the player's.
- Apple speaks of legal requirements only; Google Play also names security and fraud prevention.
- Say what you keep and why in your game's privacy policy.

## A copy of the player's data

```csharp
var export = await PurrServices.account.ExportAsync();
// export.data.player, export.data.data (values), export.data.files (with where to download each),
// export.data.stats (every period held) and export.data.leaderboardName
// export.data.telemetry: their analytics events in Telemetry, copied in the background:
//   status "preparing" (export again in a few minutes), then "ready" with telemetry.download (a link, valid 7 days)
```

One JSON document with what is saved for the player: their profile, every value, the list of their files with the path to download each (`PlayerFilesService.DownloadAsync` by name), their [stats](stats-and-leaderboards.md) in every period still held and the name they have on leaderboards. It holds what the player's own client can see; hidden (`private.*`) values are left out.

## Requests that reach you another way

A player may write to you instead, or no longer have the game. On your server, with the secret key:

```csharp
await server.DeleteAllAsync(playerId);         // everything, whatever the policy keeps
var copy = await server.ExportAsync(playerId);  // everything, hidden values included
```

`DeleteAllAsync` ignores `retain`: you decide what an exception covers. The studio's export includes hidden values (anti-cheat notes, say); deciding what of it to hand over is yours.

**Or on the dashboard, without a server:** your project → **Players**, the player's row, its danger zone. Type the player's name and delete. That deletes the same as the player's own **Delete account**: their saved data, files, stats, entities and friends, then the account, and what your [access policy](access-policy.md) retains is kept. The privacy log records it as the dashboard's. If the service can't be reached, nothing is deleted and the dashboard says to try again.

**Google Play also wants a web page** where players can ask for deletion without the game, linked in Play Console. You host it under your name. It can sign the player in and call the service from the page (the service takes headers only, never cookies), or take the request and erase the account from your server. A player who only ever signed in as a guest has nothing to sign in with on a web page.

{% hint style="danger" %}
Never erase an account because someone sent its player id. A player id is not a secret: other players see it in lobbies, so anyone could ask you to delete someone else's account.
{% endhint %}

For guests, in order of preference:

- **The button in the game is the way.** A guest account belongs to the device it was made on, so it can only be proven from that device. Say so on your web page: "Guest accounts: open the game on the device you played on and use Delete account in the settings." If your game makes the device id from `SystemInfo.deviceUniqueIdentifier`, reinstalling on the same device signs the player back into the same account on most platforms.
- **Let guests add a real way in.** A [linked](sign-in/README.md#one-account-several-ways-in) username and password, or any other sign-in, gives them something to sign in with on the web page.
- **If the device is gone, so is the proof.** Nobody can show which account was theirs. Tell them so, and that you can't remove an account without proof that it is theirs. Don't delete one on a guess.

## The privacy log

Every account deletion and every data export leaves a record: what happened, whether the player, your server or the dashboard asked, when, and for a deletion how many items were kept per reason. A record holds no data, no names of values or files and no player id: the player is named only by a keyed hash. So you can answer "did you delete my account?" by looking the player id up, but the log can't be read back into players.

- A deletion's record is the one thing that outlives the account. A player's export records go with the account.
- A deletion's record also says when the account was actually gone (`finishedAt`; null while a deletion is still running).
- At most one export record per player per hour.
- Read it with an admin key: `BackendAdminClient.GetPrivacyLogAsync(playerId)` in an editor script, or `GET /api/admin/privacy-log` (`?playerId=` for one player, `?limit=` 1 to 200, 50 by default, `?before=` with the previous page's `next`).
- Records are kept **3 years**, then removed. No law sets a period; three years is the general time limit for claims in Germany and several other EU countries, so you can still show a deletion happened for as long as someone could ask.

## Looking at a player's data

When a player writes in ("my coins are gone"), the project's owner can look at that player's saved data on the dashboard: **Players**, then **Saved data** on the player's row. It shows every value, hidden ones included, and the file list (names, sizes, types, dates), never the file contents. It changes nothing.

Every look is recorded in the privacy log as viewed by support (at most once per player per hour) before anything is shown, and the player sees these records in their export (`PlayerDataExport.requests`).

## Still yours to do

1. Put **Delete account** in the game, easy to find.
2. Host a deletion request page and enter its link in Play Console.
3. Write a privacy policy: what you collect, how long it is kept, how to delete it, and anything kept after deletion and why.
4. Fill in Google Play's Data safety form.
5. Delete the player's data in every other system your game uses.
6. Answer access and erasure requests within the legal time limit.
