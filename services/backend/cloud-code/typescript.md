---
icon: js
---

# Functions in TypeScript / JavaScript

`@purrnet/functions` is the same as the C# package for TypeScript and JavaScript, with no dependencies. The endpoint is a standard `fetch` handler, so it runs on **Node**, **Bun**, **Deno** and **Cloudflare Workers**.

```ts
import { defineFunction, FunctionError } from "@purrnet/functions";

export const claimDailyReward = defineFunction(
  "claimDailyReward",
  async (ctx) => {
    const last = await ctx.data.get<string>("private.dailyReward.lastDay");
    if (last.ok && last.data.value === today()) throw new FunctionError("already_claimed");
    await ctx.data.set("private.gems", held + gems);      // as the caller, with the call grant
    return { gems, streak };
  },
  { timeoutMs: 5000, callsPerPlayerPerMinute: 10 }
);
```

```ts
// main.ts on Node (the template): node src/main.ts
import { createHandler } from "@purrnet/functions";
import { serve, writeManifestIfAsked, writeStubsIfAsked } from "@purrnet/functions/node";

const functions = [claimDailyReward];
if (!writeManifestIfAsked(process.argv, functions) && !writeStubsIfAsked(process.argv, functions)) {
  await serve(createHandler({ functions }), { port: 8080 });   // keys from PURR_FUNCTION_KEYS
}
```

```ts
// Bun, Deno or a Worker: the handler as it is
Bun.serve({ port: 8080, fetch: createHandler({ functions, signingKeys: process.env.PURR_FUNCTION_KEYS }) });
```

## A function

- **`defineFunction(name, run, options)`**: `run(ctx, args)` answers the result (any JSON value, or a promise of one).
- **Options**: `timeoutMs`, `argsMaxBytes`, `resultMaxBytes`, `callsPerPlayerPerMinute` (the same bounds as C#), `callers` (`"players"`, `"servers"` or `"any"`), `parseArgs`, `csharp`.
- **`parseArgs`** checks the arguments a game sent before your function runs: `parseArgs: (raw) => schema.parse(raw)` with any validator. A throw is `invalid_args` and the function does not run.
- **Refuse** with `throw new FunctionError("code")`; anything else thrown is logged and is only `function_failed` to the game.

## The context

`ctx.playerId` (the caller, the player a server named, or `null`), `ctx.caller` (`"player"` or `"server"`), `ctx.scope`, `ctx.callId`, `ctx.signal`, `ctx.schedule` (the [schedule](schedules.md) that ran it, or `null`), `ctx.event` and `ctx.rule` (the event a [rule](rules.md) called it about, and the rule's name, or `null`), and `ctx.data`, `ctx.stats`, `ctx.inventory` for that player with the call grant. `ctx.backend.request(method, path, body)` reaches any [trusted-server route](../game-servers.md#over-http) for that player.

Every call answers `{ ok: true, data }` or `{ ok: false, status, code, error, detail }`: check `ok`, as the template does.

`BackendClient` takes only a call grant or the project's secret key, over https, and follows no redirect. Inside a function, `new BackendClient({ context: ctx, credential })` uses the call's scope. A call grant (`fg_`) goes to the call's backend. The secret key (`sk_`) goes only to the `backendUrl` you give, or to PurrNet's backend without one, never to the address a call names: give `backendUrl` for a self-hosted backend. On your own server, with the secret key, it also calls your servers' functions: `client.callFunction("rewardMatch", args, { playerId })`.

## Typed calls for the game

```bash
npm run stubs -- ../MyGame/Assets/PurrFunctions/PurrFunctionStubs.cs
```

This writes the same C# file the C# package writes, so the game calls `PurrServices.functions.ClaimDailyRewardAsync()`. TypeScript types cannot become C# types, so tell it the C# types a function uses, or it uses `object`:

```ts
defineFunction("claimDailyReward", run, { csharp: { result: "MyGame.Shared.DailyRewardResult" } });
```

## Testing

```ts
const ctx = FunctionContext.forTest("steam:1", { backend: new BackendClient({ backendUrl, credential: "fg_test", scope: "editor", fetch: fake }) });
await claimDailyReward.run(ctx, undefined);
```

## Getting started

Copy the template (PurrServices `js/template`): `src/`, `test/`, `package.json`, the `Dockerfile`, `fly.toml` and the deploy workflow. Node 22.18 or later runs the TypeScript as it is, with no build step. Then follow [Deploying](deploying.md).
