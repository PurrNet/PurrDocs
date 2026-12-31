---
icon: bolt
---

# Rules: when something happens

A rule says "when this happens, call that function". When a player's `kills` stat reaches 100, call `grantSlayerBadge`. When a payment is refunded, call `takeBackGems`. When your match server says a match ended, call `rewardMatch`. Your function runs for that player without the game asking for it, with the same signed call and call grant a game's call gets.

```json
{
  "version": 1,
  "rules": [
    {
      "name": "slayerBadge",
      "event": "stat.changed",
      "when": [
        { "field": "stat", "op": "eq", "value": "kills" },
        { "field": "value", "op": "gte", "value": 100 },
        { "field": "previous", "op": "lt", "value": 100 }
      ],
      "function": "grantSlayerBadge"
    }
  ]
}
```

A rule has:

| Field | Meaning |
| --- | --- |
| `name` | letters, digits and `_`, starting with a letter; each name once. At most 50 rules per scope |
| `event` | the event type it waits for (below), or `custom.<name>` for one your game server sends |
| `when` | up to 8 conditions, all of which must hold (none: every event of the type) |
| `function` | the function it calls. Its `callers` must be `servers` or `any`: a rule's call is your server calling |
| `args` | fixed arguments for the function, as JSON (at most 16 KB). The event itself comes separately |
| `perPlayerPerMinute` | how many of this rule's calls one player's events may set off in a minute: 1 to 60, 10 by default |
| `enabled` | `false` keeps the rule without it waiting for anything (Test still works) |
| `description` | a note for whoever reads it next |

Rules belong to a scope: `production` and `editor` each have their own.

## Events

PurrNet Services raises an event **after** the change it reports was stored, never for a refused or failed request. Players never send events.

| Event | Raised when | `data` |
| --- | --- | --- |
| `stat.changed` | a stat write (the player's or your server's) changed a value, the player's own or one of their entities'. Not when the value stayed the same | `stat`, `previous` (null when there was none this period), `value`, `period` |
| `inventory.changed` | a grant, purchase, consume or revoke changed a stack: one event per operation and item | `op` (`grant`, `purchase`, `consume`, `revoke`), `item`, `delta` (positive for a grant or purchase, negative for a consume or revoke), `count` (after) |
| `payment.paid` | a real-money order was paid and its items granted | `provider`, `product`, `orderId`, `quantity`, `amount` (in cents or the currency's smallest unit; null when the store did not say), `currency` (`USD`, `EUR`, ...), `sandbox` (`true` for a test payment) |
| `payment.stuck` | a real-money order was paid but its items could not be granted. Once per purchase; `payment.paid` follows when they are | the same as `payment.paid`, and `reason` (`stack_limit`, `product_unavailable`, `payment_mismatch`, ...) |
| `payment.refunded` | a store reported a refund | the same as `payment.paid` |
| `trade.done` | a trade was carried out: one event for each of its two players | `tradeId`, `with` (the other player) |
| `friend.added` | two players became friends: one event for each | `with` (the other player) |
| `player.active` | the player's game made its first signed-in request of the day (UTC) to this scope. Good for a daily login reward | `day` (`YYYY-MM-DD`) |
| `player.deleted` | the account was deleted (raised after it is gone) | none |
| `custom.<name>` | your game server sent it | what your server sent |

Every event has the same shape:

```json
{
  "id": "evt_...",
  "type": "stat.changed",
  "at": "2026-11-23T12:00:00.000Z",
  "playerId": "steam:76561198000000000",
  "entity": null,
  "source": "player",
  "data": { "stat": "kills", "previous": 99, "value": 100, "period": "..." }
}
```

- `playerId` is the player it is about, or null for an event about nobody.
- `entity` is `{ "type", "id" }` when a stats or inventory event is about one of the player's entities (a character's kills), else null.
- `source` says who caused it: `player`, `server`, `backend` (payments) or `test`.

