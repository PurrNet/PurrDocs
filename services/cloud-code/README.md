---
icon: code
---

# Cloud code

Cloud code is your own server code that your game calls by name: claim a daily reward, open a chest, settle a match. The function knows which player called (from sign-in, never from the game), checks what it wants, and changes that player's data, stats or inventory itself. The game never writes the reward, so a modified client cannot give itself one.

You write functions in **C#** (with code shared with your Unity project) or in **TypeScript / JavaScript**, keep them in your own repository, and deploy them from GitHub. They run on your own host (Fly.io in the templates); PurrNet Services calls them, signs every call, and gives each one a short-lived key that works for the calling player only.

```csharp
// In the game: a typed call, generated from your functions
var claim = await PurrServices.instance.functions.ClaimDailyRewardAsync();
if (claim.success) ShowGems(claim.data.result.gems);
else if (claim.errorDetail?.functionError == "already_claimed") ShowComeBackTomorrow();
```

| Page | What it covers |
| --- | --- |
| [Functions in C#](csharp.md) | `[PurrFunction]` methods, the template, shared code with Unity, typed calls for the game, tests |
| [Functions in TypeScript / JavaScript](typescript.md) | `defineFunction`, Node, Bun, Deno or Cloudflare Workers, the template |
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
var server = new PlayerServerClient(backendUrl, secretKey);
await server.Functions.RewardMatchAsync(new MatchResult { won = true }, playerId);
```

## Calling from the game

With the typed calls your functions project generates ([C#](csharp.md#typed-calls-for-the-game), [TypeScript](typescript.md#typed-calls-for-the-game)), every function is a method with its own argument and result types. Without them, call by name:

```csharp
var claim = await PurrServices.instance.functions.CallAsync<DailyRewardResult>("claimDailyReward");
var opened = await PurrServices.instance.functions.CallAsync<ChestLoot>("openChest", new { chest = "gold" });
```

| `errorCode` | Means | What to do |
| --- | --- | --- |
| `function_error` | your function refused; its code is in `errorDetail.functionError` | show the player what your code means |
| `function_not_found` | no such function here, or not one this caller may call | check the name and its `callers`, and that it is deployed in this scope |
| `function_args_too_large` | the arguments are bigger than the function takes (`errorDetail.limit`) | send less |
| `function_failed` | your server failed, or answered something that is not a result | look at your server's logs |
| `function_timeout` | no answer in time; **it may still have run** | only retry what is safe to do twice (key changes on `ctx.callId`) |
| `function_quota_exceeded` | the project used this month's calls (see below) | wait for `errorDetail.resetsAt`, or raise the allowance |
| `rate_limited` | the player called this function too often | wait `retryAfterSeconds` |

## Calls a month

Every plan includes cloud code calls each month. A call counts when your server **answered** it, with a result or your own refusal; calls refused before your server, or that your server failed or did not answer in time, don't count.

| Plan | Calls a month | Past them |
| --- | --- | --- |
| Free | **1,000,000** | refused until the month turns |
| House Cat | **5,000,000** | refused, or pay as you go at **$1.50 a million** with a cap you set |
| Royal British | **25,000,000** | refused, or pay as you go at **$1.20 a million** with a cap you set |
| Studio | **100,000,000** | by contract |

- The free projects of one account also share **2,000,000** calls a month: several free projects are never a cheaper way to run one game than one paid project.
- Past the allowance, games get `function_quota_exceeded` until the UTC month turns (`errorDetail.resetsAt`, and `retryAfterSeconds`).
- **Pay as you go** is off by default. Switch it on on the project's **Billing** tab with a monthly cap: calls keep working past the allowance until the cap's worth is used, billed per started thousand on your subscription.
- The **Cloud code** page on the dashboard shows the month's calls against the allowance and warns from 80%. So does `get_functions_usage` for [AI assistants](../ai-assistants.md).

{% hint style="info" %}
The paid plans' numbers and rates are not final yet.
{% endhint %}

## On your machine

PurrNet Backend's `npm run demo` runs the C# template on your machine and registers it, so the sample's **Cloud code** page works without deploying anything. `PURR_DEMO_FUNCTIONS=ts npm run demo` runs the TypeScript template instead.
