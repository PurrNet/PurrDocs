---
description: Keep cards, clues or a whole object off the machines of players who shouldn't have them, so a cheater can't read them.
---

# Hide information from players

A cheater can read anything their machine receives. So a secret, such as another player's card, must never be sent to them. `Visibility` keeps an object, or one part of it, off the machines that shouldn't have it.

{% hint style="warning" %}
**The host sees everything.** If no player should have the whole match, use a [dedicated server](where-a-match-is-played/dedicated-servers.md). Hiding needs a host or a server, so it doesn't work in a [Consensus](consensus.md) room.
{% endhint %}

## Hide a card in a hand

Each player picks a card. Only they see it, until they reveal it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Hand : IComponent
{
    public int card;
}

public class Seat : SimulatedIdentity
{
    public bool chosen;

    [Command, WithOwnership]
    public void Choose(int card)
    {
        if (chosen || card < 1 || card > 52) return;
        chosen = true;
        AddComponent(new Hand { card = card });
        var visibility = new Visibility();
        visibility.Set<Hand>(Audience.Only(owner));
        AddComponent(visibility);
    }

    [Command, WithOwnership]
    public void Reveal()
    {
        if (!TryGetComponent(out Visibility visibility)) return;
        visibility.Set<Hand>(Audience.All);
    }
}
```

The card is in a separate component, so everyone still sees the rest of the seat.
{% endtab %}

{% tab title="Godot" %}
{% code title="seat.gd" %}
```gdscript
class_name Seat
extends SimulatedIdentity

var card := 0


#@on(spawned)
func _hide_card() -> void:
	Visibility.set_component(self, Seat, Audience.only(owner_id))


#@command @with_ownership
func choose(value: int) -> void:
	if card == 0 and value >= 1 and value <= 52:
		card = value


#@command @with_ownership
func reveal() -> void:
	if card != 0:
		Visibility.set_component(self, Seat, Audience.all)
```
{% endcode %}

This hides every field of the `Seat` script. Everyone still sees the node itself. Keep public fields in another script.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Seat.cs" %}
```csharp
public struct Hand : IComponent
{
    public int Card;
}

public partial class Seat : SimulatedIdentity
{
    public bool Chosen;

    [Command, WithOwnership]
    public void Choose(int card)
    {
        if (Chosen || card < 1 || card > 52) return;
        Chosen = true;
        AddComponent(new Hand { Card = card });
        var visibility = new Visibility();
        visibility.Set<Hand>(Audience.Only(OwnerId));
        AddComponent(visibility);
    }

    [Command, WithOwnership]
    public void Reveal()
    {
        if (!TryGetComponent(out Visibility visibility)) return;
        visibility.Set<Hand>(Audience.All);
    }
}
```
{% endcode %}

The card is in a separate component, so everyone still sees the rest of the seat.
{% endtab %}

{% tab title="Three.js" %}
{% code title="seat.ts" %}
```ts
import {
    Audience, command, Events, on, Simulated, Visibility,
    withOwnership, type i32,
} from "@purrnet/cheetah";

export class Seat extends Simulated {
    card: i32 = 0;

    @on(Events.Spawned) hideCard() {
        Visibility.setComponent(this, Seat, Audience.only(this.owner));
    }

    @command @withOwnership choose(value: i32) {
        if (this.card === 0 && value >= 1 && value <= 52) this.card = value;
    }

    @command @withOwnership reveal() {
        if (this.card === 0) return;
        Visibility.setComponent(this, Seat, Audience.all);
    }
}
```
{% endcode %}

This hides the `Seat` part of the entity, with every field in it. Its other parts stay visible, so keep public fields in another class.
{% endtab %}

{% tab title="Unreal" %}
{% code title="Seat.h" %}
```cpp
UCLASS()
class UHand : public USimulatedComponent
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Card = 0;
};

UCLASS()
class ASeat : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TObjectPtr<UHand> Hand;
	UPROPERTY() bool bChosen = false;

	ASeat() { Hand = CreateDefaultSubobject<UHand>(TEXT("Hand")); }

	ON(Spawned) void Sit()
	{
		Visibility::Set<UHand>(this, FAudience::Only(OwnerId));
	}

	COMMAND(WithOwnership) void Choose(int32 Card)
	{
		if (bChosen || Card < 1 || Card > 52) return;
		bChosen = true;
		Hand->Card = Card;
	}

	COMMAND(WithOwnership) void Reveal()
	{
		Visibility::Set<UHand>(this, FAudience::All());
	}
};
```
{% endcode %}

The card is in a separate component, so everyone still sees the rest of the seat. In a Blueprint, use **Match Set Component Visibility** and **Audience Only**.
{% endtab %}
{% endtabs %}

The other players don't receive the card, and they don't receive the `Choose` command either.

An `Audience` can be everyone, nobody, one player, or a list of players:

{% tabs %}
{% tab title="Unity / Godot C#" %}
`Audience.All`, `Audience.None`, `Audience.Only(player)`, `Audience.From(players)`
{% endtab %}
{% tab title="Godot / Three.js" %}
`Audience.all`, `Audience.none`, `Audience.only(player)`, `Audience.from(players)`
{% endtab %}
{% tab title="Unreal" %}
`FAudience::All()`, `FAudience::None()`, `FAudience::Only(Player)`, `FAudience::From(Players)`
{% endtab %}
{% endtabs %}

## Show the card on screen

On a machine that may not see it, the card is missing. Check for it every frame, and show something else when it isn't there. A player who hosts has every card, so if their screen shouldn't show them, check who owns the seat too:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class CardLabel : MonoBehaviour
{
    public Seat seat;
    public Text label;

    void Update()
    {
        bool visible = seat.entity.TryGetComponent(out Hand hand);
        label.text = visible ? hand.card.ToString() : "?";
    }
}
```

