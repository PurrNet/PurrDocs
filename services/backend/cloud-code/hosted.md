---
icon: cloud
---

# Hosted by PurrNet

Your functions can run without a host of your own: PurrNet runs them. You write them in a folder of your Unity project and deploy from the editor, in **Tools → PurrNet → PurrBackend**. There is no server to rent, no signing key to keep, and nothing to set up in GitHub. Games call them exactly as they call functions on your own host ([calling from the game](README.md#calling-from-the-game)).

Hosted functions are written in C#: a deploy sends the folder's `.cs` files, and PurrNet builds them.

```csharp
using PurrNet.Functions;

public static class ExampleFunctions
{
    public class HelloArgs
    {
        public string name;
    }

    [PurrFunction("hello")]
    public static string Hello(FunctionContext ctx, HelloArgs args)
    {
        ctx.Log("hello from " + ctx.playerId);
        return "Hello, " + (string.IsNullOrEmpty(args?.name) ? "player" : args.name) + "!";
    }
}
```

## Once, before the first deploy

1. **Turn hosting on for the scope** on the dashboard: **Backend → Cloud code**, the **Hosted versions** tab, pick who may deploy (**the Unity editor** to start) and press **Turn on PurrNet hosting**. Only the project's owner can. Start with `staging`, so what you try never touches live players. Each scope is turned on by itself.
2. **Open Tools → PurrNet → PurrBackend** and press **Sign in with your browser**. Your browser opens purrnet.dev; sign in there and type the 8-character code the window shows. The editor never asks for a key, and none is pasted or stored in your project.
3. **Pick the project and scope** in the window. **Project** lists your projects with the backend enabled; **Scope** starts at your build profile's scope.
4. **Make the functions folder**: with none yet, press **Create Assets/PurrFunctions**. It holds an example function and an assembly definition built for the **Editor** platform only.

An editor stays signed in for 90 days. Your signed-in editors are listed on your profile's **API Keys** tab on purrnet.dev, where you can sign any of them out; **Sign out** in the window does the same for this one.

{% hint style="info" %}
The first deploy from a device to a project emails the project's owner, so a deploy from a machine nobody knows about does not go unnoticed.
{% endhint %}

## The functions folder

The folder is an assembly of its own, built for the editor alone. The editor compiles it, so you see mistakes as you type, but no game build ever contains it: server code never ships where anyone could decompile it. PurrServices stops a build if a functions folder is built for players too, or if a player assembly uses `[PurrFunction]`.

- Functions are `[PurrFunction]` static methods, with the same attributes, bounds and `callers` as on your own host ([functions in C#](csharp.md#a-function)).
- No `UnityEngine`: the hosting has none.
- A deploy takes at most **200 files** and **1 MB** of source. File and folder names use letters, digits, `_`, `.` and `-` (no spaces). The window says what is wrong before it sends anything.
- A folder inside it with its own assembly definition is not part of it.

## Typed calls for the game

After every compile, the editor writes a typed method for each function, so your game calls them by name instead of with a string:

```csharp
// The example function: instead of CallAsync<string>("hello", new { name = "Ada" })
var answer = await PurrServices.functions.HelloAsync(new ExampleFunctions.HelloArgs { name = "Ada" });
if (answer.success) Debug.Log(answer.data.result); // "Hello, Ada!"
```

Rename a function or change its arguments, and every call that no longer fits stops compiling, instead of failing when a player reaches it.

- The calls go in a folder next to the functions folder: `Assets/PurrFunctions` gets `Assets/PurrFunctionsStubs`, with `PurrFunctionStubs.cs` and an assembly definition named after yours plus `.Stubs` (for example `MyGame.Functions.Stubs`). Commit both. Don't edit the `.cs` file: the editor writes it again. The assembly definition is yours to change once it exists.
- The game can't see the functions folder, so the file also carries a copy of each argument and result type declared there. A copy has the same namespace, name, fields, JSON names and default values, so what your game sends is what the function reads. It holds data only: no methods, no `[PurrFunction]`, nothing of the server code.
- Unity's default scripts (Assembly-CSharp) use the calls straight away. Game code in an assembly definition of its own adds a reference to the `.Stubs` assembly.
- Functions for game servers (`callers = FunctionCallers.Servers` or `Any`) get a method on `PlayerServerClient.Functions` too, with the player it is for.
- A type that can't be copied stops the file from being written, and the PurrBackend window and the console say which function and why: a generic or abstract type, an interface, or a field with a JSON converter of your own (`StringEnumConverter` with its defaults is fine). Until you fix it, the game keeps the last calls that could be written.
- An assembly that references both the functions folder and the `.Stubs` assembly (an editor test calling both, for example) sees two types with each name. Keep game-side and function-side code apart, as Unity's own assemblies already do.

## Deploying

Press the **Deploy** button (it reads like **Deploy 3 file(s), 4 KB, to MyGame / staging**) and confirm with **Deploy**. The window sends what is on disk at that moment. Then:

1. PurrNet builds the source. If it does not compile, nothing changes, and each problem is listed under the button: click one to open the file at its line.
2. PurrNet calls the new version once. A version that does not load or answer never goes live (`hosted_check_failed`).
3. The new version goes live, and every call in that scope runs it from then on.

The first deploy to a scope takes a few minutes while PurrNet prepares it (also after 14 days without a deploy). The window counts down and deploys again by itself.

A deploy names the version it replaces. If someone else deployed or rolled back in the meantime, yours is refused (`deploy_replaced`) and the window shows what is live now. Deploying the same source as the live version changes nothing.

An AI assistant can deploy too, without the editor, if you give its token that: [Cloud code deploys](../ai-assistants.md#cloud-code-deploys).

## Versions and rolling back

**Versions** lists the scope's kept versions, newest first: its number, when it was deployed, its functions, and which one is live. The scope keeps 5. Press **Roll back** on one to make it live again; it is called once with its own key first, and stays out if it does not answer (`rollback_check_failed`, the live version stays).

The project's owner can set a **rollback floor** on the dashboard (**Backend → Cloud code → Hosted versions**): no version older than it goes live again, by your rollback or by PurrNet's. Use it after an exploit fix, so the fix is never rolled back. Versions below the floor can't be rolled back to.

### When a version breaks

- **Within 10 minutes of a deploy**, PurrNet checks the new version. If it is found broken, PurrNet makes the newest older version that worked live again by itself, and mails the owner. The window shows what happened and what is live now; fix the code and deploy again. With nothing to go back to, the broken version stays live and is marked.
- **After that**, a live version that is in use is checked about once a minute. If it fails two checks in a row, the owner gets a mail; nothing is rolled back, since there is no new deploy to undo.

Only PurrNet's own checks decide. Players' failing calls never roll back a version, so players cannot undo a fix that stops them.

## Logs

What your code writes with `ctx.Log` comes back with each call. Press **Refresh** under **Logs** to read the scope's newest calls: when, which function, the outcome (`ok`, `error`, `failed` or `timeout`), the player (or none, for a server's call for nobody) and the lines. A function that throws keeps the lines it logged before it threw.

- At most 200 lines and 16 KB a call; the rest is cut.
- Kept 7 days at most: each player's newest 200 calls, and the scope's newest 5,000.
- A player's logs are deleted with their account and are part of their data export. Don't log personal data, other players' details or secrets: everyone who reads the project's logs reads them.
- Your players never see them.

## Secrets

A token of another service goes in the scope's **secrets**: the project's owner sets them on the dashboard, **Backend → Cloud code**, **Secrets** tab. Your code reads them as `ctx.secrets["name"]`. They come with each call and are gone when it ends, so a change takes effect on the next call. At most 20 a scope, 4 KB each; a key of PurrNet Services is refused as a secret.

## Calling other services

A function that only servers may call can reach services outside PurrNet, such as your game server provider's API, with `ctx.http`:

```csharp
[PurrFunction("startServer", callers = FunctionCallers.Servers)]
public static async Task<string> StartServer(FunctionContext ctx)
{
    using var request = new HttpRequestMessage(HttpMethod.Post, "https://api.example.com/servers");
    request.Headers.Add("Authorization", "Bearer " + ctx.secrets["ProviderToken"]);
    using var answer = await ctx.http.SendAsync(request, ctx.cancellationToken);
    if (!answer.IsSuccessStatusCode) throw new FunctionError("provider_failed");
    return await answer.Content.ReadAsStringAsync();
}
```

1. The project's owner adds the host (`api.example.com`) on the dashboard: **Backend → Cloud code**, **Allowed hosts** tab. At most 5 per scope, https only, each by its exact name.
2. The service's token goes in **Secrets**, never in the source.
3. The function has `callers = FunctionCallers.Servers`. Functions your players can call never reach other services, so no player can make your code send requests.

`ctx.http` is a normal `HttpClient` that ends with the call. It follows no redirects. A host that is not allowed throws an `HttpRequestException` that names it. One call can send and receive about 2 MB.

## What hosted code can reach

A hosted function acts for the player it was called for, through the call's grant, as on your own host. Hosted code is held to more:

- It reaches **that player's own** data, files, stats and inventory. Anything else answers `hosted_grant_not_accepted`.
- The grant works only while the call runs: code that keeps it for later gets `function_grant_invalid`.
- Each call has the function's own `timeoutMs` (at most 15 seconds) and **256 MB**. When the timeout passes, `ctx.cancellationToken` ends: honour it so the code stops on time.
- A scope runs at most **5** hosted calls at once, and one player at most **2** of them.

## Limits and fair use

PurrNet hosts functions for free in development and production. Compute usage never incurs charges.

| | |
| --- | --- |
| Hosted scopes | 3 per project |
| Hosted projects | 5 among an account's free projects |
| Deploys | 10 an hour, 50 a UTC day and 500 a UTC month per scope |
| Compute | a fair-use line of **20 hours a month** per free project, at 256 MB |
| Calls | the [cloud code fair-use line](README.md#fair-use) |

- Past the compute line nothing is refused. A safety limit at **10 times the line** stops abuse: past it, hosted calls get `hosting_compute_exceeded` until the UTC month turns. A studio's own host is never held to it.
- Every hosted call that may have run counts toward the month's calls, one that failed or timed out too.

## Errors

| `errorCode` | Means | What to do |
| --- | --- | --- |
| `build_failed` | the source did not compile; nothing changed | fix the problems listed under the deploy button |
| `hosted_check_failed` | the new version did not load or answer; nothing changed | look at what runs when the code starts, then deploy again |
| `hosting_preparing` | the scope's first deploy (or the first after 14 idle days): PurrNet is still preparing it | nothing: the window deploys again by itself |
| `hosting_not_enabled` | hosting is off for this scope | the owner turns it on in **Backend → Cloud code → Hosted versions** |
| `deploy_source_not_allowed` | this scope does not take deploys from the editor | the owner changes **Deploys from** in **Backend → Cloud code → Hosted versions** |
| `deploy_replaced` | someone deployed or rolled back since; nothing changed | look at the versions, then deploy again |
| `rate_limited`, `hosting_deploy_limit` | the scope's deploys this hour, day or month are used up | wait until the time in the message |
| `below_rollback_floor` | the version is older than the rollback floor; nothing changed | roll back to the floor or newer, or deploy a fix |
| `rollback_check_failed` | the kept version did not answer; the live one stays | deploy instead |
| `below_baseline` | the version was built on a runtime PurrNet has since replaced for its safety | deploy instead |
| `hosting_limit_reached` | turning hosting on past 3 scopes in the project, or 5 hosted projects in the account (`limit`, `allowed`) | deploy to a scope or project that is already hosted |
| `hosting_account_too_new` | the owner's account is younger than 24 hours (`hours`) | turn hosting on again once it is that old |
| `hosting_suspended` | PurrNet suspended hosting for the project or account | contact PurrNet support |
| `hosting_compute_exceeded` | the project passed this month's compute safety limit; the function did not run | wait for `resetsAt`, or contact PurrNet |
| `function_busy`, `function_player_busy` | the scope already runs 5 hosted calls, or this player 2; the function did not run | try again after `retryAfterSeconds` |
| `function_waking` | the functions are waking after a quiet spell, or a deploy is finishing | try again after a few seconds |
| `hosting_busy` | PurrNet's hosting is at capacity; the function did not run | try again after `retryAfterSeconds` |
| `functions_paused` | PurrNet paused the game's hosted functions; nothing runs | contact PurrNet support |
| `hosted_grant_not_accepted` | hosted code asked for something beyond the player's own data, files, stats and inventory | keep the function to that player |

The window shows each error's message with its code in brackets: search this page for the code.
