---
description: What to do when a player asks you to delete or show their data, and what the app stores want before you release.
---

# Requests from players

Some players write to you instead of using the button in the game. This page shows how to delete, export and look at an account for them.

{% hint style="danger" %}
Check that the account is theirs first. A player id proves nothing, because other players see it in lobbies.
{% endhint %}

## Delete an account

On the dashboard, open **Players → Accounts** and press **Delete** in the player's row. You type the player's name to confirm. Only the project's owner can do this. It deletes the same as the button in the game.

Your [game server](../game-servers.md) can do it too:

```csharp
await server.DeleteAllAsync(playerId);
```

This one deletes everything, including what your access policy [keeps](../accounts.md#keeping-something-after-a-deletion).

## Export an account

```csharp
var copy = await server.ExportAsync(playerId);
```

Unlike the player's own export, this one has the hidden values too. Look through it before you send it to the player.

## Look at a player's data

When a player writes "my coins are gone", open **Players → Accounts** and press **Saved data** in their row. You see every value, and the names, sizes and dates of their files. Only the project's owner can do this, and it can't change anything.

Each look is recorded, and the player sees that in their export.

## Players without the device

A player who never added another way to sign in can only be recognized by their device. If the device is lost, nobody can prove whose account it was. Tell the player that, and don't delete one on a guess.

Two things help before it happens:

* Let players [add another way in](../sign-in/README.md#one-account-several-ways-in).
* Write on your support page that players delete their account in the game, on the device they played on.

## Check the privacy log

"Did you really delete my account?" The privacy log answers that. It has every deletion and export: when, and whether the player, your server or the dashboard asked. You look a player up by their id, but you can't read players out of it.

```csharp
// In an editor script, with the admin key
var log = await admin.GetPrivacyLogAsync(playerId);
```

Records are kept for 3 years.

## Before you release

* **Put the delete button in your game,** easy to find.
* **Put a page online where players can ask for a deletion without the game.** Google Play wants its link in Play Console. PurrBackend has a [ready-made page](https://github.com/PurrNet/PurrBackend/blob/main/examples/delete-account.html) to start from.
* **Write a privacy policy:** what you collect, for how long, how to delete it, and what you keep.
* **Fill in the Data safety form** of Google Play.
* **Delete the player's data in your other services** too, such as your own analytics.

## Next

* [Deleting & exporting accounts](../accounts.md): the buttons in the game.
* [Access policy](../access-policy.md): hide values from the player's game.
