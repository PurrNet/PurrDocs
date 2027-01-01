---
description: Have purrnet.dev call your server when a match ends, and again with the result.
---

# Check every match automatically

purrnet.dev can call your server each time a match ends. Your server then asks for a [check](check-match.md), and gets a second call with the result.

## Set your server's address

Do this once. Store the `secret` it gives you, because the next step needs it:

```js
const { secret } =
    await consensus.setWebhook("https://api.example.com/purrnet");
```

`consensus` is the `ConsensusServer` from [Check a match](check-match.md#check-a-match).

## Handle the calls

This example uses Express:

```js
import { readWebhook } from "@purrnet/consensus";

const raw = express.raw({ type: "*/*" });

app.post("/purrnet", raw, async (request, response) => {
    let match;
    try {
        match = readWebhook(secret, request.headers, request.body);
    } catch {
        return response.sendStatus(400);    // not from purrnet.dev
    }

    if (match?.check?.status === "finished") {
        await giveRewards(match.id, match.check.result);
    } else if (match?.status === "ended" && !match.check) {
        await consensus.askCheck(match);    // the match just ended
    }
    response.sendStatus(204);
});
```

`giveRewards` is your own function.

* **Give rewards once per match ID.** The same call can arrive twice.
* **Pass the raw body** to `readWebhook`, not parsed JSON. It checks the call's signature.
* **Answer within 10 seconds.** Otherwise purrnet.dev calls again, for up to three days.

## Catch up after downtime

If your server was off for more than three days, it missed some calls. Go through the list of finished matches when it starts:

```js
let after = await loadPosition();    // null the first time
let more = true;

while (more) {
    const page = await consensus.list({ after });
    for (const match of page.matches) {
        const { status, result } = await consensus.check(match);
        if (status === "finished") await giveRewards(match.id, result);
    }
    after = page.next;
    more = page.more;
    await savePosition(after);
}
```

`loadPosition` and `savePosition` are your own functions. They remember how far you got.

To work without a webhook, run this code every few seconds instead.

## From another language

Set the address with `PUT https://purrnet.dev/api/consensus/webhook` and the body `{ "url": "..." }`. Send your secret key as in [Check a match](check-match.md#from-another-language).

Each call has a `type`, and the match in `data`:

| Type | Meaning |
|---|---|
| `match.ended` | A match is over. Ask for its check now. |
| `match.checked` | The check is done. |
| `match.lost` | A match you [made for chosen players](ranked-matches.md) was played, but its recording was lost. |

The calls are signed with [Standard Webhooks](https://www.standardwebhooks.com), which has libraries for most languages.

## Next

* [Check a finished match](check-match.md): what each status means.
* [Ranked matches: choose who plays](ranked-matches.md): your server decides who plays.
