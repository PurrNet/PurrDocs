---
description: Keep an object, or part of one, from being sent to the players who shouldn't have it, so a cheater can't read it.
---

# Hiding state from players

Whatever a player's machine receives, a cheater can read. So in most games, a secret has to stay off that machine
entirely: the cards in someone else's hand, a spy's intel, the enemy team's base. `Visibility` does that. It keeps an
object, or one part of an object's data, from being sent to the players who shouldn't have it. The server leaves the
hidden state out of the data it sends them.

It hides data, not logic. A guest can still work out anything that follows from public state and the simulated code
every machine shares, as [Predicting without a secret](#predicting-without-a-secret) explains.

Hiding works in two steps:

1. Say who may see, with an `Audience`: everyone, nobody, one player, or a list of players.
2. Give that audience to what you hide: one part of an object, or a group of whole objects.

## Before you hide anything

* **Publishing a part reveals all of it.** Making a component visible reveals every field in it. If you publish a
  score, keep the card that earned it in a separate, private component.
* **Check what public values give away.** A perfect score against a public target can identify the card, even when you
  never send the card's value.
* **Constants aren't secret.** The examples below use fixed codes, which make it easy to check who receives a
  component. Anyone with the game can read a constant, though. For a private value supplied during play, see
  [the card table](#audiences-of-several-players).

## One part of an object

Here a spy carries a vault code that only the spy's owner may receive:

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

A small system hides it as each spy spawns. Save `SpyVisibility` in its own script. It runs for each spy when the spy
spawns, and you don't need to attach it to a node.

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

Keeping the class argument outside `SpyAgent` avoids a Godot 4.7.2 shutdown crash on Windows (see
[Testing your game](../testing/README.md)).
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
{% endtabs %}

The object itself is still seen by everyone: only that part is hidden.

{% tabs %}
{% tab title="Unity / Godot C#" %}
An `Audience` is `Audience.All`, `Audience.None`, `Audience.Only(player)` or `Audience.From(players)`. `Add`, `Remove`
and `Contains` change and read one you made.
{% endtab %}

{% tab title="Godot" %}
An audience is `Audience.all`, `Audience.none`, `Audience.only(player)` or `Audience.from(players)`. `add`, `remove`
and `contains` change and read one you made.

`Visibility.reset_component(agent, SpyAgent)` clears the script's rule. The node's group, if it has one, still
applies.

You can call `Visibility.set_group(lot, group)` before `add_child(lot)`. For individual components, call
`Visibility.set_component` or `Visibility.reset_component` in the new node's `spawned` handler, which runs before the
first update goes to players. For example, an auction lot can hide its weight with
`Visibility.set_component(self, Weight, Audience.none)`. A separate system can pass the spawned node as the first
argument, as `SpyVisibility` does above. Set the rule there, but leave private values unset until the server deals
them: see [Secrets at spawn](#secrets-at-spawn).
{% endtab %}

{% tab title="Three.js" %}
An audience is `Audience.all`, `Audience.none`, `Audience.only(player)` or `Audience.from(players)`. `add`, `remove`
and `contains` change and read one you made.

Call `Visibility.setComponent` once for each class you want to hide on the same entity. Each class keeps its own rule,
even when two classes share a group. `Visibility.resetComponent(this, SpyAgent)` clears only that class's rule. The
entity's and the scene's restrictions still apply.
{% endtab %}
{% endtabs %}

When a player leaves (`PlayerLeft`), remove them from private audiences, or destroy their private objects. Otherwise the
next player given that number could receive the previous player's hand. To give a hand back to a player who
reconnects, check their account first, as described in
[When a player number is reused](who-may-join.md#when-a-player-number-is-reused).

### Reading a hidden part on screen

A HUD runs on this machine, outside the match, so it has to cope with a part that is there one frame and gone the next.

{% tabs %}
{% tab title="Unity" %}
In plain C# or a `[View]`, ask the **entity** for a struct component. The component can disappear when access changes,
so clear the display when the lookup fails. Here `null` means hidden or absent, and zero is a valid code.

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

In a `[View]` on `SpyAgent`, write `entity.TryGetComponent(out SecretIntel intel)`. Without `entity.`,
`TryGetComponent` calls Unity's own method in plain code, which throws for a struct (PCS0611). The shorter form works
in simulated code.

To list every visible row, use `var rows = Match.FindAll<SecretIntel>();`. Loop with
`for (int i = 0; i < rows.Count; i++)`, and match `rows.Entity(i)` to `agent.entity` before reading
`rows[i].vaultCode`.
{% endtab %}

{% tab title="Godot" %}
Connect to `Purr.frame_shown` and check each entry in `packet.entities`.

For example, on a public auction lot with separate price and cost components, `row.components.has("AskPrice")` tells
you whether to display `row.components["AskPrice"]["coins"]` this frame. Check `row.components.has("BaseCost")`
separately. Read text from the same row: if `AskPrice` has a `String` field named `note`,
`row.components["AskPrice"]["note"]` gives you its current text. For an `Array[int]` field named `readers`,
`row.components["AskPrice"]["readers"]` gives you a `PackedInt32Array` of the current elements, including any trailing
zeros. An empty array still belongs to a visible component.

Clear the display when its component, or the whole entity, is absent. Other list types and maps still show up as raw
handles in these rows, and comparing those handles can't tell you whether the contents changed.

`Simulated.find_all(AskPrice)` can still find the scene node while the price is hidden. The node can hold its initial
value, or the last price the player saw before losing access. Taking access away stops future updates. It can't erase
what was already delivered.
{% endtab %}

{% tab title="Godot C#" %}
In Godot, `Entity.TryGetComponent` can't read match components from plain C# or an ordinary `[View]`. Read them in a
native view instead, as shown in [Predicting without a secret](#predicting-without-a-secret).
{% endtab %}

{% tab title="Three.js" %}
When a part is hidden but its entity is visible, the page can still reach the part, but its simulated fields read
`undefined`, even though TypeScript shows their declared match types. For a dossier on a visible entity, read
`const code: number | undefined = entity.dossier.code`, and test `code !== undefined` before displaying it. Zero is a
valid code. Read it again each frame, and clear the display when it disappears. A player hosting the match sees the
full state.

A guest can still list a visible entity with `sim.entities(BidSlip)` when both its `Slip` and `Wallet` parts are
hidden. Their fields read as `undefined`, and neither `sim.entities(Slip)` nor `sim.entities(Wallet)` lists it. Use
`Visibility.setGroup` on the entity to hide the whole object, its model included.

That check tells you what exists on this machine. When another player joins, your browser can
[predict the spawn](#predicting-without-a-secret) and briefly read the part's initial values, even if its spawn handler
calls `Visibility.setComponent`. Once the server's state arrives, the hidden fields read as `undefined`. For a HUD only
the owner should see, check `entity.isOwner` as well. If a score can become public, wait for the game's publication
flag before showing another player's score.

If even an empty ballot box should stay off other players' screens, create it in the first accepted vote command, and
hide the whole entity with `Visibility.setGroup` and `Audience.none`. Keep the public tally on a separate entity. This
avoids predicting an empty box when a player joins.
{% endtab %}
{% endtabs %}

## Whole objects, shared by a group

A group hides whole objects from everyone outside it. Many objects can share one group, and changing who is in the
group changes it for all of them at once.

Here a vault spawns a clue that nobody sees, and a command reveals it to the player who unlocks the vault:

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

For clues already in the scene, have a manager create the group in `[On<Events.EarlySpawned>]` with
`clues = Visibility.CreateGroup(Audience.None);`. Give each clue a reference to the manager in the Inspector, and in
the clue's `[On<Events.Spawned>]` method, call `AddComponent(new Visibility { group = manager.clues });`. The manager
can then reveal the existing clues together with `Visibility.Set`, just as for spawned clues.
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
    public VisibilityGroup Clues;

    [On<Events.Spawned>]
    void Begin()
    {
        Clues = Visibility.CreateGroup(Audience.None);            // nobody sees the clues yet
        Spawn(new VaultClue { Code = 7331 }, new Visibility { Group = Clues });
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
{% endtabs %}

Each clue hears when this machine starts or stops receiving it, in a handler that runs on this machine only. That is
the place for a sound or an effect:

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
{% endtabs %}

A part of an object can use a group too, in place of an `Audience`.

Destroying a group leaves whatever still uses it hidden. It is never shown to everyone as a result.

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
{% endtabs %}

## Changing who sees

You can change who may see whenever the match needs to, from any simulated code: a command, an event, a tick. Here the
owner of a dossier shares its intel with everyone:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class Dossier : SimulatedIdentity
{
    [On<Events.Spawned>]
    void Begin()
    {
        AddComponent(new SecretIntel { vaultCode = 1234 });
        AddComponent(new Visibility());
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
        AddComponent(new Visibility());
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
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C#" %}
`TryGetComponent` names the object's own `Visibility`, so a change to it is a change in the match. This works for any
struct component of the object's own.

In a helper that returns a value, put the change inside `if (TryGetComponent(out Visibility vis)) { ... }`, with no
other condition and no `else`. Only a bare `return;` in a void method lets you use the early return shown above. A guard
such as `if (!TryGetComponent(out Visibility vis)) return false;` leaves a later write outside the block (PCS0511).

`var vis = GetComponent<Visibility>();` gives you a copy instead, as structs do in C#. Give it back with
`AddComponent(vis)` once you have changed it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
A `ref Visibility` parameter in `[Simulate]` or `[On<T>]` changes it in place. Another object's
(`other.TryGetComponent(out Visibility vis)`) is a copy too: `other.Add(vis)` gives it back.
{% endtab %}
{% endtabs %}

## Audiences of several players

An audience of some players is made from a list of them. An audience is a value: one you keep grows and shrinks with
`Add` and `Remove`, and after changing it, you hand it back to the group or the part it is for. The change reaches the
players on the next tick.

As an example, take a card table. Each player secretly chooses one card from their own deck, then reveals it, and only
seated players see the table's cards.

Spawn each seat with its player as its owner. Call the choice command from the player's UI, then the reveal command
when they're ready. The server rejects a second choice.

With visibility in use, only the server runs a [command](../simulated-code/commands.md). Other guests receive no card
value until the reveal, though the host can always read it. Keep the choice out of shared inputs and predicted ticks,
spawn handlers included: a guest can repeat a deal made from shared [random numbers](../simulated-code/random.md).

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
{% endtabs %}

The table deals the turns, and shows its cards to whoever sat down:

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
{% endtabs %}

A kept audience does the same one player at a time. Make it from the list once, take a player who stands up out of it
with `Remove`, put one who sits down in with `Add`, and hand the audience back to the group after each change.

A command that changes who sees what runs on the host alone, as every command does in a match that hides state (see
[Good to know](#good-to-know)), so its sender can't learn more than the audience lets them.

{% tabs %}
{% tab title="Godot" %}
## Hidden by line of sight

A node that is being spawned can be given its group before `add_child`, so nobody outside the group ever receives it.
Keep the group in a field of the node, so you can change it later. Here each hider belongs to its own player alone as
it spawns:

{% code title="hide_arena.gd" %}
```gdscript
class_name HideArena
extends SimulatedIdentity

@export var hider_scene: PackedScene


func _ready() -> void:
	Simulated.on(Simulated.player_joined, _on_player_joined)


func _on_player_joined(player: int) -> void:
	var body := hider_scene.instantiate() as Hider
	body.give_ownership(player)
	body.group = Visibility.create_group(Audience.only(player))
	Visibility.set_group(body, body.group)
	add_child(body)
```
{% endcode %}

Each tick, a hider works out who can see it: its own player, and every seeker with nothing in between. Only those
players receive it, so a seeker's machine has no position of a hider behind a wall to cheat with.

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

On a machine that can no longer see it, the hider is hidden, and it comes back when it's seen again. Draw that with
`Simulated.local(hidden, ...)` and `Simulated.local(shown, ...)`.
{% endtab %}
{% endtabs %}

## Predicting without a secret

Hiding data doesn't hide what a guest can compute. A guest can run a join handler before the server's correction
arrives. If that handler deals both players' cards from shared inputs, the guest can create both hands on its own
machine, even though the server only sends one. Filtering the HUD can't make that deal private.

So keep private decisions on the server. In a match with visibility, a [command](../simulated-code/commands.md) runs
only there. Another option is to put the dealer in a group with no audience **before** guests join, and deal only where
the dealer is present. For outcomes players mustn't predict, keep the source of the secret off the guest as well: a
shared random sequence can be reproduced on any machine.

{% tabs %}
{% tab title="Godot" %}
### Secrets at spawn

An existing guest can predict `Simulated.player_joined` and the new member's `spawned` handlers. Even after
`Visibility.set_component(member, Recipe, Audience.only(member.owner_id))`, a call to `randi_range` in those handlers
can give the observer the owner's exact recipe.

Instead, start the recipe empty, and set its audience in `spawned`. Once the owner sees their member, send an
ownership-checked command, as in [the card table](#audiences-of-several-players). Check and set a `drawn` flag before
emitting a signal to the systems that fill the recipe and purse. This keeps the deal out of guest prediction. Use a
private source for values players must never guess from the shared random sequence.

Test with two guests joining close together. Watch `Purr.frame_shown` from the first frame, and check each other
member's `row.components`. A predicted row can contain the empty components before the correction removes them, so
check for private values even on that first frame. A scene node can keep a predicted value after the component has
disappeared from the packet.
{% endtab %}

{% tab title="Godot C#" %}
Test for the dealer with `HasComponent<Dealer>()` in simulated code. On the board, add the dealer component and
restrict it with `vis.Set<Dealer>(Audience.None)` during initial setup. In the join handler, update the public roster
everywhere, then skip the deal where the dealer is missing.

For the HUD, put each hand's display fields on a node restricted to its recipient. Plain C# and `[View]` can read those
nodes.

If the hand is already an `IComponent` struct on a public player, read it in a native view. In Godot,
`Entity.TryGetComponent` can't read match components from plain C# or an ordinary `[View]`, so use `[View, Native]`
for the lookup and let the HUD read the resulting local field. This example goes inside `Player`. It clears the old
card even when the new hand is missing, and the HUD reads `ShownCard` on the local player's node and hides the card
for `-1`:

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

In a GDScript test, also check the player's entry in `Purr.frame_shown` on every frame, including the first frame after
access was taken away. This checks what reaches the view. It doesn't inspect network traffic.

A listen host has every hand, so select the local player's node before drawing. Check what a guest can read on the
guest itself.
{% endtab %}
{% endtabs %}

### Test for the secret before you read it

A hidden component is absent from the match data sent to that client, so test for it before reading it. A missing
reserve price doesn't mean the reserve is zero. In an auction, keep the public clock running everywhere, calculate the
sale where the reserve exists, and announce the result with a [verified event](../simulated-code/events.md).

Keep the presence check close to the work that needs the secret. For example, if only the hacker sees a laser grid,
skipping the whole tick when the grid is missing also skips the thief's public movement and timers. Run those
independently, let the grid decide whether to raise the alarm, and expose only the intended result. Every public change
that depends on a secret can cost a correction on a machine that doesn't have it.

{% tabs %}
{% tab title="Unity / Godot C#" %}
In a match with hidden state, a guest can predict an async handler, but the server never sends its pending waits. A
correction replaces the guest's prediction, waits included. To keep a countdown visible through corrections and late
joins, store its deadline in a field the guest can see.
{% endtab %}
{% endtabs %}

### Reading the correction counters

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
In the network status (see [Following the connection](where-a-match-is-played.md#following-the-connection)):

* **repairs** counts corrections applied to what a player can see. One repair can cover several ticks.
* **Ticks run again** (`againTicks` or `again_ticks`) counts prediction work repeated after corrections or wrong
  guesses.

Both can grow while **world resends** (replacement worlds) and **resyncs** (recovery from a full-world hash mismatch)
stay at zero. If one role repeats far more ticks than another, look for public work behind a check for a component that
role lacks.

Two corrections close together can start a one-second stream of updates. At 30 Hz, a guest can count about 30 repairs
during that second, even while standing still. Each update counts, including those requested before trying to predict
the next confirmed tick. The host shares the server's world and receives no such stream.

In a match with hidden state, `resyncs` stays zero, even if a repair fails and the server sends a replacement world.
Check world resends, and whether the verified tick keeps advancing.
{% endtab %}

{% tab title="Three.js" %}
The browser's `sim.status` shows the connection state, player number, host role, room, ping and disconnect information.
It doesn't expose repair or rollback counters. Check what each guest sees from its first connected frame, after a role
change and after reconnecting.
{% endtab %}
{% endtabs %}

## Comparing hashes

Time travel hashes the world held on this machine at the tick it shows. In a match where every machine holds the whole
world, compare the same match and build after both peers have verified the chosen tick, and check that both actually
show that tick.

With visibility, the server keeps the private rules and each guest holds only its own view of the world. The network
checks that guest against the server's view for that player. So the host and a guest can have different time travel
hashes, even when everyone sees every object. Turning hiding off at runtime leaves that per-player view in place.
Compare confirmed public results at the same tick, and check each role's access separately. For a full-world
comparison, build both peers without any use of `Visibility`.

## Testing a secret

Run the same match twice with the same public actions, changing only the secret. For example, swap two private votes
from 2 and 5 to 5 and 2: the public total stays 7. On an observer, record which fields are present, their values and
the HUD, every frame from join to reveal. Compare the two runs at the same game steps. Check transient frames too: a
predicted ballot with its initial values can appear briefly, so record its fields to tell whether they change with the
private vote.

Then, in a throwaway build, deliberately show the observer one vote. The comparison should now fail before the reveal.
This also checks that your test reads the field where a leak would happen.

## Good to know

* **The host sees everything.** A player who hosts runs the match on their machine, so it has every object, and so does
  the editor's Play when you play alone. Test what is hidden with a second machine, and use a
  [dedicated server](where-a-match-is-played/dedicated-servers.md) where no player should hold the whole match. In a
  game where one side must not see the other (a seeker and hiders), the host shouldn't play on that side, or the match
  should run on a dedicated server, where no player is the host.
* **No host migration.** No player holds the whole world, so a game that hides state can't hand the match to another
  player when the host leaves ([When the host leaves](where-a-match-is-played/when-the-host-leaves.md)).
* **Commands run on the server alone** in a game that hides state. What the match shows a machine (its local events,
  its view lambdas) is sent to it from the server, for the objects it may see. A hidden object's events never reach a
  player who can't see it.
