---
description: Call your hosted cloud functions with typed methods that the editor writes for you after every compile.
---

# Typed calls

After every compile, the editor writes a method for each function in your [functions folder](../hosted.md). Your game calls that instead of a name in a string:

```csharp
var args = new ExampleFunctions.HelloArgs { name = "Ada" };
var answer = await PurrServices.functions.HelloAsync(args);
if (answer.success)
    Debug.Log(answer.data.result);
```

When you rename a function or change its arguments, calls that no longer fit stop compiling.

Functions that servers can call get a method on `PlayerServerClient.Functions` too:

```csharp
await server.Functions.RewardMatchAsync(
    new MatchResult { won = true }, playerId);
```

## Where they are

The methods are in a folder next to your functions, such as `Assets/PurrFunctionsStubs`. Commit it, and don't edit its `.cs` file. If your game code has its own assembly definition, add a reference to the one in that folder, which ends in `.Stubs`.

The game can't see the functions folder, so the file has a copy of each argument and result type. A copy only holds the fields, never your server code.

## When a type can't be copied

The window and the console name the function and the reason. A type can't be generic, abstract or an interface, and its fields can't use your own JSON converters. Until you fix it, the game keeps the last methods that worked.

## Call by name

Without the typed methods, call a function by its name:

```csharp
var opened = await PurrServices.functions.CallAsync<ChestLoot>(
    "openChest", new { chest = "gold" });
```

## Next

* [Functions in C#](../csharp.md): arguments, results and errors.
* [Cloud code](../README.md): who can call a function.
