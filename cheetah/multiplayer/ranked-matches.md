---
description: Create a match for the players your matchmaker found, and give each one a pass to join with.
---

# Ranked matches: choose who plays

In a ranked match, your server decides who plays. It creates the match and gives each player a **pass**. A pass works like a room code, but only for that player.

When you [check the match](check-match.md), the result has your own account IDs in it, so you know who to reward.

## Before you start

You need:

* A game that plays in [Consensus rooms](consensus.md), with its [PurrNet project linked](where-a-match-is-played/link-your-project.md).
* A server that knows which players are signed in.
* The `@purrnet/consensus` package and your secret key on that server. See [Check a finished match](check-match.md#before-you-start).

## 1. Create the match

Do this when your matchmaker has found the players:

```js
import { ConsensusServer } from "@purrnet/consensus";

const consensus = new ConsensusServer({
    secretKey: process.env.PURRNET_SECRET_KEY,
});

const { passes } = await consensus.create({
    name: "ranked-8841",
    players: ["acc_1", "acc_2"],
});

await sendToPlayer("acc_1", passes["acc_1"]);
await sendToPlayer("acc_2", passes["acc_2"]);
```

`sendToPlayer` is your own function. Send each player only their own pass: whoever has it can play as them.

| Option | Meaning |
|---|---|
| `name` | Your name for the match. Use a new one each time. |
| `players` | Your account IDs. The first one is player 1. Other players never see them. |
| `region` | Optional. Where the match runs, like `"france"`. By default, near the first player to join. |
| `expiresIn` | Optional. How many seconds players have to start the match. By default, one hour. |
| `build` | Optional. Only allow this build of the game. |

If the request fails, send it again with the same name and players. You get the same passes.

## 2. Join with the pass

Every player joins with their pass. Nobody has to open the room first.

{% tabs %}
{% tab title="Unity" %}
From a menu, load the level in the same method:

```csharp
Session.Join(pass);
SceneManager.LoadScene("Arena");
```

With [Lion's NetworkManager](../unity/with-networkmanager/consensus.md) and PurrTransport, every player starts as a host instead, with the pass as the room's name:

```csharp
transport.roomName = pass;
networkManager.StartHost();    // on every machine
```
{% endtab %}

{% tab title="Godot" %}
```gdscript
Session.join(match_pass)
```
{% endtab %}

{% tab title="Godot C#" %}
```csharp
Session.Join(pass);
```
{% endtab %}

{% tab title="Three.js" %}
```ts
Session.join(pass);
```
{% endtab %}

{% tab title="Unreal" %}
```cpp
UPurrMatch* Match = GetGameInstance()->GetSubsystem<UPurrMatch>();
Match->Join(Pass);
```
{% endtab %}
{% endtabs %}

To come back after a lost connection or a restart, a player joins with the same pass.

## 3. Check the result

When the match is over, [check it](check-match.md). The players in the result are your account IDs:

```js
const match = await consensus.named("ranked-8841");
const { status, result } = await consensus.check(match);

if (status === "finished") {
    console.log(result.winner);    // "acc_2"
}
```

If you [check every match automatically](check-every-match.md), your server is also called for rooms that anyone could join. Those have no `match.players`, so you can skip them.

## From another language

Create the match over HTTPS:

```bash
curl https://purrnet.dev/api/consensus/matches \
  -H "Authorization: Bearer $PURRNET_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "name": "ranked-8841", "players": ["acc_1", "acc_2"] }'
```

The answer contains the match's `id` and the `passes`.

## Good to know

* **Everyone needs the same build of the game.**
* **A match can be played once.** After that, its passes stop working.
* **Your own [check of who joins](who-may-join.md) doesn't run in these matches,** because no player is the host. The passes replace it.

{% tabs %}
{% tab title="Unity / Unreal" %}
* **If your game has several maps, don't let a player's machine choose.** The match starts in the level of whoever joins first. Choose the map in simulated code, or store it in the match result and compare it on your server.
{% endtab %}
{% endtabs %}

## Next

* [Check a finished match](check-match.md): find out who won without trusting a player's machine.
* [Check every match automatically](check-every-match.md): have purrnet.dev call your server when a match ends.
