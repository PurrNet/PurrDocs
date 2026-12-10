---
icon: rocket
---

# Getting started

From an empty project to a signed-in player with saved data, in four steps. You need PurrNet in your Unity project
already.

PurrNet Services is free, with fair use: there is no paid tier. Fair-use lines apply (cloud code calls, hosted
compute) with safety limits far above them, to stop abuse; see [limits & errors](limits-and-errors.md).

## 1. Install PurrServices

1. Open **Tools → PurrNet → PurrNet Packages** (`Ctrl+Shift+Alt+P`).
2. Find **PurrServices** in the list.
3. Pick a version and press **Install**.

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

On the website (from Unity: **Open Dashboard** in the PurrServices window), open the project and, in the sidebar
under **# manage**, open **Add-ons**. The last card is **PurrNet Backend**: press **Enable backend**. Only the
project's owner sees the button, and the owner switches the backend on here: the page's note about asking the
PurrNet team is for the other add-ons.

A **# backend** group then appears in the sidebar: Overview, Access policy, Friends and characters, Shared data,
Stats and leaderboards, Seasons, Inventory, Payments, Cloud code, Telemetry events and Change history. An AI assistant
connects under **Manage > Connect AI** (see [AI assistants](ai-assistants.md)).
Its **Overview** shows what each page has set up so far, and the **Scope** box picks which scope the pages show.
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
