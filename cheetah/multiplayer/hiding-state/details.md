---
description: Share cards with everyone at a table, react when an object appears, hide players behind walls, and read hidden parts in a HUD.
---

# More about hiding

[Hide information from players](../hiding-state.md) shows how to hide a part or a whole object. This page has what comes next.

## Show cards to a whole table

Keep a list of who is seated, and give the group an audience made from it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Table : SimulatedIdentity
{
    public List<PlayerID> seated = new List<PlayerID>();
    public VisibilityGroup cards;

    [On<Events.Spawned>]
    void Open() => cards = Visibility.CreateGroup(Audience.None);

    [Command]
    public void SitDown([Sender] PlayerID sender = default)
    {
        if (seated.Contains(sender)) return;
        seated.Add(sender);
        Visibility.Set(cards, Audience.From(seated));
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
var cards: VisibilityGroup


#@on(spawned)
func _open() -> void:
	cards = Visibility.create_group(Audience.none)


#@command @sender
func sit_down(sender: int) -> void:
	if seated.has(sender):
		return
	seated.append(sender)
	Visibility.update_group(cards, Audience.from(seated))
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Table.cs" %}
```csharp
public partial class Table : SimulatedIdentity
{
    public List<PlayerID> Seated = new List<PlayerID>();
    public VisibilityGroup Cards;

    [On<Events.Spawned>]
    void Open() => Cards = Visibility.CreateGroup(Audience.None);

    [Command]
    public void SitDown([Sender] PlayerID sender = default)
    {
        if (Seated.Contains(sender)) return;
        Seated.Add(sender);
        Visibility.Set(Cards, Audience.From(Seated));
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="table.ts" %}
```ts
import {
    Audience, command, Events, on, Simulated, Visibility,
    VisibilityGroup, type PlayerID, type Sender,
} from "@purrnet/cheetah";

export class Table extends Simulated {
    seated: PlayerID[] = [];
    cards = VisibilityGroup.none;

    @on(Events.Spawned) open() {
        this.cards = Visibility.createGroup(Audience.none);
    }

    @command sitDown(sender: Sender) {
        if (this.seated.includes(sender)) return;
        this.seated.push(sender);
        Visibility.set(this.cards, Audience.from(this.seated));
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="Table.h" %}
```cpp
UCLASS()
class ATable : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() TArray<FPlayerID> Seated;
	UPROPERTY() FVisibilityGroup Cards;

	ON(Spawned) void Open()
	{
		Cards = Visibility::CreateGroup(FAudience::None());
	}

	COMMAND(WithSender) void SitDown(FPlayerID Sender)
	{
		if (Seated.Contains(Sender)) return;
		Seated.Add(Sender);
		Visibility::Set(Cards, FAudience::From(Seated));
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

You can also keep an audience in a field and change it with "add" and "remove". Give it to the group again after each change, as a group keeps its own copy.

## React when an object appears

An object gets an event when this machine starts or stops seeing it. Use it for a sound or an effect:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class VaultClue : SimulatedIdentity
{
    public int code;
    public AudioSource found;

    [On<Events.Shown>, Local] void Appear() => found.Play();
    [On<Events.Hidden>, Local] void Vanish() => found.Stop();
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="vault_clue.gd" %}
```gdscript
class_name VaultClue
extends SimulatedIdentity

var code := 0


#@on(shown) @local
func _appear() -> void:
	($Found as AudioStreamPlayer3D).play()


#@on(hidden) @local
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

    [On<Events.Shown>, Local] void Appear() => Found.Play();
    [On<Events.Hidden>, Local] void Vanish() => Found.Stop();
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

    @on(Events.Shown) @local appear() { found.play(); }
    @on(Events.Hidden) @local vanish() { found.stop(); }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="VaultClue.h" %}
```cpp
UCLASS()
class AVaultClue : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Code = 0;
	UPROPERTY(EditAnywhere) TObjectPtr<USoundBase> Found;

	ON(Shown, Local) UFUNCTION() void Appear()
	{
		UGameplayStatics::PlaySoundAtLocation(
			this, Found, GetActorLocation());
	}
};
```
{% endcode %}

`ON(Hidden, Local)` runs when this machine stops seeing it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot" %}
## Hide players behind walls

Give each hider a group before `add_child`, so nobody outside it ever receives them:

{% code title="hide_arena.gd" %}
```gdscript
class_name HideArena
extends SimulatedIdentity

@export var hider_scene: PackedScene


#@on(Simulated.player_joined)
func _add_hider(player: int, rejoined: bool) -> void:
	if rejoined:
		return      # they still have theirs
	var body := hider_scene.instantiate() as Hider
	body.give_ownership(player)
	body.group = Visibility.create_group(Audience.only(player))
	Visibility.set_group(body, body.group)
	add_child(body)
```
{% endcode %}

Each tick, a hider works out which seekers can see it. `Seeker` is a `SimulatedCharacterBody3D` that its player owns:

{% code title="hider.gd" %}
```gdscript
class_name Hider
extends SimulatedCharacterBody3D

var group: VisibilityGroup


#@simulate
func _sight(_delta: float) -> void:
	var seen_by := Audience.only(owner_id)
	var space := get_world_3d().direct_space_state
	for seeker: Seeker in Simulated.find_all(Seeker):
		var hit := space.intersect_ray(PhysicsRayQueryParameters3D.create(
				seeker.global_position, global_position))
		if not hit.is_empty() and hit.collider == self:
			seen_by.add(seeker.owner_id)
	Visibility.update_group(group, seen_by)
```
{% endcode %}

A seeker's machine has no position of a hider behind a wall, so there is nothing to cheat with.
{% endtab %}

{% tab title="Godot C#" %}
## Hide players behind walls

Give each hider a group in the method that spawns them, so nobody outside it ever receives them:

{% code title="HideArena.cs" %}
```csharp
public partial class HideArena : SimulatedIdentity
{
    [Export] public PackedScene HiderScene;

    [On<Events.PlayerJoined>]
    void AddHider(Events.PlayerJoined e)
    {
        if (e.Rejoined) return;     // they still have theirs
        var body = HiderScene.Instantiate<Hider>();
        body.GiveOwnership(e.Player);
        body.Group = Visibility.CreateGroup(Audience.Only(e.Player));
        AddChild(body);
        body.AddComponent(new Visibility { Group = body.Group });
    }
}
```
{% endcode %}

Each tick, a hider works out which seekers can see it. `Seeker` is a `SimulatedCharacterBody3D` that its player owns:

{% code title="Hider.cs" %}
```csharp
public partial class Hider : SimulatedCharacterBody3D
{
    public VisibilityGroup Group;

    [Simulate]
    void Sight()
    {
        var seenBy = Audience.Only(OwnerId);
        var space = GetWorld3D().DirectSpaceState;
        foreach (var seeker in FindAll<Seeker>())
        {
            var ray = PhysicsRayQueryParameters3D.Create(
                seeker.GlobalPosition, GlobalPosition);
            var hit = space.IntersectRay(ray);
            if (hit.Count > 0 && hit["collider"].As<Node3D>() == this)
                seenBy.Add(seeker.OwnerId);
        }
        Visibility.Set(Group, seenBy);
    }
}
```
{% endcode %}

A seeker's machine has no position of a hider behind a wall, so there is nothing to cheat with.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Unreal" %}
## Hide objects already in the scene
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
1. In a manager's `[On<Events.EarlySpawned>]` method, create the group: `clues = Visibility.CreateGroup(Audience.None);`
2. Give each clue a reference to the manager in the Inspector.
3. In the clue's `[On<Events.Spawned>]` method, call `AddComponent(new Visibility { group = manager.clues });`
{% endtab %}

{% tab title="Unreal" %}
1. In a manager's `ON(EarlySpawned)` method, create the group: `Clues = Visibility::CreateGroup(FAudience::None());`
2. Give each clue a reference to the manager in Details.
3. In the clue's `ON(Spawned)` method, call `Visibility::Set(this, Manager->Clues);`

A machine that may not see such an Actor doesn't draw or tick it.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity" %}
## Read hidden parts in a HUD

In a view on the object itself, write `entity.TryGetComponent(out Hand hand)` too. To list every hand this machine may see:

```csharp
var hands = Match.FindAll<Hand>();
for (int i = 0; i < hands.Count; i++)
    Show(hands.Entity(i), hands[i].card);
```
{% endtab %}

{% tab title="Godot" %}
## Read hidden parts in a HUD

A node can keep a value that its player may no longer see. To show only what this machine has now, connect to `Purr.frame_shown` and read each entry of `packet.entities`:

* `row.components.has("Seat")` says whether the part is there in this frame. Clear the display when it isn't, or when the whole entry is missing.
* `row.components["Seat"]["card"]` is a field's value. Text works too, and an `Array[int]` arrives as a `PackedInt32Array`.
* Other lists and maps only show as handles, which don't tell you if their content changed.
{% endtab %}

{% tab title="Three.js" %}
## Read hidden parts in a HUD

* **Listing entities:** `sim.entities(Seat)` leaves out entities whose `Seat` part is hidden from this page. You still find them by a part that is visible.
* **Reading a hidden part** of an entity you already have gives `undefined`, although TypeScript shows another type: `const card: number | undefined = player.hand.card`. Read it again each frame.
* **First values can show for a moment** when another player's object spawns, until the server's answer arrives. In a HUD for the owner only, check `entity.isOwner` too.
* **To hide that an object exists at all,** such as an empty ballot box, spawn it in the first vote command and hide it with `Visibility.setGroup`.
{% endtab %}
{% endtabs %}

## Remove a rule or a group

{% tabs %}
{% tab title="Unity / Godot C#" %}
`Visibility.DestroyGroup(group)` destroys a group. What still uses it stays hidden.

If you change an object's `Visibility` in your own methods:

* **`TryGetComponent(out Visibility visibility)`** gives you the object's own, so your change counts.
* **`GetComponent<Visibility>()`** gives you a copy. Give it back with `AddComponent(visibility)`.
* **In a method that returns a value,** make the change inside `if (TryGetComponent(out Visibility visibility)) { ... }`. An early `return` before it gives an error (`PCS0511`).
{% endtab %}

{% tab title="Godot" %}
* `Visibility.reset_component(seat, Seat)` removes the script's rule. The node's group still counts.
* `Visibility.destroy_group(group)` destroys a group. What still uses it stays hidden.
* If Godot 4.7.2 crashes on Windows when it closes, set the rule in a separate `SimulatedSystem` script, in a static function with `#@on(Seat.spawned)`.
{% endtab %}

{% tab title="Three.js" %}
* `Visibility.resetComponent(this, Seat)` removes that class's rule. Rules on the entity and the scene still count.
* `Visibility.destroyGroup(group)` destroys a group. What still uses it stays hidden.
{% endtab %}

{% tab title="Unreal" %}
* `Visibility::Reset<UHand>(this)` shows the part again to everyone who sees the Actor.
* `Visibility::Set<UHand>(this, Cards)` gives a part a group instead of an audience.
* `Visibility::DestroyGroup(Cards)` destroys a group. What still uses it stays hidden.
{% endtab %}
{% endtabs %}

## Code that waits

Code that [waits](../../simulated-code/waiting-and-timers.md) runs on the machines of the players who can see its object and the parts it uses. A player who sees the object only later continues with it from there.

## Next

* [Keep a secret safe](keep-it-secret.md): deal, roll and test without a leak.
* [What hiding costs on the network](network-cost.md): what is sent, and how to send less.
