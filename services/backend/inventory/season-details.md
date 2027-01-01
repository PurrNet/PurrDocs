---
description: The rules of seasons and battle passes, setting them up from a script, and the errors a claim can return.
---

# More about seasons and passes

## Rules of a season

* A project can have 50 seasons for every scope.
* A season lasts up to 366 days.
* Seasons can't overlap. One can start the moment the one before it ends.
* A new season has to start in the future.
* You can move the end of a running season, to a time that is still ahead. Its battle pass moves with it.
* Removing a season also removes the record of what players claimed in it.

A change that breaks the rules for a started season fails with `season_started`.

## Rules of a battle pass

| Setting | |
| --- | --- |
| `season` | A season from the calendar |
| `stat` | The progress. It needs `reset: "season"`, `writes: "server"` and aggregation `sum` or `max` |
| `pass` | The item that unlocks the premium rewards. It can't be a currency, timed, a bundle or gear, and it can't have `maxStack` or `consumeGrants` |
| `tiers` | 1 to 100 tiers. `at` has to grow from one to the next |

Each tier has `free`, `premium` or both, with 1 to 10 items each. A project can have 20 battle passes, and one for each season.

Define the stat before your server writes it. A stat that was created by a write never resets, so a battle pass can't use it.

## Set them up from a script

Seasons are one list:

```json
{ "version": 1, "seasons": [
  { "name": "s1", "description": "Winter",
    "startsAt": "2027-01-01T00:00:00Z", "endsAt": "2027-04-01T00:00:00Z" },
  { "name": "s2",
    "startsAt": "2027-04-01T00:00:00Z", "endsAt": "2027-07-01T00:00:00Z" }
] }
```

Battle passes are part of the [item catalog](settings.md#from-a-script):

```json
{ "version": 1, "items": [ … ], "passes": [
  { "season": "s1", "stat": "xp", "pass": "s1.pass", "tiers": [
    { "at": 100, "free": { "gold": 50 } },
    { "at": 300, "free": { "gold": 50 }, "premium": { "s1.skin": 1 } }
  ] }
] }
```

In an editor script, use `SetSeasonCalendarAsync` and `CheckSeasonCalendarAsync` of `BackendAdminClient`. Over HTTP, use `/api/admin/seasons` with the admin key. The format is at `/api/schema/seasons`.

## Claim for a player

Your server can claim too, for example to give the rewards at the end of a match:

```csharp
await server.Passes(playerId).ClaimAsync("s1");
```

## A pass for each character

If the stat and the pass item are kept for each [entity](../entities.md), so is the battle pass:

```csharp
var hero = PurrServices.entities.Entity("characters", characterId);
var passes = await hero.passes.GetPassesAsync();
```

On your server, use `server.EntityPasses(playerId, "characters", characterId)`. A season can have one pass for players and one for each type of entity.

## Errors of a claim

| `code` | Status | |
| --- | --- | --- |
| `unknown_season` | 404 | That season has no battle pass |
| `season_closed` | 409 | The season hasn't started, or its claims are over. Buying or giving the pass item outside its season fails with this too |
| `tier_locked` | 409 | The player hasn't unlocked the tier |
| `tier_claimed` | 409 | Nothing is left to claim on the tier |
| `pass_required` | 409 | Only premium rewards are left, and the player doesn't have the pass |
| `claim_too_large` | 409 | The claim would create more than 25 pieces of [gear](gear.md). Claim fewer tiers in one call |
| `invalid_tiers` | 400 | Not a list of 1 to 100 different tiers of this pass |
| `season_misconfigured` | 409 | The stat or the season doesn't fit the pass |

## Next

* [Seasons and battle passes](seasons.md): add a season and a pass.
* [More about the inventory](details.md): history, characters, limits and errors.
