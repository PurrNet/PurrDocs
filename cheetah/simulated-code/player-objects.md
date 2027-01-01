---
description: Get the object of the player who clicked a button, of any player, or your own.
---

# Get a player's object

A player clicks **Buy**, and the shop has to take the coins from *their* character. Look it up by the player who owns it. You don't need to keep a list.

{% tabs %}
{% tab title="Unity" %}
Use `SimulatedPlayerIdentity` as the base of your player's class, with the class's own name in the brackets:

```csharp
public class Player : SimulatedPlayerIdentity<Player>
{
    public int coins = 100;
}
```

It is a `SimulatedIdentity` with the lookups of this page added.
{% endtab %}
{% tab title="Godot" %}
Any simulated script works. This is the player's:

{% code title="wallet_player.gd" %}
```gdscript
class_name WalletPlayer
extends SimulatedIdentity

var coins := 100
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Any simulated class works. This is the player's:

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
Any simulated class works. This is the player's:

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
Any simulated Actor works. This is the player's:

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

[Spawn one for each player](spawning.md#give-each-player-an-object) when they join.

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

The button calls `shop.Buy(5)`. The match fills in the object of whoever clicked.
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

The button calls `Simulated.send_command(shop.buy, [5])`.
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

The button calls `shop.Buy(5)`. The match fills in the node of whoever clicked.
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

The button calls `shop.buy(5)`.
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

The button calls `Shop->SendCommand<&AShop::Buy>(5)`.
{% endtab %}
{% endtabs %}

## Get any player's, or your own

{% tabs %}
{% tab title="Unity" %}
| To get | Write | Where |
|---|---|---|
| A player's object | `Player.TryGetPlayer(id, out var player)` | Anywhere |
| Everyone's | `Player.allPlayers` | Anywhere |
| Your own | `Player.TryGetLocal(out var player)` | A `[View]`, an `[On<T>, Local]` or a HUD |

This HUD shows your own coins:

```csharp
public class CoinLabel : MonoBehaviour
{
    public TMPro.TMP_Text label;

