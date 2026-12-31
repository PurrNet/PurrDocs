---
description: Get the object of the player who clicked a button, of any player, or of this machine's player.
---

# Get a player's object

A player clicks **Buy**, and the shop must take the coins from *their* character. Cheetah finds that object from the player who owns it, so you don't keep a list of who has which.

{% tabs %}
{% tab title="Unity" %}
Give the class that stands for a player the base `SimulatedPlayerIdentity`, with the class's own name in the brackets:

```csharp
public class Player : SimulatedPlayerIdentity<Player>
{
    public int coins = 100;
}
```

It is a `SimulatedIdentity` like any other, plus the lookups on this page.
{% endtab %}
{% tab title="Godot" %}
Any simulated script works. Here is the player's:

{% code title="wallet_player.gd" %}
```gdscript
class_name WalletPlayer
extends SimulatedIdentity

var coins := 100
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Any simulated class works, such as one on `SimulatedCharacterBody3D`. Here is the player's:

{% code title="Player.cs" %}
```csharp
public partial class Player : SimulatedIdentity
{
    public int Coins = 100;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Any simulated class works. Here is the player's:

{% code title="player.ts" %}
```ts
import { Simulated, type i32 } from "@purrnet/cheetah";

export class Player extends Simulated {
    coins: i32 = 100;
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Any simulated Actor works. Here is the player's:

{% code title="WalletPlayer.h" %}
```cpp
UCLASS()
class AWalletPlayer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Coins = 100;
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

Then [give each player one](spawning.md#give-each-player-an-object) when they join.

## Who clicked the button?

{% tabs %}
{% tab title="Unity" %}
Take their object as the command's last parameter, with `[Sender]`:

```csharp
public class Shop : SimulatedIdentity
{
    public int sold;

    [Command]
    public void Buy(int price, [Sender] Player buyer = null)
    {
        if (buyer == null || buyer.coins < price) return;
        buyer.coins -= price;
        sold++;
    }
}
```

The button leaves it out: `shop.Buy(5)`. The match fills in the object of whoever clicked.
{% endtab %}
{% tab title="Godot" %}
{% version range=">0.58.0" %}
Take the sender, and get their node with `Simulated.find_player`:

{% code title="shop.gd" %}
```gdscript
class_name Shop
extends SimulatedIdentity

var sold := 0


#@command @sender
func buy(sender: int, price: int) -> void:
	var buyer: WalletPlayer = Simulated.find_player(WalletPlayer, sender)
	if buyer == null or buyer.coins < price:
		return
	buyer.coins -= price
	sold += 1
```
{% endcode %}
{% endversion %}

{% version range="<=0.58.0" %}
Take the sender, and look for the node they own:

{% code title="shop.gd" %}
```gdscript
class_name Shop
extends SimulatedIdentity

var sold := 0


#@command @sender
func buy(sender: int, price: int) -> void:
	for buyer: WalletPlayer in Simulated.find_all(WalletPlayer):
		if buyer.owner_id != sender:
			continue
		if buyer.coins >= price:
			buyer.coins -= price
			sold += 1
		return
```
{% endcode %}
{% endversion %}

The button sends the price alone: `Simulated.send_command(shop.buy, [5])`.
{% endtab %}
{% tab title="Godot C#" %}
Take their node as the command's last parameter, with `[Sender]`:

{% code title="Shop.cs" %}
```csharp
public partial class Shop : SimulatedIdentity
{
    public int Sold;

    [Command]
    public void Buy(int price, [Sender] Player buyer = null)
    {
        if (buyer == null || buyer.Coins < price) return;
        buyer.Coins -= price;
        Sold++;
    }
}
```
{% endcode %}

The button leaves it out: `shop.Buy(5)`. The match fills in the node of whoever clicked.
{% endtab %}
{% tab title="Three.js" %}
{% version range=">0.58.0" %}
Take the sender, and get their object with `Match.findPlayer`:

{% code title="shop.ts" %}
```ts
import { command, Match, Simulated, type i32, type Sender } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Shop extends Simulated {
    sold: i32 = 0;

    @command buy(price: i32, sender?: Sender) {
        const buyer = Match.findPlayer(Player, sender!);
        if (!buyer || buyer.coins < price) return;
        buyer.coins -= price;
        this.sold += 1;
    }
}
```
{% endcode %}
{% endversion %}

{% version range="<=0.58.0" %}
Take the sender, and look for the object they own:

{% code title="shop.ts" %}
```ts
import { command, Simulated, type i32, type Sender } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Shop extends Simulated {
    sold: i32 = 0;

    @command buy(price: i32, sender?: Sender) {
        for (const buyer of Player.findAll()) {
            if (buyer.owner !== sender) continue;
            if (buyer.coins >= price) {
                buyer.coins -= price;
                this.sold += 1;
            }
            return;
        }
    }
}
```
{% endcode %}
{% endversion %}

The button sends the price alone: `shop.buy(5)`.
{% endtab %}
{% tab title="Unreal" %}
{% version range=">0.58.0" %}
Take the sender, and get their Actor with `Match::FindPlayer`:

{% code title="Shop.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "WalletPlayer.h"
#include "Shop.generated.h"

UCLASS()
class AShop : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Sold = 0;

	COMMAND(WithSender) void Buy(FPlayerID Sender, int32 Price)
	{
		AWalletPlayer* Buyer = Match::FindPlayer<AWalletPlayer>(Sender);
		if (!Buyer || Buyer->Coins < Price) return;
		Buyer->Coins -= Price;
		Sold++;
	}
};
```
{% endcode %}
{% endversion %}

{% version range="<=0.58.0" %}
Take the sender, and look for the Actor they own:

{% code title="Shop.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "WalletPlayer.h"
#include "Shop.generated.h"

UCLASS()
class AShop : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Sold = 0;

	COMMAND(WithSender) void Buy(FPlayerID Sender, int32 Price)
	{
		for (AWalletPlayer* Buyer : Match::FindAll<AWalletPlayer>())
		{
			if (Buyer->OwnerId != Sender) continue;
			if (Buyer->Coins >= Price)
			{
				Buyer->Coins -= Price;
				Sold++;
			}
			return;
		}
	}
};
```
{% endcode %}
{% endversion %}

The button sends the price alone: `Shop->SendCommand<&AShop::Buy>(5)`.
{% endtab %}
{% endtabs %}

## Any player, everyone, or you

{% tabs %}
{% tab title="Unity" %}
| To get | Write | Where |
|---|---|---|
| A player's object | `Player.TryGetPlayer(id, out var player)` | Anywhere |
| Everyone's | `Player.allPlayers` | Anywhere |
| Your own | `Player.TryGetLocal(out var player)` | A `[View]`, an `[On<T>, Local]` or plain C#, such as a HUD |

A HUD that shows your own coins:

```csharp
public class CoinLabel : MonoBehaviour
{
    public TMPro.TMP_Text label;

    void Update()
    {
        if (Player.TryGetLocal(out var me)) label.text = me.coins.ToString();
    }
}
```

**Your class already has another base?** Ask `Match` instead. It works for every simulated class, and so does `[Sender]`:

* `Match.TryGetPlayer<Mover>(id, out var mover)`
* `Match.AllPlayers<Mover>()`
* `Match.TryGetLocalPlayer<Mover>(out var mover)`
{% endtab %}
{% tab title="Godot" %}
{% version range=">0.58.0" %}
| To get | Write | Where |
|---|---|---|
| A player's node | `Simulated.find_player(WalletPlayer, player_id)` | Anywhere |
| Everyone's | `Simulated.all_players(WalletPlayer)` | Anywhere |
| Your own | `Simulated.local_player(WalletPlayer)` | `_process`, a function with `@local` or a HUD |

A HUD that shows your own coins:

{% code title="coin_label.gd" %}
```gdscript
extends Label


func _process(_delta: float) -> void:
	var me: WalletPlayer = Simulated.local_player(WalletPlayer)
	if me != null:
		text = str(me.coins)
```
{% endcode %}
{% endversion %}

{% version range="<=0.58.0" %}
Use the same loop as in the command, and compare the owner with the player you want. For your own object in a HUD, test `is_owner` instead.
{% endversion %}
{% endtab %}
{% tab title="Godot C#" %}
| To get | Write | Where |
|---|---|---|
| A player's node | `Match.TryGetPlayer<Player>(id, out var player)` | Anywhere |
| Everyone's | `Match.AllPlayers<Player>()` | Anywhere |
| Your own | `Match.TryGetLocalPlayer<Player>(out var player)` | A `[View]`, an `[On<T>, Local]` or plain C#, such as a HUD |

A HUD that shows your own coins:

{% code title="CoinLabel.cs" %}
```csharp
public partial class CoinLabel : Label
{
    public override void _Process(double delta)
    {
        if (Match.TryGetLocalPlayer<Player>(out var me)) Text = me.Coins.ToString();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% version range=">0.58.0" %}
| To get | In simulated code | On the page |
|---|---|---|
| A player's object | `Match.findPlayer(Player, player)` | `sim.findPlayer(Player, player)` |
| Everyone's | `Match.allPlayers(Player)` | `sim.allPlayers(Player)` |
| Your own | | `sim.localPlayer(Player)` |

A HUD that shows your own coins, each frame:

```ts
const me = sim.localPlayer(Player);
if (me) label.textContent = String(me.coins);
```
{% endversion %}

{% version range="<=0.58.0" %}
Use the same loop as in the command, and compare the owner with the player you want. For your own object in a HUD, test `isOwner` instead.
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
{% version range=">0.58.0" %}
| To get | Write | Where |
|---|---|---|
| A player's Actor | `Match::FindPlayer<AWalletPlayer>(Player)` | Anywhere |
| Everyone's | `Match::AllPlayers<AWalletPlayer>()` | Anywhere |
| Your own | `Match::LocalPlayer<AWalletPlayer>()` | `Tick`, a widget and other code of this machine's |

A HUD that shows your own coins, in a widget's `NativeTick`:

```cpp
if (const AWalletPlayer* Me = Match::LocalPlayer<AWalletPlayer>())
{
	Label->SetText(FText::AsNumber(Me->Coins));
}
```
{% endversion %}

{% version range="<=0.58.0" %}
Use the same loop as in the command, and compare the owner with the player you want. For your own object in a HUD, test `IsOwner()` instead.
{% endversion %}
{% endtab %}
{% endtabs %}

## Details

{% tabs %}
{% tab title="Unity / Godot C#" %}
* **Nothing to register.** You always get what the player owns now. Give the object to someone else, and it is theirs.
* **Test for none.** You get `null`, or `false`, before a player's object is spawned and after it is destroyed.
* **More than one?** You get the oldest object of that class the player owns, the same one on every machine. `allPlayers` has one for each player, the oldest first.
* **An object that is turned off** is still found.
* **Your own object in simulated code** gives an error (PCS0587), because each machine would answer differently. Use `[Sender]` in a command, or look up a player you know.
{% endtab %}
{% tab title="Godot" %}
* **Nothing to register.** You always get what the player owns now. Give the object to someone else, and it is theirs.

{% version range=">0.58.0" %}
* **Test for none.** You get `null` before a player's object is spawned and after it is destroyed.
* **More than one?** You get the oldest object of that class the player owns, the same one on every machine. `all_players` has one for each player, the oldest first.
* **Your own object in simulated code** gives an error (PGD0100), because each machine would answer differently. Look up the sender of a command, or a player you know.
{% endversion %}
{% endtab %}
{% tab title="Three.js" %}
* **Nothing to register.** You always get what the player owns now. Give the object to someone else, and it is theirs.

{% version range=">0.58.0" %}
* **Test for none.** You get `null` before a player's object is spawned and after it is destroyed.
* **More than one?** You get the oldest object of that class the player owns, the same one on every machine. `allPlayers` has one for each player, the oldest first.
* **Your own object** is only on `sim`, for the page. Simulated code has no such lookup, because each machine would answer differently.
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
* **Nothing to register.** You always get what the player owns now. Give the object to someone else, and it is theirs.

{% version range=">0.58.0" %}
* **Test for none.** You get `nullptr` before a player's object is spawned and after it is destroyed.
* **More than one?** You get the oldest object of that class the player owns, the same one on every machine. `AllPlayers` has one for each player, the oldest first.
* **Your own object in simulated code** gives an error (PUE0006), because each machine would answer differently. Look up the sender of a command, or a player you know.
{% endversion %}
{% endtab %}
{% endtabs %}

## Next

* [Commands](commands.md): choose who may send one, and check what they send.
* [Ownership](ownership.md): give an object to a player, or take it back.