Keep the `entity.`: without it, you call Unity's own `TryGetComponent`, which throws for a struct (`PCS0611`).
{% endtab %}

{% tab title="Godot" %}
Add this to `seat.gd`:

```gdscript
func _process(_delta: float) -> void:
	($Card as Label3D).text = "?" if card == 0 else str(card)
```

A machine that never received the card still has its first value, 0. If you take a card away from a player again, their node can keep the last value it had. See [Read hidden parts in a HUD](hiding-state/details.md#read-hidden-parts-in-a-hud).
{% endtab %}

{% tab title="Godot C#" %}
Add this to `Seat`:

```csharp
[View]
void ShowHand()
{
    bool visible = TryGetComponent(out Hand hand);
    GetNode<Label3D>("Card").Text = visible ? $"{hand.Card}" : "?";
}
```
{% endtab %}

{% tab title="Three.js" %}
```ts
const mine = sim.entities(Seat).find((seat) => seat.isOwner);
label.textContent = mine?.card ? String(mine.card) : "?";
```

`sim.entities(Seat)` only lists the seats whose card this page may see.
{% endtab %}

{% tab title="Unreal" %}
```cpp
void ACardHud::DrawHUD()
{
	Super::DrawHUD();
	const UHand* Hand = Seat ? Seat->TryGetComponent<UHand>() : nullptr;
	const FString Text = Hand ? FString::FromInt(Hand->Card) : TEXT("?");
	DrawText(Text, FLinearColor::White, 20, 20);
}
```

Use `TryGetComponent`, or **Try Get Component** in a Blueprint. `FindComponentByClass` finds the component even when it's hidden.
{% endtab %}
{% endtabs %}

## Hide whole objects

Put objects in a *group* to hide them entirely. Here nobody sees a vault's clue until a player unlocks the vault:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Vault : SimulatedIdentity
{
    public VisibilityGroup clues;

    [On<Events.Spawned>]
    void Begin()
    {
        clues = Visibility.CreateGroup(Audience.None);
        Spawn(new VaultClue { code = 7331 },
            new Visibility { group = clues });
    }

    [Command]
    public void Unlock([Sender] PlayerID sender = default)
    {
        Visibility.Set(clues, Audience.Only(sender));
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="vault.gd" %}
```gdscript
class_name Vault
extends SimulatedIdentity

@export var clue_scene: PackedScene
var clues: VisibilityGroup


#@on(spawned)
func _begin() -> void:
	clues = Visibility.create_group(Audience.none)
	var clue := clue_scene.instantiate() as VaultClue
	clue.code = 7331
	Visibility.set_group(clue, clues)    # before add_child
	add_child(clue)


#@command @sender
func unlock(sender: int) -> void:
	Visibility.update_group(clues, Audience.only(sender))
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Vault.cs" %}
```csharp
public partial class Vault : SimulatedIdentity
{
    [Export] public PackedScene ClueScene;
    public VisibilityGroup Clues;

    [On<Events.Spawned>]
    void Begin()
    {
        Clues = Visibility.CreateGroup(Audience.None);
        var clue = ClueScene.Instantiate<VaultClue>();
        clue.Code = 7331;
        AddChild(clue);
        clue.AddComponent(new Visibility { Group = Clues });
    }

    [Command]
    public void Unlock([Sender] PlayerID sender = default)
    {
        Visibility.Set(Clues, Audience.Only(sender));
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="vault.ts" %}
```ts
import {
    Audience, command, Events, on, Simulated, Visibility,
    VisibilityGroup, type Sender,
} from "@purrnet/cheetah";
import { VaultClue } from "./clue.js";

export class Vault extends Simulated {
    clues = VisibilityGroup.none;

    @on(Events.Spawned) begin() {
        this.clues = Visibility.createGroup(Audience.none);
        const clue = VaultClue.spawn({ code: 7331 });
        Visibility.setGroup(clue, this.clues);
    }

    @command unlock(sender: Sender) {
        Visibility.set(this.clues, Audience.only(sender));
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="Vault.h" %}
```cpp
#include "VaultClue.h"

UCLASS()
class AVault : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FVisibilityGroup Clues;

	ON(Spawned) void Begin()
	{
		Clues = Visibility::CreateGroup(FAudience::None());
		AVaultClue* Clue = Match::Spawn<AVaultClue>(GetActorLocation());
		Clue->Code = 7331;
		Visibility::Set(Clue, Clues);
	}

	COMMAND(WithSender) void Unlock(FPlayerID Sender)
	{
		Visibility::Set(Clues, FAudience::Only(Sender));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

Many objects can share one group. Change its audience, and it changes for all of them.

## Good to know

* **Players can still work out what follows from public values.** Deal and roll on the server. See [Keep a secret safe](hiding-state/keep-it-secret.md).
* **Test with a second machine.** The host has every secret, and so does the editor when you play alone.
* **When a player leaves, clear their secrets.** Remove them from every audience, or destroy their hidden objects. Otherwise the next player who gets their number could receive their hand.
* **A game that hides something can't use [host migration](where-a-match-is-played/when-the-host-leaves.md),** because no player has the whole match to go on with.

## Next

* [Keep a secret safe](hiding-state/keep-it-secret.md): deal, roll and test without a leak.
* [More about hiding](hiding-state/details.md): card tables, line of sight and HUDs.
* [What hiding costs on the network](hiding-state/network-cost.md): what is sent, and how to send less.
