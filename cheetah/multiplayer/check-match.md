---
description: Have purrnet.dev run a finished match again and tell your server who really won, without trusting a player's machine.
---

# Check a finished match

Your game played a match in a [Consensus room](consensus.md), and it's over. Before you grant a rank or a reward, have purrnet.dev **check** it: it runs the match again from what the relay recorded, and tells your server the result. No player's machine is asked, so none can lie about it.

It works for every Consensus match of your project. There's nothing to add to the game besides its [match result](../simulated-code/match-result.md), which is what the check gives you.

## Ask for the check

On a server of yours, install the package. The examples use Node.js, and [other languages](#from-another-language) can do the same.

```bash
npm install @purrnet/consensus
```

Give it the project's **secret key** (`sk_...`), from the API keys page of your project on [purrnet.dev](https://purrnet.dev). Keep the key on your server and never put it in the game.

```js
import { ConsensusServer } from "@purrnet/consensus";

const consensus = new ConsensusServer({ secretKey: process.env.PURRNET_SECRET_KEY });

const [match] = await consensus.ofRoom(code);                 // The newest match of that room code
const { status, result } = await consensus.check(match);      // Mostly takes a few seconds
if (status === "finished") await grant(match.id, result);     // `grant` is yours
```

`result` is your [match result](../simulated-code/match-result.md) with the fields you gave it.

| `status` | What it means |
|---|---|
| `finished` | The game finished the match. The result is final |
| `unfinished` | The room closed before that, and the result is how things stood. What it's worth is yours to decide |
| `changed` | The code was changed while it was played, so it can't be checked |
| `unknown-build` | purrnet.dev has no replay file of its build, as in Play Mode. A build of the game made with its project linked sends one |
| `failed` | It couldn't be run again. `reason` says why |

Only builds that people of your project published can be checked. To accept one release alone, compare `match.build`.

## Know which account a player is

In a room anyone could join, a player in the result is the number of their `PlayerID`, like `1`. That doesn't say which of your accounts it was, and a player's machine could lie about it.

To grant something to an account, [choose who plays](ranked-matches.md): your server makes the match and gives each player a pass. A player in the result is then your own ID for them, like `"acc_1"`.

## Hear when a match is over

purrnet.dev can tell your server a few seconds after each match ends, and again once its check is done. Set the address once, and keep the secret it answers with:

```js
const { secret } = await consensus.setWebhook("https://api.example.com/purrnet");
```

```js
import { readWebhook } from "@purrnet/consensus";

app.post("/purrnet", express.raw({ type: "*/*" }), async (request, response) => {
    let match;
    try {
        match = readWebhook(secret, request.headers, request.body);   // The bytes as they came, not parsed JSON
    } catch {
        return response.sendStatus(400);      // Someone else sent it
    }
    if (match?.check?.status === "finished") await grant(match.id, match.check.result);
    else if (match?.status === "ended" && !match.check) await consensus.askCheck(match);
    response.sendStatus(204);                 // Within 10 seconds, or it's sent again
});
```

`askCheck` asks without waiting, and `match.check` is `waiting` until it's done. Grant once for each match ID, as a message can come twice. What your server doesn't take is sent again for three days.

### Without a webhook

`list` gives the matches that are over, from where you were:

```js
let after = await load();                     // Where you were, null the first time
for (;;) {
    const { matches, next, more } = await consensus.list({ after });
    for (const match of matches) {
        const { status, result } = await consensus.check(match);
        if (status === "finished") await grant(match.id, result);
    }
    await save(after = next);
    if (!more) await new Promise(done => setTimeout(done, 10_000));
}
```

`load` and `save` are yours. With a webhook, go through the list once when your server starts, for what it missed.

## From another language

It's all plain HTTPS, with your secret key in each request. List the finished matches, 50 at a time, and send the answer's `next` as `?after=` to go on from there. `?room=` gives the matches of one room code:

```bash
curl https://purrnet.dev/api/consensus/matches -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

Ask for a match's check, and read the match until its `check` isn't `waiting`:

```bash
curl -X POST https://purrnet.dev/api/consensus/matches/$ID/check -H "Authorization: Bearer $PURRNET_SECRET_KEY"
curl https://purrnet.dev/api/consensus/matches/$ID -H "Authorization: Bearer $PURRNET_SECRET_KEY"
```

`PUT { "url": "..." }` to `/api/consensus/webhook` sets the webhook. Its messages are signed as [Standard Webhooks](https://www.standardwebhooks.com) says, which has libraries for most languages. Their `type` is `match.ended`, `match.checked`, or `match.lost` for one that was played and of which nothing came. `data` is the match.

## Optional: run the check yourself

You can also run matches again on your own machines, and need nobody's word for a result. Your server then needs the simulation of each build you released. That is a **replay file** (`.prw`). Of the rest of your game it has only the names of the match's singletons, components, inputs, commands and their fields, which a recording of a match shows them by. The game you release has none of that. After each release, play one match with it and save its file:

```bash
npx purr-consensus add <the match's name, room or ID>
```

Keep the folder with your server's code, and give it as `replays`:

```js
const consensus = new ConsensusServer({ secretKey: process.env.PURRNET_SECRET_KEY, replays: "replays" });

const { status, result } = await consensus.checkHere(match);
```

The answer is the same as from `check`. A match of a build that isn't in the folder is `unknown-build`. In another language, `npx purr-consensus check <match> --here` prints it as JSON.

A long match or a heavy game takes a while. Time one of yours before you size your servers.

## Limits

* A player who loses the connection or quits takes nothing away: the match goes on for the others, and is recorded to its end. If the relay itself crashes, purrnet.dev has the match up to its last minute. It's `ended` some ten minutes later, and its `ending` is `stopped`.
* purrnet.dev runs a match for five minutes at most, and it can use 1 GiB of memory. A result can be 64 KiB of JSON.
* A match is checked once. Asking again gives the same answer, unless it `failed` or its build came later.
* The check proves that the result follows from what the players pressed. It can't tell a person from a program that plays for them. Every machine has the whole match, so a changed game can also show its player what they shouldn't see.

## Next

* [Ranked matches: choose who plays](ranked-matches.md): a pass for each account, so the result names your players.
* [Finish a match and store its result](../simulated-code/match-result.md): what the check gives you.
* [Find a desync](../testing/desync-check.md): make sure your simulated code comes out the same on every machine.
