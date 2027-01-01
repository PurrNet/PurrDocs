---
icon: code
description: Take arguments, return results, set time limits, use everything on the function context and test a cloud function in C#.
---

# Functions in C#

A cloud function in C# is a static method with `[PurrFunction]`. This page shows what it can take, return and reach, whether [PurrNet hosts it](hosted.md) or [you do](csharp/own-host.md).

## Take arguments and return a result

The first parameter is always the `FunctionContext`. A second one gets what the game sent:

```csharp
public static class ChestFunctions
{
    public class OpenChestArgs { public string chest; }
    public class ChestLoot { public int gold; }

    [PurrFunction("openChest", callsPerPlayerPerMinute = 20)]
    public static async Task<ChestLoot> OpenChest(
        FunctionContext ctx, OpenChestArgs args)
    {
        if (args?.chest != "gold")
            throw new FunctionError("unknown_chest");

        var used = await ctx.inventory.ConsumeAsync("chest.gold");
        if (!used.success) throw new FunctionError("no_chest");

        await ctx.inventory.GrantAsync("gold", 100);
        return new ChestLoot { gold = 100 };
    }
}
```

Never trust the arguments. They come from the game, so check them before you use them.

## Set the limits of a function

Each is a field of the attribute:

| Field | Default | Range |
| --- | --- | --- |
| `timeoutMs` | 5,000 | 100 to 15,000 |
| `callsPerPlayerPerMinute` | 60 | 1 to 600 |
| `argsMaxBytes` | 16 KiB | up to 64 KiB |
| `resultMaxBytes` | 64 KiB | up to 256 KiB |
| `callers` | `Players` | `Players`, `Servers` or `Any`. See [who can call it](README.md#who-can-call-it) |

## What the context has

| | |
| --- | --- |
| `ctx.playerId` | The player who called, or the one your server named. Null if a server named nobody |
| `ctx.data`, `ctx.files`, `ctx.stats`, `ctx.inventory` | That player's [data](../player-data.md), [files](../player-files.md), [stats](../stats-and-leaderboards.md) and [items](../inventory.md) |
| `ctx.caller` | `FunctionCaller.Player` or `FunctionCaller.Server` |
| `ctx.callId` | The id of this call. Save it when doing something twice would be wrong |
| `ctx.scope`, `ctx.projectId` | Where the call was made |
| `ctx.cancellationToken` | Ends when the call runs out of time |
| `ctx.Log(line)` | Writes a line to the log |
| `ctx.secrets`, `ctx.http` | [API keys and other services](hosted/secrets.md) |
| `ctx.schedule` | The [schedule](schedules.md) that started the call, or null |
| `ctx.@event`, `ctx.rule` | The event and [rule](rules.md) that started the call, or null |
| `ctx.backend` | The player's whole [`PlayerServerClient`](../game-servers.md), with entities, friends and purchases. Only on your own host |

## Errors in the game

The game gets the code of a `FunctionError` in `errorDetail.functionError`. Codes use lower-case letters, digits and `_`. The second argument is a message for your logs, which players never see.

| `errorCode` | |
| --- | --- |
| `function_error` | Your function refused with its own code |
| `function_failed` | Your function threw something else. Look at the logs |
| `function_timeout` | No answer in time. It may still have run |
| `function_not_found` | No such function in this scope, or this caller can't call it |
| `function_args_too_large` | The arguments are over `argsMaxBytes` |
| `rate_limited` | The player called too often. Wait for `retryAfterSeconds` |
| `function_quota_exceeded` | The project is far over its [fair use](README.md#fair-use) |

## Test it

Call the method with a test context. `backend` is a `PlayerServerClient` for a [backend on your computer](../self-hosting.md):

```csharp
var ctx = FunctionContext.ForTest("steam:1", backend);
var reward = await RewardFunctions.ClaimDailyReward(ctx);
```

## Next

* [Hosted by PurrNet](hosted.md): deploy from the editor.
* [C# on your own host](csharp/own-host.md): the template, shared code and typed calls.
* [Rules](rules.md) and [Scheduled functions](schedules.md): call a function without the game.
