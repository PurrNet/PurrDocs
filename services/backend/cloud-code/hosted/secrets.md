---
description: Keep API keys for your hosted cloud functions on the dashboard, and call other services such as a server provider.
---

# Secrets & other services

[Hosted functions](../hosted.md) can use API keys that aren't in your code, and send requests to services outside PurrNet.

## Secrets

The project's owner adds a secret on the dashboard under **Cloud code → Secrets**. Your code reads it by its name:

```csharp
string token = ctx.secrets["ProviderToken"];
```

A change works from the next call on. A scope can have 20 secrets of up to 4 KB each. PurrNet's own keys are refused.

## Call another service

First, the owner adds the service's host, such as `api.example.com`, under **Cloud code → Allowed hosts**. Then use `ctx.http`, a normal `HttpClient`:

```csharp
[PurrFunction("startServer", callers = FunctionCallers.Servers)]
public static async Task<string> StartServer(FunctionContext ctx)
{
    using var request = new HttpRequestMessage(
        HttpMethod.Post, "https://api.example.com/servers");
    request.Headers.Add("Authorization",
        "Bearer " + ctx.secrets["ProviderToken"]);

    using var answer = await ctx.http.SendAsync(
        request, ctx.cancellationToken);
    if (!answer.IsSuccessStatusCode)
        throw new FunctionError("provider_failed");

    return await answer.Content.ReadAsStringAsync();
}
```

This only works in functions with `callers = FunctionCallers.Servers`, so a player can never make your code send requests.

## Good to know

* **A scope can have 5 allowed hosts.** Enter each one's exact name. Only HTTPS works.
* **Redirects aren't followed.** Add the final address.
* **One call can send and receive about 2 MB.**

## Next

* [Start a server for each game](../../game-hosts/my-own-servers.md): a function that calls your server provider.
* [Hosting limits & errors](limits.md): what each error code means.
