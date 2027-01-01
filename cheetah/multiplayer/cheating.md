---
description: What a cheater can and can't do in your game, and how to set it up so that winning means something.
---

# Cheating: what works and what doesn't

Sooner or later, a player will open your game in a memory editor and give themselves a million gold. Almost always, all they get is a wrong number on their own screen. In the match, they still have 40.

That's because players send only **what they did**: the keys, the stick, the button they clicked. Every machine works out the result with the same code. If someone changes their copy of the game, it gets a different answer, and nobody else believes it.

{% embed url="https://youtu.be/PA6jVz0RSmo" when="available" %}

## What a cheater can try

| The cheater tries to | Does it work? |
|---|---|
| Give themselves health, ammo or gold | **Almost never.** See the two exceptions below |
| Teleport, fly or walk through walls | **No.** Your game's rules move every player |
| Speed up their game to act more often | **No.** The match doesn't run on their clock |
| Skip a cooldown, or buy without paying | **Only if your code doesn't check.** See [Check what players ask for](#check-what-players-ask-for) |
| See through walls, or read other players' cards | **Yes, unless you hide them.** See [Keep secrets off their machine](#keep-secrets-off-their-machine) |
| Say they won when they lost | **Yes, if you take their word for it.** See [Don't ask the player who won](#dont-ask-the-player-who-won) |
| Let a program aim or play for them | **Yes.** See [What Cheetah can't stop](#what-cheetah-cant-stop) |

{% hint style="warning" %}
**There are two exceptions:**

* **A player who hosts.** Everyone follows the host's copy of the match, million gold included.
* **A player who has been alone in a Consensus room for a while.** Whoever joins plays the match again on their own machine, so they get the right one. If that would take more than 20 seconds, they get the lone player's copy instead. Players who work together and outnumber the others can pass on a wrong copy at any time. To rule out both, set [Late Joiners](consensus/late-joiners.md) to **Always Checked**. Joining a long match then takes longer. In any case, [checking the match](check-match.md) tells you who really won in such a room, because it plays the match again from the start.
{% endhint %}

## Choose who runs the match

| [Hosting Mode](README.md#hosting-mode) | Can a player change the match? | Can you hide things? | Can you trust the result? | Use it for |
|---|---|---|---|---|
| **Player Hosted** | The host can | Yes, except from the host | No | Friends |
| **[Consensus](consensus.md)**, the default | Only as described above, unless you [always check](consensus/late-joiners.md) | No, every machine has the whole match | Yes, once you [check it](check-match.md) | Competition with no secrets, such as a race or a fighting game |
| **[Dedicated Server](where-a-match-is-played/dedicated-servers.md)** | No | Yes, from everyone | Yes, your own server ran it | Competition with secrets, such as cards or who is behind a wall |

## Check what players ask for

A cheater can send any [command](../simulated-code/commands.md), with any values, as often as they like. So a command should say **what the player wants**, never what they got:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Wallet : SimulatedIdentity
{
    public int gold = 40;
    public int potions;

    // Don't: a cheater sends AddGold(1000000)
    [Command, WithOwnership]
    public void AddGold(int amount)
    {
        gold += amount;
    }

    // Do: the player asks, and the match decides
    [Command, WithOwnership]
    public void BuyPotion()
    {
        if (gold < 30) return;
        gold -= 30;
        potions++;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="wallet.gd" %}
```gdscript
class_name Wallet
extends SimulatedIdentity

var gold := 40
var potions := 0


# Don't: a cheater sends add_gold with 1000000
#@command @with_ownership
func add_gold(amount: int) -> void:
	gold += amount


# Do: the player asks, and the match decides
#@command @with_ownership
func buy_potion() -> void:
	if gold < 30:
		return
	gold -= 30
	potions += 1
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Wallet.cs" %}
```csharp
public partial class Wallet : SimulatedIdentity
{
    public int Gold = 40;
    public int Potions;

    // Don't: a cheater sends AddGold(1000000)
    [Command, WithOwnership]
    public void AddGold(int amount)
    {
        Gold += amount;
    }

    // Do: the player asks, and the match decides
    [Command, WithOwnership]
    public void BuyPotion()
    {
        if (Gold < 30) return;
        Gold -= 30;
        Potions++;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="wallet.ts" %}
```ts
import {
    command, Simulated, withOwnership, type i32,
} from "@purrnet/cheetah";

export class Wallet extends Simulated {
    gold: i32 = 40;
    potions: i32 = 0;

    // Don't: a cheater sends addGold(1000000)
    @command @withOwnership addGold(amount: i32) {
        this.gold += amount;
    }

    // Do: the player asks, and the match decides
    @command @withOwnership buyPotion() {
        if (this.gold < 30) return;
        this.gold -= 30;
        this.potions += 1;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Wallet.h" %}
```cpp
UCLASS()
class AWallet : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Gold = 40;
	UPROPERTY() int32 Potions = 0;

	// Don't: a cheater sends AddGold with 1000000
	COMMAND(WithOwnership) void AddGold(int32 Amount)
	{
		Gold += Amount;
	}

	// Do: the player asks, and the match decides
	COMMAND(WithOwnership) void BuyPotion()
	{
		if (Gold < 30) return;
		Gold -= 30;
		Potions++;
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

A cheater can send the second one a thousand times and still never gets a potion they can't pay for.

Check these in simulated code, not in the button:

* **The rules of the action:** the price, the cooldown, the distance, whose turn it is.
* **[Input you fill in yourself](../world/input/your-own-input.md):** limit each value before you use it. A cheater can send any number.
* **[Shots at what a player saw](../world/physics/hitting-what-a-player-saw.md):** keep **Max Rewind** short. A cheater can claim to see as far back as you allow.

## Keep secrets off their machine

A cheater can read everything their machine has, even what you never draw, such as an enemy behind a wall. The only safe secret is one their machine never receives. [Hide information from players](hiding-state.md) shows how, with a dedicated server or a host.

The next random number is a secret too. Every machine rolls [the same ones](../simulated-code/random.md), so a cheater can know a roll before it happens. If that matters, [roll where players can't see it](hiding-state/keep-it-secret.md#roll-where-players-cant-see-it).

## Don't ask the player who won

Before you give out a rank or a reward, get the result from somewhere a player can't touch:

* **In a Consensus room,** ask purrnet.dev to [check the match](check-match.md). It plays the whole match again on its own servers and tells your server who really won.
* **On a dedicated server,** your server ran the match, so it already knows.

To know which account won, [choose who plays](ranked-matches.md) in a Consensus room, or [check each player's account](who-may-join.md#check-a-steam-account) on a dedicated server.

Keep ranks, coins and unlocks on your server too. A player can edit anything [saved on their device](../simulated-code/saved-data.md).

## What Cheetah can't stop

A program that aims or plays for someone sends the same input as a very good player. No rule is broken, so checking the match doesn't catch it either.

Cheetah is not an anti-cheat program, and doesn't look at what else runs on a player's computer. If your game needs that, use one as well.

## Next

* [Hide information from players](hiding-state.md): keep one player's cards off the other machines.
* [Check a finished match](check-match.md): find out who won without trusting a player's machine.
* [Ranked matches](ranked-matches.md): your server decides who plays.
