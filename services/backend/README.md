---
icon: cloud
description: A free hosted backend for your game, with sign-in, saves, leaderboards, items, friends, payments and your own server code.
---

# Backend

PurrBackend keeps everything about your players online: who they are, their saves, scores, items and friends. PurrNet hosts it for you, free in development and production, with no player limit.

This video shows what it does:

{% embed url="https://youtu.be/RwgfWUI4Z3c" %}

## What it looks like

Sign the player in, then save and load:

```csharp
var device = SignIn.Device(PurrDeviceSignIn.DeviceId());
await PurrServices.auth.SignInAsync(device);

await PurrServices.data.SetAsync("coins", 250);
var coins = await PurrServices.data.GetAsync<int>("coins");
Debug.Log(coins.data.value);
```

Each service is a member of `PurrServices`: `.auth`, `.data`, `.stats`, `.friends` and so on. Lobbies and matchmaking use the same sign-in.

New here? [Getting started](getting-started.md) takes you from an empty project to a player with saved data.

## What you can build

| I want to | Page |
| --- | --- |
| let players sign in | [Sign-in](sign-in/README.md) |
| save settings, progress or a loadout | [Player data](player-data.md) |
| save a whole file | [Player files](player-files.md) |
| rank players | [Stats & leaderboards](stats-and-leaderboards.md) |
| give players items and currencies | [Inventory](inventory.md) |
| give a player several characters | [Entities](entities.md) |
| let players add friends | [Friends](friends.md) |
| let players meet before a match | [Lobbies](lobbies.md) and [Matchmaking](matchmaking.md) |
| sell things for real money | [Payments](payments/README.md) |
| keep cheaters out | [Access policy](access-policy.md) and [Game servers](game-servers.md) |
| run my own code on a server | [Cloud code](cloud-code/README.md) |
| show news or start an event without a new build | [Project data](project-data.md), or [Shared data](shared-data.md) for all your games |

## Three keys, three jobs

You find the keys of your project on its **API keys** page on the dashboard.

| Key | Where it lives | What it can do |
| --- | --- | --- |
| Public, `pk_pub_...` | In your game | Act for the signed-in player, within your [access policy](access-policy.md) |
| Secret, `sk_...` | On your [game server](game-servers.md) | Read and change the data of every player |
| Admin, `ak_...` | In your own tools, such as a build step | Change the configuration, but not see or change a player's data |

{% hint style="warning" %}
Never put a secret or admin key in your game, because everyone who has the game can read it. PurrServices stops a build that contains one. If one was ever in your project's files, revoke it on the dashboard.
{% endhint %}

The public key isn't a secret. Pass the other two to your server from an environment variable.

## Scopes

A scope is a separate world inside your project, with its own players, data and configuration. What you try in one scope never touches another. Builds use the scope `production` unless you change it.

To give the editor its own scope:

1. Open **Tools → PurrNet → PurrServices** and turn on **Unity Editor Override**.
2. Press **Switch Editor to This Project**. The editor now uses the scope `editor`. You can type another name in the **Scope** field.

On the dashboard, the **Scope** dropdown picks the scope you look at and change. For one that isn't in the list yet, choose **Other scope…**.

## Good to know

* **An account belongs to one project.** Two of your games can't share a player's data.
* **A value is replaced as a whole.** To add to a number, use a [stat](stats-and-leaderboards.md) or a [currency](inventory.md).
* **There are no groups or clans.** Leaderboards rank all players, or a player's [friends](friends.md).
* **You can host the backend yourself.** It is [open source](self-hosting.md), and runs on your computer for tests too.

## Next

* [Getting started](getting-started.md): sign a player in and save something.
* [AI assistants](ai-assistants.md): let an assistant do the setup for you.
* [Deleting & exporting accounts](accounts.md): what the app stores ask of your game.
* [Limits & errors](limits-and-errors.md): how much you can store, and what each error means.
