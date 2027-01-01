---
icon: user-xmark
description: Give players the button that deletes their account, and a copy of their data, as the app stores and privacy laws ask.
---

# Deleting & exporting accounts

Apple and Google Play want every game with accounts to have a button that deletes the account, for guests who only use their device too. Privacy laws such as the GDPR also give players the right to a copy of their data. The service does both. You add the buttons.

{% hint style="info" %}
This isn't legal advice. Check the current store rules and the laws that apply to your game.
{% endhint %}

## Delete the account

Ask the player to type their name first, so nobody deletes an account by accident:

```csharp
public async void OnDeleteClicked()
{
    var auth = PurrServices.auth;
    if (confirmField.text != auth.displayName) return;

    var deleted = await PurrServices.account.DeleteAsync();
    if (deleted.success)
        statusLabel.text = "Your account is deleted.";
    else
        statusLabel.text = "That didn't work. Please try again.";
}
```

This removes everything saved for the player: data, files, stats, items, entities, friends and all their ways to sign in. It is final, and it signs the player out.

If it fails, the player can press the button again. An error in the middle never leaves half an account behind for good.

Put the button where players find it, such as at the bottom of the settings. The stores accept one step to confirm, but not a support ticket or a waiting time.

## Give the player a copy of their data

```csharp
var export = await PurrServices.account.ExportAsync();
if (export.success)
{
    var copy = export.data;
    Debug.Log($"{copy.data.Length} values, {copy.files.Length} files");
}
```

The answer has the player's profile, their values, stats and entities, and a list of their files. Download a file by its name with `PurrServices.files.DownloadAsync`. Values that you [hide from the player](access-policy.md) aren't in it.

If you use [analytics](analytics.md), `copy.telemetry` has the player's events. They take a few minutes to prepare: `telemetry.status` is `preparing` first. Export again later, and `telemetry.download` is a link that works for 7 days.

## Keeping something after a deletion

Nothing is kept by default. If you have to keep something, add `retain` to its rule in the [access policy](access-policy.md):

```json
{
  "match": "private.ban",
  "player": "none",
  "retain": "fraud_prevention"
}
```

| `retain` | Use it when |
| --- | --- |
| `legal` | A law says that you have to keep it |
| `security` | You need it to keep your game secure |
| `fraud_prevention` | It stops cheaters, for example a ban that a new account shouldn't lift |

These are the reasons that Google Play accepts. Apple only names legal ones. Say what you keep, and why, in your privacy policy. `deleted.data.kept` tells the game how many values were kept.

## Good to know

* **Blocks stay.** If another player blocked this one, the block still works when they come back on the same device.
* **Every deletion and export is recorded,** without the player's data. See [the privacy log](accounts/requests.md#check-the-privacy-log).

## Next

* [Requests from players](accounts/requests.md): someone writes to you, or lost the device.
* [Before you release](accounts/requests.md#before-you-release): what the stores want besides the button.
