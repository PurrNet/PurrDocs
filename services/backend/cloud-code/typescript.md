---
icon: js
description: Write cloud functions in TypeScript or JavaScript and run them on Node, Bun, Deno or Cloudflare Workers.
---

# Functions in TypeScript / JavaScript

You can write cloud functions in TypeScript or JavaScript and run them on [your own host](deploying.md), with Node, Bun, Deno or Cloudflare Workers. PurrNet only hosts [C# functions](hosted.md).

## Write a function

```ts
import { defineFunction, FunctionError } from "@purrnet/functions";

export const claimDailyReward = defineFunction(
  "claimDailyReward",
  async (ctx) => {
    const today = new Date().toISOString().slice(0, 10);

    const last = await ctx.data.get<string>("private.lastClaim");
    if (last.ok && last.data.value === today)
      throw new FunctionError("already_claimed");

    // Two calls at the same moment can't both claim
    const saved = await ctx.data.set("private.lastClaim", today, {
      ifVersion: last.ok ? last.data.version : 0,
    });
    if (!saved.ok) throw new FunctionError("try_again");

    await ctx.inventory.apply([{ op: "grant", item: "gems", amount: 10 }]);
    return { gems: 10 };
  },
  { timeoutMs: 5000, callsPerPlayerPerMinute: 10 }
);
```

Calls on `ctx` never throw. They return `{ ok: true, data }` or `{ ok: false, status, code, error }`, so check `ok`.

## Serve it

On Node, as in the template:

```ts
import { createHandler } from "@purrnet/functions";
import {
  serve, writeManifestIfAsked, writeStubsIfAsked,
} from "@purrnet/functions/node";

const functions = [claimDailyReward];
const args = process.argv;

if (!writeManifestIfAsked(args, functions)
    && !writeStubsIfAsked(args, functions))
  await serve(createHandler({ functions }), { port: 8080 });
```

`createHandler` is a normal `fetch` handler, so Bun, Deno and Workers take it as it is:

```ts
Bun.serve({ port: 8080, fetch: createHandler({ functions }) });
```

Your signing key comes from `PURR_FUNCTION_KEYS`. On a Worker, pass it as `signingKeys`.

## Check the arguments

The second parameter is what the game sent. Give the function a `parseArgs` with any validator, and it only runs with arguments that fit:

```ts
defineFunction("openChest", openChest, {
  parseArgs: (raw) => chestSchema.parse(raw),
});
```

Otherwise the game gets `invalid_args`.

## Typed calls for the game

This writes a C# method for each function into your Unity project:

```bash
npm run stubs -- ../MyGame/Assets/PurrFunctions/PurrFunctionStubs.cs
```

Name the C# types a function uses, or the game gets `object`:

```ts
defineFunction("claimDailyReward", claim, {
  csharp: { result: "MyGame.Shared.DailyRewardResult" },
});
```

## Start from the template

Copy [`js/template`](https://github.com/PurrNet/PurrServices/tree/release/js/template) from the PurrServices repository. It has a function, a test, a `Dockerfile` and a deploy workflow, and needs Node 22.18 or newer.

{% hint style="info" %}
`@purrnet/functions` isn't on npm yet. Copy `js/functions` too, build it with `npm install` and `npm run build`, and copy it into your Docker image.
{% endhint %}

## Good to know

* **The options and `ctx` have the same names as in C#.** See [Functions in C#](csharp.md#set-the-limits-of-a-function). `callers` is `"players"`, `"servers"` or `"any"`, and `ctx.signal` ends with the call. There is no `ctx.files`, `ctx.Log`, `ctx.secrets` or `ctx.http`.
* **`ctx.backend.request(method, path, body)`** reaches any [server route](../game-servers/details.md#over-http) for that player.
* **To change other players,** use `new BackendClient({ context: ctx, credential })` with your project's secret key.
* **In a test,** call `claimDailyReward.run(ctx, undefined)` with a context from `FunctionContext.forTest("steam:1", { backend })`.

## Next

* [Deploy to your own host](deploying.md): signing keys and the GitHub workflow.
* [Rules](rules.md) and [Scheduled functions](schedules.md): call a function without the game.
