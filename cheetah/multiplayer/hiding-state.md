---
description: Keep cards, clues or an enemy's position off the machines of players who shouldn't have them, so a cheater can't read them.
---

# Hide information from players

A cheater can read anything their machine receives. So a secret, such as another player's cards, must never be sent to them. `Visibility` does that: it keeps an object, or one part of its data, off the machines that shouldn't have it.

It takes two steps:

1. Say who may see, with an `Audience`: everyone, nobody, one player, or a list of players.
2. Give that audience to what you hide: one part of an object, or a group of whole objects.

{% hint style="warning" %}
**The host sees everything.** If no player should have the whole match, use a [dedicated server](where-a-match-is-played/dedicated-servers.md). Hiding needs a host or a dedicated server, so it doesn't work in a [Consensus](consensus.md) room, the default kind of relay room.
{% endhint %}

## One part of an object

Here a spy carries a vault code. Everyone sees the spy, but only its *owner*, the player whose input moves it, receives the code:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct SecretIntel : IComponent
{
    public int vaultCode;
}

public class SpyAgent : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Begin()
    {
        AddComponent(new SecretIntel { vaultCode = 7331 });
        var vis = new Visibility();
        vis.Set<SecretIntel>(Audience.Only(owner));      // only the owner receives the intel
        AddComponent(vis);
    }
}
```
{% endtab %}

{% tab title="Godot" %}
The spy's data is its script's own fields:

{% code title="spy_agent.gd" %}
```gdscript
class_name SpyAgent
extends SimulatedIdentity

var vault_code := 7331
```
{% endcode %}

A small system hides it as each spy spawns. Save it in its own script. You don't need to attach it to a node.

{% code title="spy_visibility.gd" %}
```gdscript
class_name SpyVisibility
extends SimulatedSystem


static func _ready() -> void:
	Simulated.on(func(a: SpyAgent): return a.spawned, _hide)


static func _hide(agent: SpyAgent) -> void:
	Visibility.set_component(agent, SpyAgent, Audience.only(agent.owner_id))
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="SpyAgent.cs" %}
```csharp
public struct SecretIntel : IComponent
{
    public int VaultCode;
}

public partial class SpyAgent : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Begin()
    {
        AddComponent(new SecretIntel { VaultCode = 7331 });
        var vis = new Visibility();
        vis.Set<SecretIntel>(Audience.Only(OwnerId));    // only the owner receives the intel
        AddComponent(vis);
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="spy.ts" %}
```ts
import { Audience, Events, on, Simulated, Visibility, type i32 } from "@purrnet/cheetah";

export class SpyAgent extends Simulated {
    vaultCode: i32 = 7331;

