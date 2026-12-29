---
icon: rocket
---

# Getting started

PurrBackend is free in development and production, with no player cap or usage fees. This guide covers player sign-in and cloud saves in Unity.

PurrServices works in any Unity project, 2022.3 or newer. You don't need PurrNet Lion, so you can add lobbies, accounts or saves to a game that uses other networking, or none.

## 1. Install PurrServices

1. Open **Window → Package Manager** in Unity.
2. Press **+**, choose the git URL option, paste this and press **Install**:

```
https://github.com/PurrNet/PurrServices.git?path=Installer#dev
```

It adds PurrServices and what it needs, then removes itself. Unity needs [Git](https://git-scm.com) installed for this.

If the project has [PurrNet Lion](../../getting-started/installation-setup.md), you can also install **PurrServices** from **Tools → PurrNet → PurrNet Packages**.

{% hint style="info" %}
This installs the development version. The current stable version, 1.6.0, still needs Lion.
{% endhint %}

If you add Lion later, first remove **PurrNet Essentials** in the Package Manager. Lion includes it, and a project can't have both.

## 2. Make a project and link it

A project is one game: its players, keys and configuration. Make it from Unity or on the website; both end the same.

**From Unity** (quickest):

1. Open **Tools → PurrNet → PurrServices** and press **Login**. Sign in with your PurrNet account.
2. Press **+ Create**, type a name and press **Create Project**. The project is made and linked at once.

**On the website**: sign in at [purrnet.dev/dashboard](https://purrnet.dev/dashboard) and create a project. Then
in Unity, **Tools → PurrNet → PurrServices**, **Login**, and pick it.

Either way, set the **Scope** of the editor profile to `staging`. A scope is a separate world with its own players
and data, so what you try in the editor never touches live players (see [scopes](README.md#scopes)). The link is
saved in the project's settings, so everyone on your team gets it from version control.

## 3. Enable the backend

As the project owner, open the [project dashboard](https://purrnet.dev/dashboard). Select **Services** (called **Add-ons** in the earlier dashboard), find **PurrNet Backend** and press **Enable backend**. You can do this yourself without requesting access.

Use the scope picker to view your staging data while you test. You can also [connect an AI assistant](ai-assistants.md) from **Connect AI**.

Until the backend is enabled, a game's calls are refused with `backend_not_enabled`, whose message says where to
enable it.

## 4. Sign a player in and save something

First, one stat for the leaderboard below: on the dashboard, open **Stats and leaderboards** in the **# backend**
group, set **Scope** to `staging`, press **Add a stat** and add one named `besttime` that players may write
(**Writes**: `player`), lowest first (**Order**: `asc`), then save. A player can only
write stats defined that way; your [game server](game-servers.md) can write any stat, and its first write creates it.

```csharp
using PurrNet.Services;
using UnityEngine;

public class BackendHello : MonoBehaviour
{
    async void Start()
    {
        // One sign-in for everything: lobbies, matchmaking and the backend use the same session.
        var signIn = await PurrServices.auth.SignInAsync(SignIn.Device(SystemInfo.deviceUniqueIdentifier));
        if (!signIn.success) { Debug.LogError(signIn.error); return; }

        // Player data: a JSON value under a name, saved per player.
        await PurrServices.data.SetAsync("settings", new Settings { volume = 0.8f });
        var settings = await PurrServices.data.GetAsync<Settings>("settings");
        Debug.Log($"volume {settings.data.value.volume}, version {settings.data.version}");

        // Stats and leaderboards: a number per player, ranked.
        await PurrServices.stats.UpdateAsync(new[] { new StatUpdate("besttime", 8125) });
        var board = await PurrServices.stats.GetLeaderboardAsync("besttime", limit: 10);
        foreach (var entry in board.data.entries)
            Debug.Log($"{entry.rank}. {entry.displayName}: {entry.value}");
    }

    [System.Serializable]
    class Settings { public float volume; }
}
```

Press Play, then open the project on the dashboard: the player is there, and **Stats and leaderboards** shows the
board.

## What else it does

A short tour; each page has the details.

| | |
| --- | --- |
| **[Inventory and currencies](inventory.md)** | define items and currencies on the dashboard's **Inventory** page; players buy with `PurrServices.inventory.PurchaseAsync("potion")` and your server grants loot |
| **[Game servers](game-servers.md)** | your dedicated server acts on any player with the secret key: `PlayerServerClient.ForProject(secretKey, "staging")` |
| **[Access policy](access-policy.md)** | what a player may read and change, and what only your server may write |
| **[Cloud code](cloud-code/README.md)** | your own functions, called by name: `PurrServices.functions.CallAsync<Reward>("claimDailyReward")`. Deploy them from **Tools → PurrNet → PurrBackend** |
| **[Entities](entities.md)**, **[friends](friends.md)**, **[player files](player-files.md)** | characters with their own data, friends lists, save files |
| **[Payments](payments/README.md)** | sell items for real money through the stores |
| **[AI assistants](ai-assistants.md)** | change the configuration in plain words from an AI client |

{% hint style="warning" %}
The secret key never goes in a game build: anyone with the build could read every player's data. PurrServices stops
a build that contains one.
{% endhint %}
