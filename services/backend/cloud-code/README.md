---
icon: code
description: Write server functions for daily rewards, chests or match results, and call them from your game without a server of your own.
---

# Cloud code

Cloud code runs on a server and is called by your game. Use it for what a modified game must not decide itself, such as claiming a daily reward or opening a chest.

PurrNet can run your C# functions for you, deployed from the Unity editor. You can also run C# or TypeScript functions on [your own host](deploying.md).

## Write a function

A function is a static method. It knows which player called it, and changes that player's data through `ctx`:

```csharp
using System;
using System.Threading.Tasks;
using PurrNet.Functions;

public static class RewardFunctions
{
    public class DailyReward { public int gems; }

    [PurrFunction("claimDailyReward")]
    public static async Task<DailyReward> ClaimDailyReward(
        FunctionContext ctx)
    {
        string today = DateTime.UtcNow.ToString("yyyy-MM-dd");

        var last = await ctx.data.GetAsync<string>("private.lastClaim");
        if (last.success && last.data.value == today)
            throw new FunctionError("already_claimed");

        // Two calls at the same moment can't both claim
        var saved = await ctx.data.SetAsync("private.lastClaim", today,
            ifVersion: last.success ? last.data.version : 0);
        if (!saved.success) throw new FunctionError("try_again");

        await ctx.inventory.GrantAsync("gems", 10);
        return new DailyReward { gems = 10 };
    }
}
```

`gems` is a currency from your [inventory](../inventory.md). To say no, throw a `FunctionError` with a code of your choice.

## Deploy it

Follow [Hosted by PurrNet](hosted.md) once to set hosting up. After that, press **Deploy** in **Tools → PurrNet → PurrBackend**.

## Call it from the game

The editor writes a typed method for each of your functions:

```csharp
var claim = await PurrServices.functions.ClaimDailyRewardAsync();

if (claim.success)
    ShowGems(claim.data.result.gems);
else if (claim.errorDetail?.functionError == "already_claimed")
    ShowComeBackTomorrow();
else
    Debug.LogWarning(claim.error);
```

The player has to be [signed in](../sign-in/README.md) first.

## Who can call it

Players can call your functions unless you say otherwise:

| `callers` | Who can call it |
| --- | --- |
| `FunctionCallers.Players` (default) | Signed-in players, from the game |
| `FunctionCallers.Servers` | Only your [game servers](../game-servers.md), for example to reward a match |
| `FunctionCallers.Any` | Both |

```csharp
[PurrFunction("rewardMatch", callers = FunctionCallers.Servers)]
public static async Task RewardMatch(
    FunctionContext ctx, MatchResult args)
{
    int gems = args.won ? 50 : 10;
    await ctx.inventory.GrantAsync("gems", gems);
}
```

For anyone else, the function doesn't exist: they get `function_not_found`.

## Good to know

* **Each [scope](../README.md#scopes) has its own functions.** Deploy to `staging` or `editor` to try something without touching live players.
* **A call that times out may still have run.** Only repeat what is safe to do twice.
* **A function changes the player who called it,** and nobody else.

## Fair use

Cloud code is free. A project can make about 1,000,000 calls a month, and the free projects of one account share 2,000,000. Nothing is refused when you pass that. At ten times as many, calls fail with `function_quota_exceeded` until the next month. The **Cloud code** page on the dashboard shows where you are.

If your game needs more, [contact us](https://purrnet.dev/contact).

## Next

* [Hosted by PurrNet](hosted.md): set it up and deploy from the editor.
* [Functions in C#](csharp.md): arguments, time limits, everything on `ctx` and tests.
* [Scheduled functions](schedules.md): run a function every night or every week.
* [Rules](rules.md): run a function when a stat changes or a payment arrives.