    @on(Events.Spawned)
    begin() {
        Visibility.setComponent(this, SpyAgent, Audience.only(this.owner));   // only the owner receives this class's data
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
```cpp
UCLASS()
class USecretIntel : public USimulatedComponent
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 VaultCode = 0;
};

UCLASS()
class ASpyAgent : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TObjectPtr<USecretIntel> Intel;

	ASpyAgent()
	{
		Intel = CreateDefaultSubobject<USecretIntel>(TEXT("Intel"));
	}

	ON(Spawned) void Begin()
	{
		Visibility::Set<USecretIntel>(this, FAudience::Only(OwnerId));   // only the owner receives the intel
		Intel->VaultCode = 7331;
	}
};
```
{% endtab %}
{% endtabs %}

These are the audiences you can use:

{% tabs %}
{% tab title="Unity / Godot C#" %}
* `Audience.All`: everyone.
* `Audience.None`: nobody.
* `Audience.Only(player)`: one player.
* `Audience.From(players)`: a list of players.

`Add`, `Remove` and `Contains` change and read an audience you made.
{% endtab %}

{% tab title="Godot / Three.js" %}
* `Audience.all`: everyone.
* `Audience.none`: nobody.
* `Audience.only(player)`: one player.
* `Audience.from(players)`: a list of players.

`add`, `remove` and `contains` change and read an audience you made.
{% endtab %}
{% tab title="Unreal" %}
| Audience | Who sees it |
|---|---|
| `FAudience::All()` | Everyone |
| `FAudience::None()` | Nobody |
| `FAudience::Only(Player)` | One player |
| `FAudience::From(Players)` | A list of players |

`Add`, `Remove` and `Contains` change and read an audience you made. `Visibility::Reset<USecretIntel>(this)` shows the part again to whoever sees the Actor.

In a Blueprint, use **Match Set Component Visibility** and **Audience Only**.
{% endtab %}
{% endtabs %}

**Making a part visible reveals every field in it.** If you publish a score, keep the card that earned it in a separate, private component.

{% tabs %}
{% tab title="Three.js" %}
Call `Visibility.setComponent` once for each class you want to hide on the same entity. Each class keeps its own rule, even when two classes share a group.
{% endtab %}
{% endtabs %}

## Show a hidden part on screen

A hidden part can be there one frame and gone the next. So your HUD checks for it every frame, and clears the display when it's missing. Zero can be a real value, so test whether the part exists, not whether it is zero.

{% tabs %}
{% tab title="Unity" %}
In plain C# or a `[View]`, ask the **entity** for the component. Here `null` means hidden or absent:

```csharp
public class IntelHud : MonoBehaviour
{
    public SpyAgent agent;

    public int? VaultCode()
    {
        if (agent != null && agent.entity.TryGetComponent(out SecretIntel intel))
            return intel.vaultCode;
        return null;
    }
}
```

In a `[View]` on `SpyAgent`, write `entity.TryGetComponent(out SecretIntel intel)`. Keep the `entity.`: without it, plain code calls Unity's own `TryGetComponent`, which throws for a struct (PCS0611). In simulated code, the shorter form works.

**To list every visible row,** use `var rows = Match.FindAll<SecretIntel>();`. Loop with `for (int i = 0; i < rows.Count; i++)`, and match `rows.Entity(i)` to `agent.entity` before reading `rows[i].vaultCode`.
{% endtab %}

{% tab title="Godot" %}
Connect to `Purr.frame_shown` and check each entry in `packet.entities`. Clear the display when its component, or the whole entity, is absent.

For example, an auction lot has a public price and a hidden cost, in separate components:

* `row.components.has("AskPrice")` tells you whether to show the price this frame. `row.components["AskPrice"]["coins"]` is its value.
* `row.components.has("BaseCost")` tells you the same for the cost. Check it separately.

Text and lists come from the same row:

* A `String` field named `note`: `row.components["AskPrice"]["note"]` gives its current text.
* An `Array[int]` field named `readers`: `row.components["AskPrice"]["readers"]` gives a `PackedInt32Array` of the current elements, including any trailing zeros. An empty array still belongs to a visible component.
* Other list types and maps show up as raw handles. Comparing those handles can't tell you whether the contents changed.

**Don't read the scene node for this.** `Simulated.find_all(AskPrice)` can still find the node while the price is hidden. The node can hold its initial value, or the last price the player saw. Taking access away stops future updates. It can't erase what was already delivered.
{% endtab %}

{% tab title="Godot C#" %}
In Godot, `Entity.TryGetComponent` can't read match components from plain C# or an ordinary `[View]`. Do the lookup in a `[View, Native]` method, and let the HUD read the resulting local field.

This example goes inside `Player`, and reads a hand of cards:

```csharp
[Local] public int ShownCard;

[View, Native]
static void ReadHands()
{
    foreach (var player in FindAll<Player>())
    {
        player.ShownCard = -1;
        if (!player.TryGetComponent(out Hand hand)) continue;
        if (hand.ForRole == player.Role) player.ShownCard = hand.Slot0;
    }
}
```

It clears the old card even when the new hand is missing. The HUD reads `ShownCard` on the local player's node, and hides the card for `-1`.

A player who hosts has every hand, so select the local player's node before drawing. Check what a guest can read on the guest itself.

You can also put each hand's display fields on a node restricted to its recipient. Plain C# and `[View]` can read those nodes.
{% endtab %}

{% tab title="Three.js" %}
When a part is hidden but its entity is visible, its simulated fields read `undefined`. TypeScript still shows their declared types, so test for it yourself. For a dossier on a visible entity:

1. Read `const code: number | undefined = entity.dossier.code` each frame.
2. Test `code !== undefined` before you display it, and clear the display when it disappears.

A player hosting the match sees the full state.

**Listing entities.** Suppose both the `Slip` and `Wallet` parts of a `BidSlip` are hidden. A guest still finds the entity with `sim.entities(BidSlip)`, but `sim.entities(Slip)` and `sim.entities(Wallet)` don't list it. To hide the whole object, its model included, use `Visibility.setGroup` on the entity.

**Initial values can show briefly.** When another player joins, your browser can [predict the spawn](#predicting-without-a-secret) and read the part's initial values for a moment, even if its spawn handler calls `Visibility.setComponent`. Once the server's state arrives, the hidden fields read `undefined`.

* For a HUD only the owner should see, check `entity.isOwner` as well.
* If a score can become public, wait for the game's publication flag before showing another player's score.
* If even an empty object should stay off other screens, such as a ballot box, create it in the first accepted vote command. Hide the whole entity with `Visibility.setGroup` and `Audience.none`, and keep the public tally on a separate entity.
{% endtab %}
{% tab title="Unreal" %}
```cpp
void AIntelHud::DrawHUD()
{
	if (const USecretIntel* Intel = Agent ? Agent->TryGetComponent<USecretIntel>() : nullptr)
	{
		DrawText(FString::FromInt(Intel->VaultCode), FLinearColor::White, 20, 20);
	}
}
```

`TryGetComponent` gives null while the part is hidden. `FindComponentByClass` finds it either way, so don't use that. In a Blueprint, the node is **Try Get Component**.

The player who hosts has every part. If the host shouldn't see it on screen either, ask `Agent->IsOwner()` too.
{% endtab %}
{% endtabs %}

## Hide whole objects with a group

A *group* hides whole objects from everyone outside it. Many objects can share one group. When you change who is in the group, it changes for all of them at once.

Here a vault spawns a clue that nobody sees. A command reveals it to the player who unlocks the vault:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class Vault : SimulatedIdentity
{
    public VisibilityGroup clues;

    [On<Events.Spawned>]
    void Begin()
    {
        clues = Visibility.CreateGroup(Audience.None);            // nobody sees the clues yet
        Spawn(new VaultClue { code = 7331 }, new Visibility { group = clues });
    }

    [Command]
    public void Unlock([Sender] PlayerID sender = default) => Visibility.Set(clues, Audience.Only(sender));

    [Command]
    public void Lock([Sender] PlayerID sender = default) => Visibility.Set(clues, Audience.None);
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


func _ready() -> void:
	Simulated.on(spawned, _begin)
	Simulated.command(unlock).with_sender()
	Simulated.command(lock).with_sender()


func _begin() -> void:
	clues = Visibility.create_group(Audience.none)   # nobody sees the clues yet
	var clue := clue_scene.instantiate() as VaultClue
	clue.code = 7331
	Visibility.set_group(clue, clues)               # before add_child
	add_child(clue)


func unlock(sender: int) -> void:
	Visibility.update_group(clues, Audience.only(sender))


func lock(_sender: int) -> void:
	Visibility.update_group(clues, Audience.none)
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Vault.cs" %}
```csharp
public partial class Vault : SimulatedIdentity
{
    [Export] public PackedScene ClueScene;                        // a scene with a VaultClue on its root
    public VisibilityGroup Clues;

    [On<Events.Spawned>]
    void Begin()
    {
        Clues = Visibility.CreateGroup(Audience.None);            // nobody sees the clues yet
        var clue = ClueScene.Instantiate<VaultClue>();
        clue.Code = 7331;
        AddChild(clue);
        clue.AddComponent(new Visibility { Group = Clues });
    }

    [Command]
    public void Unlock([Sender] PlayerID sender = default) => Visibility.Set(Clues, Audience.Only(sender));

    [Command]
    public void Lock([Sender] PlayerID sender = default) => Visibility.Set(Clues, Audience.None);
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="vault.ts" %}
```ts
import { Audience, command, Events, on, Simulated, Visibility, VisibilityGroup, type Sender } from "@purrnet/cheetah";
import { VaultClue } from "./clue.js";

export class Vault extends Simulated {
    clues = VisibilityGroup.none;

    @on(Events.Spawned)
    begin() {
        this.clues = Visibility.createGroup(Audience.none);     // nobody sees the clues yet
        const clue = VaultClue.spawn({ code: 7331 });
        Visibility.setGroup(clue, this.clues);
    }

    @command unlock(sender: Sender) { Visibility.set(this.clues, Audience.only(sender)); }
    @command lock(_sender: Sender) { Visibility.set(this.clues, Audience.none); }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
```cpp
UCLASS()
class AVault : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() FVisibilityGroup Clues;

	ON(Spawned) void Begin()
	{
		Clues = Visibility::CreateGroup(FAudience::None());            // nobody sees the clues yet
		AVaultClue* Clue = Match::Spawn<AVaultClue>(GetActorLocation());
		Clue->Code = 7331;
		Visibility::Set(Clue, Clues);
	}

	COMMAND(WithSender) void Unlock(FPlayerID Sender) { Visibility::Set(Clues, FAudience::Only(Sender)); }

	COMMAND(WithSender) void Lock(FPlayerID Sender) { Visibility::Set(Clues, FAudience::None()); }
};
```
{% endtab %}
{% endtabs %}

Each clue hears when this machine starts or stops receiving it. The handler runs only on this machine, so use it for a sound or an effect:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class VaultClue : SimulatedIdentity
{
    public int code;
    public AudioSource found;

    [On<Events.Shown>, Local] void Appear() => found.Play();    // this machine starts receiving it
    [On<Events.Hidden>, Local] void Vanish() => found.Stop();   // ...and stops
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="vault_clue.gd" %}
```gdscript
class_name VaultClue
extends SimulatedIdentity

var code := 0


func _ready() -> void:
	Simulated.local(shown, _appear)                 # this machine starts receiving it
	Simulated.local(hidden, _vanish)                # ...and stops


func _appear() -> void:
	($Found as AudioStreamPlayer3D).play()


func _vanish() -> void:
	($Found as AudioStreamPlayer3D).stop()
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="VaultClue.cs" %}
```csharp
public partial class VaultClue : SimulatedIdentity
{
    public int Code;
    [Export] public AudioStreamPlayer3D Found;

    [On<Events.Shown>, Local] void Appear() => Found.Play();    // this machine starts receiving it
    [On<Events.Hidden>, Local] void Vanish() => Found.Stop();   // ...and stops
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="clue.ts" %}
```ts
import { Events, local, on, Simulated, type i32 } from "@purrnet/cheetah";
import { found } from "./sounds.js";

export class VaultClue extends Simulated {
    code: i32 = 0;

    @on(Events.Shown) @local appear() { found.play(); }        // this machine starts receiving it
    @on(Events.Hidden) @local vanish() { found.stop(); }       // ...and stops
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
```cpp
UCLASS()
class AVaultClue : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Code = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Found;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Lost;

	ON(Shown, Local) UFUNCTION() void Appear() { UGameplayStatics::PlaySoundAtLocation(this, Found, GetActorLocation()); }   // this machine starts receiving it
	ON(Hidden, Local) UFUNCTION() void Vanish() { UGameplayStatics::PlaySoundAtLocation(this, Lost, GetActorLocation()); }   // ...and stops
};
```
{% endtab %}
{% endtabs %}

* A part of an object can use a group too, in place of an `Audience`.
* Destroying a group leaves whatever still uses it hidden. It is never shown to everyone as a result.

{% tabs %}
{% tab title="Unity / Godot C#" %}
`Visibility.DestroyGroup(group)` destroys a group.
{% endtab %}

{% tab title="Godot" %}
`Visibility.destroy_group(group)` destroys a group.
{% endtab %}

{% tab title="Three.js" %}
`Visibility.destroyGroup(group)` destroys a group.
{% endtab %}
{% tab title="Unreal" %}
* Destroy a group with `Visibility::DestroyGroup(Group)`.
* Give a part a group with `Visibility::Set<USecretIntel>(this, Clues)`.

**For Actors already in the level:**

1. A manager creates the group in `ON(EarlySpawned)`: `Clues = Visibility::CreateGroup(FAudience::None());`
2. Give each clue a reference to the manager in Details.
3. In the clue's `ON(Spawned)`, call `Visibility::Set(this, Manager->Clues);`

An Actor of the level that this machine may not see isn't drawn or ticked. It comes back in its place when it's shown.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
**For clues already in the scene,** have a manager create the group:

1. In the manager's `[On<Events.EarlySpawned>]` method, write `clues = Visibility.CreateGroup(Audience.None);`.
2. Give each clue a reference to the manager in the Inspector.
3. In the clue's `[On<Events.Spawned>]` method, call `AddComponent(new Visibility { group = manager.clues });`.

The manager can then reveal them together with `Visibility.Set`, as for spawned clues.
{% endtab %}
{% endtabs %}

## Change who sees something

Change it at any time from *simulated* code, the code that is part of the match: a command, an event or a tick. Here the owner of a dossier shares its intel with everyone:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Dossier : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Begin()
    {
        AddComponent(new SecretIntel { vaultCode = 1234 });
        var vis = new Visibility();
        vis.Set<SecretIntel>(Audience.Only(owner));               // only its owner receives it
        AddComponent(vis);
    }

    [Command, WithOwnership]
    public void Share()
    {
        if (!TryGetComponent(out Visibility vis)) return;
        vis.Set<SecretIntel>(Audience.All);                       // everyone receives the intel from now on
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="dossier.gd" %}
```gdscript
class_name Dossier
extends SimulatedIdentity

var code := 1234


func _ready() -> void:
	Simulated.on(spawned, _begin)
	Simulated.command(share).with_ownership()


func _begin() -> void:
	Visibility.set_component(self, Dossier, Audience.only(owner_id))


func share() -> void:
	Visibility.set_component(self, Dossier, Audience.all)   # everyone receives it from now on
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Dossier.cs" %}
```csharp
public partial class Dossier : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Begin()
    {
        AddComponent(new SecretIntel { VaultCode = 1234 });
        var vis = new Visibility();
        vis.Set<SecretIntel>(Audience.Only(OwnerId));             // only its owner receives it
        AddComponent(vis);
    }

    [Command, WithOwnership]
    public void Share()
    {
        if (!TryGetComponent(out Visibility vis)) return;
        vis.Set<SecretIntel>(Audience.All);                       // everyone receives the intel from now on
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="dossier.ts" %}
```ts
import { Audience, command, Events, on, Simulated, Visibility, withOwnership, type i32 } from "@purrnet/cheetah";

export class Dossier extends Simulated {
    code: i32 = 1234;

    @on(Events.Spawned)
    begin() {
        Visibility.setComponent(this, Dossier, Audience.only(this.owner));
    }

    @command @withOwnership
    share() {
        Visibility.setComponent(this, Dossier, Audience.all);   // everyone receives it from now on
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
```cpp
UCLASS()
class ADossier : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TObjectPtr<USecretIntel> Intel;

	ADossier()
	{
		Intel = CreateDefaultSubobject<USecretIntel>(TEXT("Intel"));
	}

	ON(Spawned) void Begin()
	{
		Visibility::Set<USecretIntel>(this, FAudience::None());
		Intel->VaultCode = 1234;
	}

	COMMAND(WithOwnership) void Share()
	{
		Visibility::Set<USecretIntel>(this, FAudience::All());         // everyone receives the intel from now on
	}
};
```
{% endtab %}
{% endtabs %}

The change reaches the players on the next tick.

{% tabs %}
{% tab title="Unity / Godot C#" %}
`TryGetComponent` gives you the object's own `Visibility`, so a change to it is a change in the match. This works for any struct component of the object's own. [Details](#details) has the rules for helpers and copies.
{% endtab %}
{% endtabs %}

## Audiences of several players

As an example, take a card table. Each player secretly chooses one card from their own deck, then reveals it. Only seated players see the table's cards.

Spawn each seat with its player as its owner. The player's UI calls the choice command, then the reveal command when they're ready. The server rejects a second choice.

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct Hand : IComponent
{
    public int Card;
}

public class Seat : SimulatedIdentity
{
    public bool Chosen;

    [Command, WithOwnership]
    public void Choose(int card)
    {
        if (Chosen || card < 1 || card > 52) return;
        Chosen = true;
        AddComponent(new Hand { Card = card });
        var vis = new Visibility();
        vis.Set<Hand>(Audience.Only(owner));           // the player in this seat alone
        AddComponent(vis);
    }

    [Command, WithOwnership]
    public void Reveal()
    {
        if (!TryGetComponent(out Visibility vis)) return;
        vis.Set<Hand>(Audience.All);                   // everyone sees the card
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="seat.gd" %}
```gdscript
class_name Seat
extends SimulatedIdentity

var card := 0


func _ready() -> void:
	Simulated.on(spawned, _hide_card)
	Simulated.command(choose).with_ownership()
	Simulated.command(reveal).with_ownership()


func _hide_card() -> void:
	Visibility.set_component(self, Seat, Audience.only(owner_id))   # the player in this seat alone


func choose(value: int) -> void:
	if card == 0 and value >= 1 and value <= 52:
		card = value


func reveal() -> void:
	if card == 0:
		return
	Visibility.set_component(self, Seat, Audience.all)              # everyone sees the card
```
{% endcode %}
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
        var vis = new Visibility();
        vis.Set<Hand>(Audience.Only(OwnerId));         // the player in this seat alone
        AddComponent(vis);
    }

    [Command, WithOwnership]
    public void Reveal()
    {
        if (!TryGetComponent(out Visibility vis)) return;
        vis.Set<Hand>(Audience.All);                   // everyone sees the card
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="seat.ts" %}
```ts
import { Audience, command, Events, on, Simulated, Visibility, withOwnership, type i32 } from "@purrnet/cheetah";

export class Seat extends Simulated {
    card: i32 = 0;

    @on(Events.Spawned)
    hideCard() {
        Visibility.setComponent(this, Seat, Audience.only(this.owner));   // the player in this seat alone
    }

    @command @withOwnership
    choose(value: i32) {
        if (this.card === 0 && value >= 1 && value <= 52) this.card = value;
    }

    @command @withOwnership
    reveal() {
        if (this.card === 0) return;
        Visibility.setComponent(this, Seat, Audience.all);                // everyone sees the card
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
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

	ASeat()
	{
		Hand = CreateDefaultSubobject<UHand>(TEXT("Hand"));
	}

	ON(Spawned) void Sit()
	{
		Visibility::Set<UHand>(this, FAudience::Only(OwnerId));    // the player in this seat alone
	}

	COMMAND(WithOwnership) void Choose(int32 Card)
	{
		if (bChosen || Card < 1 || Card > 52) return;
		bChosen = true;
		Hand->Card = Card;
	}

	COMMAND(WithOwnership) void Reveal()
	{
		Visibility::Set<UHand>(this, FAudience::All());            // everyone sees the card
	}
};
```
{% endtab %}
{% endtabs %}

The table keeps the turns, and shows its cards to whoever sat down:

{% tabs %}
{% tab title="Unity" %}
```csharp
using System.Collections.Generic;
using PurrNet;

public class Table : SimulatedIdentity
{
    public List<PlayerID> seated = new List<PlayerID>();
    public int turn;                                   // whose turn: an index into seated
    public VisibilityGroup cards;

    [On<Events.Spawned>]
    void Open() => cards = Visibility.CreateGroup(Audience.None);

    [Command]
    public void SitDown([Sender] PlayerID sender = default)
    {
        if (seated.Contains(sender)) return;
        seated.Add(sender);
        Visibility.Set(cards, Audience.From(seated));  // the table's cards, for everyone seated
    }

    [Command]
    public void EndTurn([Sender] PlayerID sender = default)
    {
        if (seated.Count == 0 || seated[turn] != sender) return;   // only the player whose turn it is
        turn = (turn + 1) % seated.Count;
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="table.gd" %}
```gdscript
class_name Table
extends SimulatedIdentity

var seated: Array[int] = []
var turn := 0                                       # whose turn: an index into seated
var cards: VisibilityGroup


func _ready() -> void:
	Simulated.on(spawned, _open)
	Simulated.command(sit_down).with_sender()
	Simulated.command(end_turn).with_sender()


func _open() -> void:
	cards = Visibility.create_group(Audience.none)


func sit_down(sender: int) -> void:
	if seated.has(sender):
		return
	seated.append(sender)
	Visibility.update_group(cards, Audience.from(seated))   # the table's cards, for everyone seated


func end_turn(sender: int) -> void:
	if seated.is_empty() or seated[turn] != sender:
		return                                      # only the player whose turn it is
	turn = (turn + 1) % seated.size()
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Table.cs" %}
```csharp
using System.Collections.Generic;

public partial class Table : SimulatedIdentity
{
    public List<PlayerID> Seated = new List<PlayerID>();
    public int Turn;                                   // whose turn: an index into Seated
    public VisibilityGroup Cards;

    [On<Events.Spawned>]
    void Open() => Cards = Visibility.CreateGroup(Audience.None);

    [Command]
    public void SitDown([Sender] PlayerID sender = default)
    {
        if (Seated.Contains(sender)) return;
        Seated.Add(sender);
        Visibility.Set(Cards, Audience.From(Seated));  // the table's cards, for everyone seated
    }

    [Command]
    public void EndTurn([Sender] PlayerID sender = default)
    {
        if (Seated.Count == 0 || Seated[Turn] != sender) return;   // only the player whose turn it is
        Turn = (Turn + 1) % Seated.Count;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="table.ts" %}
```ts
import { Audience, command, Events, on, Simulated, Visibility, VisibilityGroup, type i32, type PlayerID, type Sender } from "@purrnet/cheetah";

export class Table extends Simulated {
    seated: PlayerID[] = [];
    turn: i32 = 0;                                     // whose turn: an index into seated
    cards = VisibilityGroup.none;

    @on(Events.Spawned)
    open() { this.cards = Visibility.createGroup(Audience.none); }

    @command sitDown(sender: Sender) {
        if (this.seated.includes(sender)) return;
        this.seated.push(sender);
        Visibility.set(this.cards, Audience.from(this.seated));   // the table's cards, for everyone seated
    }

    @command endTurn(sender: Sender) {
        if (this.seated.length === 0 || this.seated[this.turn] !== sender) return;   // only the player whose turn it is
        this.turn = (this.turn + 1) % this.seated.length;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
```cpp
UCLASS()
class ATable : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TArray<FPlayerID> Seated;
	UPROPERTY() int32 Turn = 0;                                     // whose turn: an index into Seated
	UPROPERTY() FVisibilityGroup Cards;

	ON(Spawned) void Open() { Cards = Visibility::CreateGroup(FAudience::None()); }

	COMMAND(WithSender) void SitDown(FPlayerID Sender)
	{
		if (Seated.Contains(Sender)) return;
		Seated.Add(Sender);
		Visibility::Set(Cards, FAudience::From(Seated));            // the table's cards, for everyone seated
	}

	COMMAND(WithSender) void EndTurn(FPlayerID Sender)
	{
		if (Seated.Num() == 0 || Seated[Turn] != Sender) return;    // only the player whose turn it is
		Turn = (Turn + 1) % Seated.Num();
	}
};
```
{% endtab %}
{% endtabs %}

You can also keep one audience and change it, one player at a time:

1. Make it from the list once.
2. When a player stands up, take them out with `Remove`. When one sits down, put them in with `Add`.
3. Hand the audience back to the group after each change. An audience is a value, so nothing changes until you do.

**Why the card stays secret.** In a game that hides information, only the server runs a [command](../simulated-code/commands.md). So guests receive no card value until the reveal, and the sender can't learn more than the audience lets them. The host can always read it.

Keep the choice out of shared inputs and predicted ticks, spawn handlers included. A guest can repeat a deal made from shared [random numbers](../simulated-code/random.md).

{% tabs %}
{% tab title="Godot" %}
## Hide by line of sight

Here nobody receives a hider they can't see. To do that, give a node its group before `add_child`, so nobody outside the group ever receives it. Keep the group in a field of the node, so you can change it later.

Each hider starts out visible to its own player alone:

{% code title="hide_arena.gd" %}
```gdscript
class_name HideArena
extends SimulatedIdentity

@export var hider_scene: PackedScene


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _on_player_joined)


func _on_player_joined(player: int) -> void:
	for theirs: Hider in Simulated.find_all(Hider):
		if theirs.owner_id == player:
			return   # they came back, and still have it

	var body := hider_scene.instantiate() as Hider
	body.give_ownership(player)
	body.group = Visibility.create_group(Audience.only(player))
	Visibility.set_group(body, body.group)
	add_child(body)
```
{% endcode %}

Each tick, a hider works out who can see it: its own player, and every seeker with nothing in between. Only those players receive it. A seeker's machine has no position of a hider behind a wall to cheat with.

{% code title="hider.gd" %}
```gdscript
class_name Hider
extends SimulatedCharacterBody3D

var group: VisibilityGroup


func _ready() -> void:
	Simulated.on(tick, _sight)


func _sight(_delta: float) -> void:
	var seen_by := Audience.only(owner_id)
	var space := get_world_3d().direct_space_state
	for seeker: Seeker in Simulated.find_all(Seeker):
		var hit := space.intersect_ray(PhysicsRayQueryParameters3D.create(seeker.global_position, global_position))
		if not hit.is_empty() and hit.collider == self:
			seen_by.add(seeker.owner_id)
	Visibility.update_group(group, seen_by)
```
{% endcode %}

A seeker is a character of its own:

{% code title="seeker.gd" %}
```gdscript
class_name Seeker
extends SimulatedCharacterBody3D
```
{% endcode %}

When a machine can no longer see the hider, it is hidden there. It comes back when it's seen again. Draw that with `Simulated.local(hidden, ...)` and `Simulated.local(shown, ...)`.
{% endtab %}
{% endtabs %}

## When a player leaves

Remove them from private audiences, or destroy their private objects, when the match receives `PlayerLeft`. Otherwise the next player given that number could receive the previous player's hand.

To give a hand back to a player who reconnects, check their account first. See [When a player number is reused](who-may-join.md#when-a-player-number-is-reused).

## Predicting without a secret

Hiding data doesn't hide what a guest can work out. Guests *predict*: they run simulated code before the server's answer arrives. So a guest can compute anything that follows from public state and shared code.

For example, a join handler deals both players' cards from shared inputs. A guest can run it and create both hands on its own machine, even though the server only sends one. Hiding cards in the HUD can't make that deal private.

Keep private decisions on the server:

* **Make them in a [command](../simulated-code/commands.md).** In a match with visibility, a command runs only on the server.
* **Or use a hidden dealer.** Put the dealer object in a group with no audience **before** guests join, and deal only where the dealer is present.
* **Keep the source of the secret off the guest too.** A shared random sequence can be repeated on any machine.

Also check what public values and code give away:

* **Public values.** A perfect score against a public target can identify the card, even when you never send the card's value.
* **Constants.** Anyone with the game can read a constant. The examples above use fixed codes so you can easily check who receives them. For a private value supplied during play, see [the card table](#audiences-of-several-players).

{% tabs %}
{% tab title="Godot" %}
### Secrets at spawn

A guest can predict `Simulated.player_joined` and the new member's `spawned` handlers. If those handlers call `randi_range`, an observer can get the owner's exact recipe. That is true even after `Visibility.set_component(member, Recipe, Audience.only(member.owner_id))`.

Do this instead:

1. Start the recipe empty, and set its audience in `spawned`.
2. Once the owner sees their member, send an ownership-checked command, as in [the card table](#audiences-of-several-players).
3. In the command, check and set a `drawn` flag. Then emit a signal to the systems that fill the recipe and purse.

Use a private source for values players must never guess from the shared random sequence.

**Test it** with two guests joining close together. Watch `Purr.frame_shown` from the first frame, and check each other member's `row.components`. A predicted row can contain the empty components before the correction removes them, so check for private values even on that first frame. A scene node can keep a predicted value after the component has disappeared from the packet.
{% endtab %}

{% tab title="Godot C#" %}
### Use a hidden dealer

1. During initial setup, add the dealer component on the board and restrict it with `vis.Set<Dealer>(Audience.None)`.
2. In the join handler, update the public roster everywhere.
3. Test for the dealer with `HasComponent<Dealer>()` in simulated code, and skip the deal where it is missing.

**Test it** in a GDScript test. Check the player's entry in `Purr.frame_shown` on every frame, including the first frame after access was taken away. This checks what reaches the view. It doesn't inspect network traffic.
{% endtab %}
{% endtabs %}

### Test for the secret before you read it

A hidden component is absent on a machine that may not see it, so test for it before you read it. A missing reserve price doesn't mean the reserve is zero.

In an auction, for example:

1. Keep the public clock running everywhere.
2. Calculate the sale where the reserve exists.
3. Announce the result with a [verified event](../simulated-code/events.md).

Keep the check close to the work that needs the secret. Suppose only the hacker sees a laser grid. If you skip the whole tick when the grid is missing, you also skip the thief's public movement and timers. Run those independently, let the grid decide whether to raise the alarm, and expose only the intended result.

Every public change that depends on a secret can cost a correction on a machine that doesn't have it.

## Check that a secret is safe

Test with a second machine, because the host has everything. So does the editor's Play when you play alone.

1. Run the same match twice with the same public actions, and change only the secret. For example, swap two private votes from 2 and 5 to 5 and 2: the public total stays 7.
2. On an observer, record which fields are present, their values and the HUD, every frame from join to reveal.
3. Compare the two runs at the same game steps. A predicted ballot with its initial values can appear briefly. Record its fields too, to tell whether they change with the private vote.
4. In a throwaway build, deliberately show the observer one vote. The comparison should now fail before the reveal. This proves that your test reads the field where a leak would happen.

## Limits

* **A player who hosts can see everything.** In a game where one side must not see the other, such as a seeker and hiders, the host shouldn't play on that side. Otherwise, run the match on a dedicated server.
* **No host migration.** No player holds the whole world, so the match can't move to another player [when the host leaves](where-a-match-is-played/when-the-host-leaves.md).
* **Commands run only on the server.** What the match shows a machine, such as its local events and view lambdas, is sent to it from the server, for the objects it may see. A hidden object's events never reach a player who can't see it.

## Details

{% tabs %}
{% tab title="Unity / Godot C#" %}
### Changing `Visibility` in a helper

In a void method, you can return early with a bare `return;`, as `Share` does above.

In a helper that returns a value, put the change inside `if (TryGetComponent(out Visibility vis)) { ... }`, with no other condition and no `else`. A guard such as `if (!TryGetComponent(out Visibility vis)) return false;` leaves a later write outside the block, and gives an error (PCS0511).

`var vis = GetComponent<Visibility>();` gives you a copy, as structs do in C#. Give it back with `AddComponent(vis)` once you have changed it.
{% endtab %}

{% tab title="Godot" %}
### More about component rules

* `Visibility.reset_component(agent, SpyAgent)` clears the script's rule. The node's group, if it has one, still applies.
* You can call `Visibility.set_group(lot, group)` before `add_child(lot)`.
* For single components, call `Visibility.set_component` or `Visibility.reset_component` in the new node's `spawned` handler. It runs before the first update goes to players. For example, an auction lot can hide its weight with `Visibility.set_component(self, Weight, Audience.none)`.
* A separate system can pass the spawned node as the first argument, as `SpyVisibility` does above. Set the rule there, but leave private values unset until the server deals them. See [Secrets at spawn](#secrets-at-spawn).
* `SpyVisibility` keeps the class argument outside `SpyAgent`. This avoids a Godot 4.7.2 shutdown crash on Windows. See [Testing your game](../testing/README.md).
{% endtab %}

{% tab title="Three.js" %}
### Clearing a rule

`Visibility.resetComponent(this, SpyAgent)` clears only that class's rule. The entity's and the scene's restrictions still apply.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
A `ref Visibility` parameter in `[Simulate]` or `[On<T>]` changes it in place. Another object's `Visibility` (`other.TryGetComponent(out Visibility vis)`) is a copy too. Give it back with `other.Add(vis)`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
### Async handlers

A guest can predict an async handler, but the server never sends its pending waits. A correction replaces the guest's prediction, waits included. To keep a countdown visible through corrections and late joins, store its deadline in a field the guest can see.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
### Reading the correction counters
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
The network status counts corrections (see [Following the connection](where-a-match-is-played.md#following-the-connection)):

* **repairs** counts corrections applied to what a player can see. One repair can cover several ticks.
* **Ticks run again** (`againTicks` or `again_ticks`) counts prediction work repeated after corrections or wrong guesses.
* **World resends** counts replacement worlds.
* **resyncs** counts recoveries from a full-world hash mismatch. In a match with hidden state it stays zero, even if a repair fails and the server sends a replacement world.

The first two can grow while the last two stay at zero.

* **If one role repeats far more ticks than another,** look for public work behind a check for a component that role lacks.
* **If a player's machine seems stuck,** check world resends, and whether the verified tick keeps advancing.
* **Many repairs in one second can be normal.** Two corrections close together can start a one-second stream of updates. At 30 Hz, a guest can count about 30 repairs during that second, even while standing still. Each update counts, including those requested before trying to predict the next confirmed tick. The host shares the server's world and receives no such stream.
{% endtab %}

{% tab title="Three.js" %}
The browser's `sim.status` shows the connection state, player number, host role, room, ping and disconnect information. It doesn't expose repair or rollback counters. Check what each guest sees from its first connected frame, after a role change and after reconnecting.
{% endtab %}
{% endtabs %}

### Comparing hashes

Time travel hashes the world held on this machine at the tick it shows.

* **With visibility,** each guest holds only its own view of the world, and the server keeps the private rules. So the host and a guest can have different hashes, even when everyone sees every object. The network checks each guest against the server's view for that player.
* **Turning hiding off at runtime** leaves that per-player view in place.
* **What to compare instead:** compare confirmed public results at the same tick, and check each role's access separately.
* **For a full-world comparison,** build both peers without any use of `Visibility`. Compare the same match and build after both have verified the chosen tick, and check that both show that tick.

## Next

* [Commands](../simulated-code/commands.md): how a player's choice reaches the match.
* [Dedicated servers](where-a-match-is-played/dedicated-servers.md): run the match where no player is the host.
* [Choose who can join](who-may-join.md): check who a player is.
