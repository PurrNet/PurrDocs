---
description: Find out who really won a match, without trusting a player's machine.
---

# Check a finished match

A player's machine can lie about who won. Before you give out a rank or a reward, ask purrnet.dev.

purrnet.dev replays the match on its own servers and tells you the real result. This works for any match played in a [Consensus room](consensus.md).

## Before you start

You need:

* A game with a [match result](../simulated-code/match-result.md). That's what the check gives you.
* A build of the game made with its PurrNet project linked. Matches from Play Mode can't be checked.
* A server of your own. The examples use Node.js.
* Your project's **secret key**. It starts with `sk_` and is on your project's API keys page on [purrnet.dev](https://purrnet.dev).

Keep the secret key on your server. Never put it in the game.

## Check a match

Install the package on your server:

```bash
npm install @purrnet/consensus
```

Then find the match by its room code, and check it:

```js
import { ConsensusServer } from "@purrnet/consensus";

const consensus = new ConsensusServer({ secretKey: process.env.PURRNET_SECRET_KEY });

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

The result says "player 1 won", but not which of your accounts player 1 was.

If you need to know, [choose who plays](ranked-matches.md) before the match starts. The result then has your own account IDs in it, like `"acc_1"`.

## From another language

You can do the same over HTTPS. Find the match by its room code:

```bash
curl "https://purrnet.dev/api/consensus/matches?room=$ROOM_CODE" -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

Ask for a check, with the match's `id`:

```bash
curl -X POST https://purrnet.dev/api/consensus/matches/$ID/check -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

Then read the match every few seconds, until `check.status` is no longer `waiting`:

```bash
curl https://purrnet.dev/api/consensus/matches/$ID -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

## Limits

* A replay can run for 5 minutes and use 1 GiB of memory.
* A result can be up to 64 KiB of JSON.
* A check catches a faked result. It doesn't catch bots, or a changed game that shows a player hidden information.

## Next

* [Check every match automatically](check-every-match.md): have purrnet.dev call your server when a match ends.
* [Run the check yourself](run-checks-yourself.md): replay matches on your own machines instead.