    void Update()
    {
        if (Player.TryGetLocal(out var me))
            label.text = me.coins.ToString();
    }
}
```

**Does your class already have another base?** Ask `Match` instead. It works for every simulated class, and so does `[Sender]`:

* `Match.TryGetPlayer<Mover>(id, out var mover)`
* `Match.AllPlayers<Mover>()`
* `Match.TryGetLocalPlayer<Mover>(out var mover)`
{% endtab %}
{% tab title="Godot C#" %}
| To get | Write | Where |
|---|---|---|
| A player's node | `Match.TryGetPlayer<Player>(id, out var player)` | Anywhere |
| Everyone's | `Match.AllPlayers<Player>()` | Anywhere |
| Your own | `Match.TryGetLocalPlayer<Player>(out var player)` | A `[View]`, an `[On<T>, Local]` or a HUD |

This HUD shows your own coins:

{% code title="CoinLabel.cs" %}
```csharp
public partial class CoinLabel : Label
{
    public override void _Process(double delta)
    {
        if (Match.TryGetLocalPlayer<Player>(out var me))
            Text = me.Coins.ToString();
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot" %}
{% version range=">0.58.0" %}
| To get | Write | Where |
|---|---|---|
| A player's node | `Simulated.find_player(WalletPlayer, player_id)` | Anywhere |
| Everyone's | `Simulated.all_players(WalletPlayer)` | Anywhere |
| Your own | `Simulated.local_player(WalletPlayer)` | `_process`, a function with `@local` or a HUD |

This HUD shows your own coins:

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
Use the loop from the shop, and compare `owner_id` with the player you want.

A HUD looks for the node with `is_owner`:

{% code title="coin_label.gd" %}
```gdscript
extends Label


func _process(_delta: float) -> void:
	for player: WalletPlayer in Simulated.find_all(WalletPlayer):
		if player.is_owner:
			text = str(player.coins)
```
{% endcode %}
{% endversion %}
{% endtab %}
{% tab title="Three.js" %}
{% version range=">0.58.0" %}
| To get | In simulated code | On the page |
|---|---|---|
| A player's object | `Match.findPlayer(Player, player)` | `sim.findPlayer(Player, player)` |
| Everyone's | `Match.allPlayers(Player)` | `sim.allPlayers(Player)` |
| Your own | | `sim.localPlayer(Player)` |

This HUD shows your own coins, each frame:

```ts
const me = sim.localPlayer(Player);
if (me) label.textContent = String(me.coins);
```
{% endversion %}

{% version range="<=0.58.0" %}
Use the loop from the shop, and compare `owner` with the player you want.

A HUD looks for the object with `isOwner`:

{% code title="hud.ts" %}
```ts
import { Player } from "./player.js";

export function showCoins(label: HTMLElement) {
    for (const player of Player.findAll())
        if (player.isOwner) label.textContent = String(player.coins);
}
```
{% endcode %}
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
{% version range=">0.58.0" %}
| To get | Write | Where |
|---|---|---|
| A player's Actor | `Match::FindPlayer<AWalletPlayer>(Player)` | Anywhere |
| Everyone's | `Match::AllPlayers<AWalletPlayer>()` | Anywhere |
| Your own | `Match::LocalPlayer<AWalletPlayer>()` | `Tick`, a widget and other code of this machine's |

This HUD shows your own coins, in a widget's `NativeTick`:

```cpp
if (const AWalletPlayer* Me = Match::LocalPlayer<AWalletPlayer>())
{
	Label->SetText(FText::AsNumber(Me->Coins));
}
```
{% endversion %}

{% version range="<=0.58.0" %}
Use the loop from the shop, and compare `OwnerId` with the player you want.

A HUD looks for the Actor with `IsOwner()`:

```cpp
int32 MyCoins()
{
	for (AWalletPlayer* Player : Match::FindAll<AWalletPlayer>())
		if (Player->IsOwner()) return Player->Coins;
	return 0;
}
```
{% endversion %}
{% endtab %}
{% endtabs %}

## Good to know

{% tabs %}
{% tab title="Unity" %}
* **A player may have none.** You get `null` or `false` before their object spawns and after it is destroyed.
* **If a player owns several** objects of the class, you get the oldest one. `allPlayers` has one object for each player.
* **It is always the current owner's.** If you give the object to someone else, you get it for them from then on.
* **An object you turned off** is still found.
* **Simulated code can't ask for your own object** (PCS0587), because each machine would get a different one.
{% endtab %}
{% tab title="Godot C#" %}
* **A player may have none.** You get `null` or `false` before their node spawns and after it is destroyed.
* **If a player owns several** nodes of the class, you get the oldest one. `AllPlayers` has one node for each player.
* **It is always the current owner's.** If you give the node to someone else, you get it for them from then on.
* **Simulated code can't ask for your own node** (PCS0587), because each machine would get a different one.
{% endtab %}
{% tab title="Godot" %}
{% version range=">0.58.0" %}
* **A player may have none.** You get `null` before their node spawns and after it is destroyed.
* **If a player owns several** nodes of the class, you get the oldest one. `all_players` has one node for each player.
* **It is always the current owner's.** If you give the node to someone else, you get it for them from then on.
* **Simulated code can't ask for your own node** (PGD0100), because each machine would get a different one.
{% endversion %}

{% version range="<=0.58.0" %}
* **A player may have none** before their node spawns and after it is destroyed.
* **Simulated code can't ask which node is yours,** because each machine would get a different answer.
{% endversion %}
{% endtab %}
{% tab title="Three.js" %}
{% version range=">0.58.0" %}
* **A player may have none.** You get `null` before their object spawns and after it is destroyed.
* **If a player owns several** objects of the class, you get the oldest one. `allPlayers` has one object for each player.
* **It is always the current owner's.** If you give the object to someone else, you get it for them from then on.
* **Your own object** is only on `sim`, for the page. Simulated code can't ask for it, because each machine would get a different one.
{% endversion %}

{% version range="<=0.58.0" %}
* **A player may have none** before their object spawns and after it is destroyed.
* **Simulated code can't ask which object is yours,** because each machine would get a different answer.
{% endversion %}
{% endtab %}
{% tab title="Unreal" %}
{% version range=">0.58.0" %}
* **A player may have none.** You get `nullptr` before their Actor spawns and after it is destroyed.
* **If a player owns several** Actors of the class, you get the oldest one. `AllPlayers` has one Actor for each player.
* **It is always the current owner's.** If you give the Actor to someone else, you get it for them from then on.
* **Simulated code can't ask for your own Actor** (PUE0006), because each machine would get a different one.
{% endversion %}

{% version range="<=0.58.0" %}
* **A player may have none** before their Actor spawns and after it is destroyed.
* **Simulated code can't ask which Actor is yours,** because each machine would get a different answer.
{% endversion %}
{% endtab %}
{% endtabs %}

## Next

* [Commands](commands.md): choose who can send one, and check what they send.
* [Ownership](ownership.md): give an object to a player, or take it back.
