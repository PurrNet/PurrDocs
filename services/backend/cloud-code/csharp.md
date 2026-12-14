---
icon: code
---

# Functions in C#

`PurrNet.Functions` turns static methods into functions PurrNet Services can call. They run in an ASP.NET Core app on your own host, and can share code with your Unity project: one copy of a rule, so the game can show what the server will grant.

```csharp
public static class DailyRewardFunctions
{
    [PurrFunction("claimDailyReward", timeoutMs = 5000, callsPerPlayerPerMinute = 10)]
    public static async Task<DailyRewardResult> ClaimDailyReward(FunctionContext ctx)
    {
        var last = await ctx.data.GetAsync<string>("private.dailyReward.lastDay");
        if (last.success && last.data.value == Today()) throw new FunctionError("already_claimed");

        var gems = DailyRewardRules.GemsFor(streak);                 // shared with the game
        await ctx.data.SetAsync("private.gems", held + gems);        // as the caller, with the call grant
        return new DailyRewardResult { gems = gems, streak = streak };
    }
}
```

```csharp
// Program.cs
if (PurrFunctions.WriteManifestIfAsked(args)) return;   // the deploy asks for the list of functions
if (FunctionStubs.WriteIfAsked(args)) return;           // typed calls for the game (below)

var app = WebApplication.CreateBuilder(args).Build();
app.MapGet("/health", () => "ok");
app.MapPurrFunctions("/purr");                          // keys from PURR_FUNCTION_KEYS; no key, no start
app.Run();
```

## A function

- **`[PurrFunction("name")]`** on a static method. Its first parameter is a `FunctionContext`; a second one, if any, receives the call's arguments (any JSON type). It returns its result, a `Task` of it, or nothing.
- **Bounds** (the backend enforces them): `timeoutMs` (100 to 15,000, default 5,000), `argsMaxBytes` (up to 64 KiB, default 16 KiB), `resultMaxBytes` (up to 256 KiB, default 64 KiB), `callsPerPlayerPerMinute` (1 to 600, default 60).
- **`callers`**: `FunctionCallers.Players` (default), `Servers` or `Any`. See [who may call a function](README.md#who-may-call-a-function).
- **Refuse** with `throw new FunctionError("code")`: lower-case letters, digits and `_`. The game gets `function_error` with that code; the message is for your logs only. Anything else thrown is logged on your host and is only `function_failed` to the game.

## The context

| | |
| --- | --- |
| `ctx.playerId` | the player the call is for: the caller, from sign-in; or the player a game server named; `null` when a server called for nobody |
| `ctx.caller` | `FunctionCaller.Player` or `FunctionCaller.Server` |
| `ctx.scope`, `ctx.projectId` | where the call was made |
| `ctx.callId` | this call's id. A game may call again after a timeout: key a change on it when doing it twice would be wrong |
| `ctx.data`, `ctx.stats`, `ctx.inventory`, `ctx.files` | that player's, through PurrNet Services with the call grant |
| `ctx.backend` | the whole [`PlayerServerClient`](../game-servers.md) for that player: entities, friends, passes, purchases |
| `ctx.cancellationToken` | ends when the call does |
| `ctx.schedule` | the [schedule](schedules.md) that ran this call, or `null` |
| `ctx.@event`, `ctx.rule` | the event a [rule](rules.md) called this function about, and the rule's name; `null` on every other call |

The call grant works for `ctx.playerId` only. A function that needs other players (a gift, a guild) keeps the project's **secret key** on its own host and makes its own `PlayerServerClient`.

`ctx.backend` is made for you. Code that handles the signed request itself, without `PurrNet.Functions`, makes the same client from the call's grant (`fg_...`), backend address and scope:

```csharp
var me = PlayerServerClient.ForFunctionCall(call.backendUrl, call.grant, call.scope);
await me.Inventory(call.playerId).GrantAsync("gems", 50);
```

It acts on the calling player only, for the call's timeout and a few seconds. Another player, or a route the grant does not open, answers 403 `function_grant_other_player` or `function_grant_not_accepted`. A secret key, an `http://` address or an empty scope is refused before anything is sent.

## Shared code with Unity

The template keeps game rules in `Assets/Shared`, compiled by Unity (`PurrShared.asmdef`) and by the functions project (`<Compile Include="../Assets/Shared/**/*.cs" />`). `Shared.Check` builds that folder the way Unity would (C# 9, `netstandard2.1`, no `UnityEngine`), so a shared file Unity could not compile fails CI, not your game.

## Typed calls for the game

```bash
dotnet run --project Functions -- --purr-stubs ../Assets/PurrFunctions/PurrFunctionStubs.cs --purr-shared ../Assets/Shared
```

This writes one method per function, with its argument and result types, into your Unity project:

```csharp
await PurrServices.functions.ClaimDailyRewardAsync();           // players and any functions
await server.Functions.RewardMatchAsync(new MatchResult { won = true }, playerId);   // servers and any functions
```

- Each client gets only the functions its callers may call, so a game never even sees a server-only one.
- A type the game cannot see (not declared under `--purr-shared`, or not public) stops the run and names the function.
- The template's tests compile the stubs against PurrServices and fail while they are out of date: CI catches a function changed without them. Run the command again after changing a function.
- `Assets/PurrFunctions/PurrFunctionStubs.asmdef` puts them in an assembly that references your shared code and PurrServices.

## Testing

Call a function directly with a test context:

```csharp
var ctx = FunctionContext.ForTest("steam:1", backend);   // backend: a PlayerServerClient against a local backend or a fake
var result = await DailyRewardFunctions.ClaimDailyReward(ctx);
```

## Getting started

Copy the template (PurrServices `dotnet/template`): `Assets/Shared`, `Functions`, `Functions.Tests`, `Shared.Check`, the `Dockerfile`, `fly.toml` and the deploy workflow. Then follow [Deploying](deploying.md).
