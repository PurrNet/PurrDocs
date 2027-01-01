---
description: Run C# cloud functions in your own ASP.NET Core app, share code with Unity and generate typed calls for your game.
---

# C# on your own host

You can run your [C# functions](../csharp.md) in your own ASP.NET Core app instead of [with PurrNet](../hosted.md). PurrNet still signs players in and calls your functions. Your code can then also use your secret key, for example to change other players.

## Start from the template

Copy [`dotnet/template`](https://github.com/PurrNet/PurrServices/tree/release/dotnet/template) from the PurrServices repository. It has a daily reward function, code shared with Unity, tests, a `Dockerfile` and a deploy workflow.

{% hint style="info" %}
`PurrNet.Functions` isn't on NuGet yet. Reference `dotnet/PurrNet.Functions` from a copy of the PurrServices repository, and copy it into your Docker image too.
{% endhint %}

`Program.cs` serves the functions at `/purr`:

```csharp
if (PurrFunctions.WriteManifestIfAsked(args)) return;   // for the deploy
if (FunctionStubs.WriteIfAsked(args)) return;           // typed calls

var app = WebApplication.CreateBuilder(args).Build();
app.MapGet("/health", () => "ok");
app.MapPurrFunctions("/purr");
app.Run();
```

It reads your signing key from `PURR_FUNCTION_KEYS`. See [Deploy to your own host](../deploying.md).

## Share code with Unity

The template keeps the rules of the game in `Assets/Shared`. Unity compiles that folder, and so does the functions project, so the game can show what the server will give. Shared code can't use `UnityEngine`, and has to be C# 9.

## Typed calls for the game

This writes a method for each function into your Unity project:

```bash
dotnet run --project Functions -- \
  --purr-stubs ../Assets/PurrFunctions/PurrFunctionStubs.cs \
  --purr-shared ../Assets/Shared
```

The game then calls `PurrServices.functions.ClaimDailyRewardAsync()`. Run it again after you change a function. The template's tests fail while the file is out of date.

Argument and result types have to be public and in the shared folder.

## Change other players

`ctx` only reaches the player who called. For a gift or a guild, use the project's secret key from your host's environment:

```csharp
var server = PlayerServerClient.ForProject(
    Environment.GetEnvironmentVariable("PURR_SECRET_KEY"), ctx.scope);
await server.Inventory(friendId).GrantAsync("gems", 5);
```

## Without `PurrNet.Functions`

Code that handles the signed request itself can act for the calling player with the call's grant (`fg_…`):

```csharp
var player = PlayerServerClient.ForFunctionCall(
    call.backendUrl, call.grant, call.scope);
await player.Inventory(call.playerId).GrantAsync("gems", 50);
```

The grant works for that player, until the call is over.

## Next

* [Deploy to your own host](../deploying.md): signing keys and the GitHub workflow.
* [Functions in C#](../csharp.md): arguments, limits and the context.
