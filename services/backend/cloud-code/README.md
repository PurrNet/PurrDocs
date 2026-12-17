---
icon: code
---

# Cloud code

Cloud code is your own server code that your game calls by name: claim a daily reward, open a chest, settle a match. The function knows which player called (from sign-in, never from the game), checks what it wants, and changes that player's data, stats or inventory itself. The game never writes the reward, so a modified client cannot give itself one.

You write functions in **C#** (with code shared with your Unity project) or in **TypeScript / JavaScript**, keep them in your own repository, and deploy them from GitHub. PurrNet can run them for you, deployed from the Unity editor ([hosted by PurrNet](hosted.md)), or they run on your own host (Fly.io in the templates); either way PurrNet Services calls them, signs every call, and gives each one a short-lived key that works for the calling player only.

```csharp
// In the game: a typed call, generated from your functions
var claim = await PurrServices.functions.ClaimDailyRewardAsync();
if (claim.success) ShowGems(claim.data.result.gems);
else if (claim.errorDetail?.functionError == "already_claimed") ShowComeBackTomorrow();
```

| Page | What it covers |
| --- | --- |
| [Functions in C#](csharp.md) | `[PurrFunction]` methods, the template, shared code with Unity, typed calls for the game, tests |
| [Functions in TypeScript / JavaScript](typescript.md) | `defineFunction`, Node, Bun, Deno or Cloudflare Workers, the template |
| [Hosted by PurrNet](hosted.md) | deploying from the Unity editor, versions and rollback, logs, secrets, compute fair use |
| [Deploying](deploying.md) | signing keys, trusting your GitHub repository, the deploy Action, hosting |
| [Scheduled functions](schedules.md) | PurrNet Services calling a function by itself: cron, every N minutes, or once |
| [Rules: when something happens](rules.md) | calling a function when a stat changes, an item is granted, a payment is made, or your game server sends an event |

## How a call works

1. The game calls `claimDailyReward` with its session. It sends no player id.
2. PurrNet Services finds the function in what you deployed, checks the arguments' size, the player's rate and your month's allowance, and sends your server a signed request: the function's name, the **player id from sign-in**, the arguments, and a **call grant** (`fg_...`).
3. Your function checks the signature (the package does), does its work, and writes through PurrNet Services with the call grant. The grant works for that one player, for the length of the call, and for nothing else: not another player, not deleting or exporting the account.
4. Your function answers a result, or refuses with its own code (`already_claimed`). The game gets exactly that, and nothing else your server said.

## Who may call a function

Each function says who may call it:

| `callers` | Called by | Use it for |
| --- | --- | --- |
| `players` (default) | the signed-in player, from the game | a daily reward, opening a chest, crafting |
| `servers` | only your game servers, with the [secret key](../game-servers.md) | anything a player must never trigger: rewards for a match result, an admin tool |
| `any` | both | a function both need |

To anyone else a function **is not there**: a player calling a `servers` function gets the same `function_not_found` as for a name that does not exist, and your server never hears of it. You don't have to check a secret yourself, as you would in PlayFab.

```csharp
[PurrFunction("rewardMatch", callers = FunctionCallers.Servers)]
public static async Task RewardMatch(FunctionContext ctx, MatchResult args) { ... }
```

```csharp
// On your game server: for the player it names (the function acts for them), or for nobody
var server = PlayerServerClient.ForProject(secretKey);
await server.Functions.RewardMatchAsync(new MatchResult { won = true }, playerId);
```

## Calling from the game

With the typed calls your functions project generates ([C#](csharp.md#typed-calls-for-the-game), [TypeScript](typescript.md#typed-calls-for-the-game)), every function is a method with its own argument and result types. Without them, call by name:

```csharp
var claim = await PurrServices.functions.CallAsync<DailyRewardResult>("claimDailyReward");
var opened = await PurrServices.functions.CallAsync<ChestLoot>("openChest", new { chest = "gold" });
```

| `errorCode` | Means | What to do |
| --- | --- | --- |
| `function_error` | your function refused; its code is in `errorDetail.functionError` | show the player what your code means |
| `function_not_found` | no such function here, or not one this caller may call | check the name and its `callers`, and that it is deployed in this scope |
| `function_args_too_large` | the arguments are bigger than the function takes (`errorDetail.limit`) | send less |
| `function_failed` | your server failed, or answered something that is not a result | look at your server's logs |
| `function_timeout` | no answer in time; **it may still have run** | only retry what is safe to do twice (key changes on `ctx.callId`) |
| `function_quota_exceeded` | the project reached this month's safety limit (see below) | wait for `errorDetail.resetsAt`, or ask PurrNet to lift it |
| `rate_limited` | the player called this function too often | wait `retryAfterSeconds` |

## Fair use

Cloud code is free in development and production. There are no charges per call or for exceeding a fair-use threshold. The default fair-use threshold is
**1,000,000 calls a month**, and an account's free projects share a line of **2,000,000**. A call counts when your
server **answered** it, with a result or your own refusal; calls refused before your server, or that your server failed
or did not answer in time, don't count. Code [hosted by PurrNet](hosted.md) counts every call that may have run, and
has a compute line of its own.

- Nothing is refused at the line. The **Cloud code** page on the dashboard shows the month's calls against it and
  warns from 80%, and so does `get_functions_usage` for [AI assistants](../ai-assistants.md).
- A safety limit at **10 times the line** stops abuse: past it, games get `function_quota_exceeded` until the UTC
  month turns (`errorDetail.resetsAt`, and `retryAfterSeconds`). If your game really needs more, ask PurrNet to lift it.
