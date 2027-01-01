---
description: Find out who really won a match, without trusting a player's machine.
---

# Check a finished match

A player's machine can lie about who won. Before you give out a rank or a reward, ask purrnet.dev. It replays the match on its own servers and tells you the real result.

This works for any match played in a [Consensus room](consensus.md).

## Before you start

You need:

* A game with a [match result](../simulated-code/match-result.md). That's what the check gives you.
* A build of the game made with its [PurrNet project linked](where-a-match-is-played/link-your-project.md). Matches you play in the editor can't be checked.
* A server. The examples use Node.js.
* Your project's **secret key**. It starts with `sk_` and is on your project's API keys page on [purrnet.dev](https://purrnet.dev). Keep it on your server, and never put it in the game.

## Check a match

Install the package on your server:

```bash
npm install @purrnet/consensus
```

Then find the match by its room code, and check it:

```js
import { ConsensusServer } from "@purrnet/consensus";

const consensus = new ConsensusServer({
    secretKey: process.env.PURRNET_SECRET_KEY,
});

const [match] = await consensus.ofRoom(roomCode);
const { status, result } = await consensus.check(match);

if (status === "finished") {
    console.log(result);    // { winner: 1, laps: { 1: 3, 2: 2 } }
}
```

A check usually takes a few seconds. `result` has the same fields as the match result in your game.

## What the status means

Only give rewards when the status is `finished`.

| Status | Meaning |
|---|---|
| `finished` | The game ended normally. The result is final. |
| `unfinished` | The room closed before the game ended. The result shows how things stood. |
| `changed` | Someone edited the game's code during the match, so it can't be checked. |
| `unknown-build` | purrnet.dev doesn't have this build. Build the game with its project linked. |
| `failed` | The replay didn't work. `reason` tells you why. |

## Find out which account won

The result says that player 1 won, but not which of your accounts that was. If you need to know, [choose who plays](ranked-matches.md) before the match starts. The result then has your own account IDs in it, like `"acc_1"`.

## Watch a match again

On your project's **Matches** page, purrnet.dev can play a room's match again. It needs a build of the same simulation, made with your project linked. One build for any platform is enough. If the match's code was changed while it ran, it plays up to the change.

That build sends us the match's code, compiled and as Purr, so we can validate matches and hotfix broken ones. Nothing else in your project is sent. If it can't be sent, you still get your build, and a warning says why. Build again to send it.

## From another language

You can do the same over HTTPS. Find the match by its room code:

```bash
curl "https://purrnet.dev/api/consensus/matches?room=$ROOM_CODE" \
  -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

Ask for a check, with the match's `id`:

```bash
curl -X POST https://purrnet.dev/api/consensus/matches/$ID/check \
  -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

Then read the match every few seconds, until `check.status` is no longer `waiting`:

```bash
curl https://purrnet.dev/api/consensus/matches/$ID \
  -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

## Good to know

* **A check catches a faked result.** It doesn't catch bots, or a changed game that shows a player more than they should see.
* **A replay** can run for 5 minutes and use 1 GiB of memory.
* **A result** can be up to 64 KiB of JSON.

## Next

* [Check every match automatically](check-every-match.md): have purrnet.dev call your server when a match ends.
* [Ranked matches: choose who plays](ranked-matches.md): your server decides who plays.
* [Run the check yourself](run-checks-yourself.md): replay matches on your own machines.
