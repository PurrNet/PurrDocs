---
icon: rocket
description: Go from an empty Unity project to a signed-in player with cloud saves and a leaderboard.
---

# Getting started

You sign a player in, save a setting and put a time on a leaderboard. It takes a few minutes.

## 1. Install PurrServices

In Unity's Package Manager, press **+**, choose the git URL option, paste this and press **Install**:

```
https://github.com/PurrNet/PurrServices.git?path=Installer#dev
```

You don't need PurrNet Lion. [Install PurrServices](../install-purrservices.md) has other ways to install.

## 2. Create a project

1. Open **Tools → PurrNet → PurrServices** and press **Login**.
2. Press **+ Create**, type a name and press **Create Project**. Unity links it to your game.
3. Turn on **Unity Editor Override** and press **Switch Editor to This Project**.

The last step gives the editor its own [scope](README.md#scopes), called `editor`. What you try there never touches the players of your released game. The link is saved in the project's settings, so your team gets it through version control.

## 3. Turn the backend on

Open your project on the [dashboard](https://purrnet.dev/dashboard), go to **Services** and press **Enable backend** next to **PurrNet Backend**. Only the project's owner can do this.

## 4. Add a stat

The leaderboard needs a stat that players can write:

1. On the dashboard, go to **Progression → Stats & leaderboards**.
2. Set **Scope** to `editor`. If it isn't in the list yet, choose **Other scope…** and type it.
3. Press **Add a stat**. Name it `besttime`, set **Order** to `asc` and **Writes** to `player`, then save.

## 5. Sign in, save and rank

Add **Device Sign-In** (**Add Component → PurrNet → Services**) to an object in your first scene. It signs the player in when the game starts, with no account to create. Then add this script to the same object:

```csharp
using PurrNet.Services;
using UnityEngine;

[RequireComponent(typeof(PurrDeviceSignIn))]
public class BackendHello : MonoBehaviour
{
    class Settings { public float volume; }

    void Awake() => GetComponent<PurrDeviceSignIn>()
        .onSignedIn.AddListener(OnSignedIn);

    async void OnSignedIn()
    {
        // A value, saved for this player
        await PurrServices.data.SetAsync("settings",
            new Settings { volume = 0.8f });
        var loaded = await PurrServices.data
            .GetAsync<Settings>("settings");
        Debug.Log($"Volume: {loaded.data.value.volume}");

        // A number, ranked against the other players
        await PurrServices.stats.UpdateAsync(new[]
        {
            new StatUpdate("besttime", 8125),
        });
        var board = await PurrServices.stats
            .GetLeaderboardAsync("besttime", limit: 10);
        foreach (var entry in board.data.entries)
            Debug.Log($"{entry.rank}. {entry.displayName}: {entry.value}");
    }
}
```

Press Play. The Console shows the volume and the leaderboard. On the dashboard, the player is under **Players → Accounts**, and the time is on the stat's page.

## Good to know

* **`backend_not_enabled`** means that step 3 isn't done for this project.
* **Nothing on the leaderboard?** Check that the stat is in the same scope as the editor, and that **Writes** is `player`.

## Next

* [Sign-in](sign-in/README.md): let players use Steam, Google and other accounts.
* [Player data](player-data.md): save settings, progress and a loadout.
* [Access policy](access-policy.md): keep coins and unlocks safe from modified games.
* [Backend](README.md#what-you-can-build): everything else it does.
