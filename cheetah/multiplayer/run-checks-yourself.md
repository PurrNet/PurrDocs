---
description: Replay matches on your own machines instead of purrnet.dev's.
---

# Run the check yourself

[purrnet.dev checks matches for you](check-match.md), so most games don't need this page. Use it if you want to replay matches on your own machines.

Your server needs a **replay file** (`.prw`) for each build you release. It contains the game's simulation.

## 1. Save the replay file

Do this after each release. Play one match with the new build, then run this in your server's folder:

```bash
npx purr-consensus add <the match's room code or ID>
```

It saves the file in a folder called `replays`. The command reads your secret key from `PURRNET_SECRET_KEY`.

## 2. Check matches with it

Give the folder as `replays`, and call `checkHere` instead of `check`:

```js
const consensus = new ConsensusServer({
    secretKey: process.env.PURRNET_SECRET_KEY,
    replays: "replays",
});

const { status, result } = await consensus.checkHere(match);
```

The answer is the same as from `check`. If the folder has no file for the match's build, the status is `unknown-build`.

Long matches take longer to replay. Time one of yours before you choose a server.

## From another language

This prints the answer as JSON:

```bash
npx purr-consensus check <the match's room code or ID> --here
```

## Keep the file private

A replay file contains the names of your match's singletons, components, inputs, commands and their fields. The game you release doesn't contain those names.