The full list, with each field's type, is published at `GET /api/schema/events`.

## Conditions

Each condition is `{ "field", "op", "value" }`:

- `field` is one of the event's `data` fields, or `entity.type`. For a `custom.*` event, any top-level field of the data your server sends. A field the event type doesn't have is refused when you save.
- `op` is `eq`, `ne`, `gt`, `gte`, `lt`, `lte` (numbers only for the last four), `in` (one of 1 to 20 values) or `exists` (`true`: the field is there and not null).

To act once when a stat **crosses** a value, check both sides, as `slayerBadge` above does: `value` `gte` 100 and `previous` `lt` 100. With `value` alone, every kill past 100 would call the function again.

## What the function gets

A rule's call is **your game's server calling, for the event's player**:

- `ctx.caller` is a server, and `ctx.playerId` is the event's player.
- It has a call grant for that player, so `ctx.data`, `ctx.stats`, `ctx.inventory` and `ctx.backend` work as in a game's call. `player.deleted`, a test, and an event about nobody come without a grant.
- The event is `ctx.@event` in C# (`event` is a keyword in C#) and `ctx.event` in TypeScript, and `ctx.rule` names the rule. Both are null on every other call.

In C#:

```csharp
[PurrFunction("grantSlayerBadge", callers = FunctionCallers.Servers)]
public static async Task GrantSlayerBadge(FunctionContext ctx)
{
    var e = ctx.@event;                                  // null unless a rule made this call
    if (e == null) throw new FunctionError("not_from_rule");

    // A delivery can come twice: hand the badge out once per event.
    var given = await ctx.data.GetAsync<string>("server.slayerBadge");
    if (given.success && given.data.value == e.id) return;

    await ctx.inventory.GrantAsync("slayerBadge", 1);    // for ctx.playerId, with the call grant
    await ctx.data.SetAsync("server.slayerBadge", e.id);
}
```

`e.data` is a `JObject`: `(string)e.data["stat"]`, `(double)e.data["value"]`, or `e.DataAs<KillsChanged>()` for a class of your own. `e.at` is a `DateTimeOffset`; `e.entity` has `type` and `id`.

In TypeScript:

```ts
export const grantSlayerBadge = defineFunction("grantSlayerBadge", async (ctx) => {
  const e = ctx.event;                                    // null unless a rule made this call
  if (!e) throw new FunctionError("not_from_rule");
  const given = await ctx.data.get<string>("server.slayerBadge");
  if (given.ok && given.data.value === e.id) return;      // already done for this event
  await ctx.inventory.apply([{ op: "grant", item: "slayerBadge", amount: 1 }]);
  await ctx.data.set("server.slayerBadge", e.id);
}, { callers: "servers" });
```

In a test, build the call yourself:

```csharp
var ctx = FunctionContext.ForTest(null, backend,
    @event: FunctionEvent.ForTest("stat.changed", new { stat = "kills", previous = 99, value = 100 }, "steam:1"), rule: "slayerBadge");
```

```ts
const ctx = FunctionContext.forTest(null, { backend, event: { type: "stat.changed", playerId: "steam:1", data: { stat: "kills", value: 100 } }, rule: "slayerBadge" });
```

## Delivery

- **Usually within seconds**, in no set order: two events of one player may arrive either way round.
- **At least once.** A call that couldn't be made or answered (your host down, a timeout, a server error) is tried again after 1, 5, 30 and 120 minutes, then given up. Your function refusing with its own code (`FunctionError`) is its answer and is not tried again. Use `event.id` to act once per event.
- **Counted as calls.** Each delivery is a function call against your month's allowance; past it, deliveries are refused and recorded, not retried.
- **Paused after 10 failures in a row**, like a schedule. Resume it with **Resume** on the dashboard's Rules page, the AI assistant's `resume_rule`, or `POST /api/admin/events/rules/<name>/resume` with the admin key. Saving the rules keeps a rule you did not change exactly as it was, paused and with its counts; a rule you changed (its description too) starts over, unpaused, with new counts.
- **Per-player cap.** Past a rule's `perPlayerPerMinute`, a player's further events are dropped for that rule and counted.
- **Bounded.** At most 10,000 events wait per scope; past that, new ones are dropped and counted.
- **An event no rule wants costs nothing**: it is dropped where it is raised, before anything is stored. A project without rules pays nothing.
- A machine stopping between storing a change and queuing its event can lose that event. Rare, but don't build anything that must never miss one (a payment's items are granted by the payment itself, not by a rule).

