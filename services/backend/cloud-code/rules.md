---
icon: bolt
description: Call a cloud function when a stat changes, an item is granted, a payment arrives or your game server sends an event.
---

# Rules: when something happens

A rule calls one of your functions when something happens to a player: give a badge at 100 kills, or a reward when your match server says the match is over. The game doesn't have to ask for it.

## Add a rule

On the dashboard, open **Cloud code → Rules** and add one. For a badge at 100 kills:

1. Choose the event **stat.changed**.
2. Add three conditions: `stat` is `kills`, `value` is at least 100, and `previous` is less than 100. The last one makes sure that the rule fires once, and not for every kill after it.
3. Choose the function, `grantSlayerBadge`, and save.
4. Press **Test** to call the function with a made-up event.

[Every event](rules/events.md) has the full list, with the fields you can use in conditions.

## Write the function

The function needs `callers` `Servers` or `Any`. `ctx` works for the player the event is about:

{% tabs %}
{% tab title="C#" %}
```csharp
[PurrFunction("grantSlayerBadge", callers = FunctionCallers.Servers)]
public static async Task GrantSlayerBadge(FunctionContext ctx)
{
    var e = ctx.@event;   // null when a rule didn't call this
    if (e == null) throw new FunctionError("not_from_rule");

    // The same event can arrive twice
    var given = await ctx.data.GetAsync<string>("server.slayerBadge");
    if (given.success && given.data.value == e.id) return;

    await ctx.inventory.GrantAsync("slayerBadge", 1);
    await ctx.data.SetAsync("server.slayerBadge", e.id);
}
```

Read a field with `(double)e.data["value"]`, or all of them into your own class with `e.DataAs<KillsChanged>()`.
{% endtab %}
{% tab title="TypeScript" %}
```ts
export const grantSlayerBadge = defineFunction("grantSlayerBadge",
  async (ctx) => {
    const e = ctx.event;   // null when a rule didn't call this
    if (!e) throw new FunctionError("not_from_rule");

    // The same event can arrive twice
    const given = await ctx.data.get<string>("server.slayerBadge");
    if (given.ok && given.data.value === e.id) return;

    await ctx.inventory.apply([
      { op: "grant", item: "slayerBadge", amount: 1 },
    ]);
    await ctx.data.set("server.slayerBadge", e.id);
  }, { callers: "servers" });
```

`e.data` has the event's fields.
{% endtab %}
{% endtabs %}

## Send your own events

Your [game server](../game-servers.md) can send events with the secret key:

```csharp
await server.Events.SendAsync(
    "matchEnded", new { placement = 1, mode = "duo" }, playerId);
```

A rule waits for it as `custom.matchEnded` and can check `placement` and `mode`. The data can be up to 4 KB.

## Good to know

* **Events usually arrive within seconds,** in any order. A missed one is tried again for about two and a half hours.
* **After 10 failures in a row,** a rule pauses. Press **Resume** on the dashboard.
* **A rule never sets off another rule.** What its function changes through `ctx` raises no events.
* **One player can fire a rule 10 times a minute.** You can set it from 1 to 60. Events over that are dropped.
* **Each call counts toward your [calls per month](README.md#fair-use).**

## Next

* [Every event](rules/events.md): when each one fires, its fields and the conditions.
* [More about rules](rules/details.md): retries, tests, privacy and setting rules from a script.
* [Scheduled functions](schedules.md): call a function at a set time.