## No loops

What a rule's function writes with its call grant raises **no events for rules**. Granting a badge from `inventory.changed` will not call itself again. A function that writes with your secret key from its own host instead is not told apart: the per-player cap and the 10,000 bound limit what such a loop can cost.

## Privacy

Events are not kept:

- An event waits only until its rule's function ran, or was given up (at most about three hours).
- **Deleting an account** removes every event about that player still waiting, before the account goes. Then, if a rule waits for `player.deleted`, your function gets the player id, with no grant, so it can erase what you keep about the player elsewhere.
- **An export** lists the player's events still waiting (`events.pending`: the rule, the type and when; never the data). In C#: `PlayerDataExport.events.pending`.
- A rule's history keeps the last 50 deliveries: when, the outcome, your function's refusal code, how long it took, and which try it was. Never a player id or the event's data, so nothing in it outlives an account.

## Custom events from your game server

Your game server sends its own events with the project's **secret key**. A rule waits for them as `custom.<name>`, and its conditions read the top-level fields of the data:

```csharp
// On your game server (Unity dedicated server or plain .NET)
var server = PlayerServerClient.ForProject(secretKey);
var sent = await server.Events.SendAsync("matchEnded", new { placement = 1, mode = "duo" }, playerId);
// sent.data.id is the id your function sees as ctx.@event.id
```

```ts
const sent = await backend.sendEvent("matchEnded", { placement: 1, mode: "duo" }, { playerId }); // BackendClient with sk_
```

- `name` follows the function naming rule (letters, digits and `_`, starting with a letter, 64 at most) and becomes `custom.<name>`.
- `data` is a JSON object of at most 4 KB (`event_too_large` past that; `invalid_event` for something that isn't an object).
- Leave the player out for an event about nobody. A malformed id is `invalid_player_id`.
- The answer is the same (`202 { id, type }`) whether or not a rule wants the event.
- Each counts toward your server's request budget.

Over HTTP: `POST /api/server/events` with `{ "name", "playerId"?, "data"? }`.

## Setting them up

- **Dashboard**: the project's **Cloud code** page, **Rules** tab. Add a rule at the top, click one to edit it: pick the event, build its conditions from the event's fields, pick the function. **Test** sends a made-up event of the rule's type (with the player and data you give it) to the function now and shows what happened. The function gets `source: "test"` and no grant. Each rule shows its recent runs and its counts: delivered, failed, dropped by the cap, dropped because the queue was full.
- **AI assistant** (MCP): `get_events_schema` (the events and the rules' format), `get_rules`, `check_rules` (judge rules without saving), `set_rules`, `delete_rules`, `test_rule`, `get_rule_runs`, `resume_rule` (resume a paused rule without changing it). No tool sends a custom event: that needs your secret key.
- **Admin API** (admin key): `GET`, `PUT`, `DELETE /api/admin/events/rules` (a `PUT` replaces every rule: one left exactly as it was keeps its counts, failures and pause, a changed or new one starts over; `DELETE` also drops the waiting events), `POST /api/admin/events/rules/check`, `POST /api/admin/events/rules/<name>/test` with `{ "playerId"?, "data"? }`, `GET /api/admin/events/rules/<name>/runs`, `POST /api/admin/events/rules/<name>/resume` (resumes a paused rule). The format's schema: `GET /api/schema/events/rules`. Changes are recorded in the change history.
