---
description: Decide which player controls an object, check whether it is yours, and hand it to someone else.
---

# Ownership

The owner of an object is the player who controls it. It decides two things:

* **Whose input the object reads.** An object with no owner reads the host's.
* **Who may send its owner-only [commands](commands.md).**

You usually give an object its owner [when you spawn it](spawning.md#give-each-player-an-object).

## Give, take and check

{% tabs %}
{% tab title="Unity" %}
| To | Write |
|---|---|
| Read the owner | `owner`, a `PlayerID`. It is `default` for nobody |
| Change the owner, in simulated code | `GiveOwnership(player)`, `RemoveOwnership()` |
| Ask "is this mine?", in a `[View]`, an `[On<T>, Local]` or plain C# | `isOwner` |

`PlayerID` needs `using PurrNet;`, with or without Lion.
{% endtab %}
{% tab title="Godot" %}
| To | Write |
|---|---|
| Read the owner | `owner_id`. It is 0 for nobody |
| Change the owner, in simulated code | `give_ownership(player)`, `remove_ownership()` |
| Ask "is this mine?", in a view or `_process` | `is_owner` |
{% endtab %}
{% tab title="Godot C#" %}
| To | Write |
|---|---|
| Read the owner | `OwnerId`, a `PlayerID`. It is `default` for nobody |
| Change the owner, in simulated code | `GiveOwnership(player)`, `RemoveOwnership()` |
| Ask "is this mine?", in a `[View]`, an `[On<T>, Local]` or `_Process` | `IsOwner` |
{% endtab %}
{% tab title="Three.js" %}
| To | Write |
|---|---|
| Read the owner | `owner`, a `PlayerID`. It is `noPlayer` for nobody |
| Change the owner, in simulated code | `giveOwnership(player)`, `removeOwnership()` |
| Ask "is this mine?", on the page or in an `@local` handler | `isOwner` |
{% endtab %}
{% tab title="Unreal" %}
| To | Write |
|---|---|
| Read the owner | `OwnerId`, an `FPlayerID`. It is `FPlayerID()` for nobody |
| Change the owner, in simulated code | `GiveOwnership(Player)`, `RemoveOwnership()` |
| Ask "is this mine?", in `Tick`, a local handler or plain C++ | `IsOwner()` |

`AActor` already has an `Owner` of its own, so Cheetah's is `OwnerId`.
{% endtab %}
{% endtabs %}

To let a player pick something up or hand it back, change the owner in a [command](commands.md).

## Is it mine?

Each machine has its own answer, so ask it only in code that shows things. This puts an arrow over your own racer:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Racer : SimulatedIdentity
{
    // Floats over your own racer
    public GameObject arrow;

    [View]
    void Show() => arrow.SetActive(isOwner);
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="racer.gd" %}
```gdscript
class_name Racer
extends SimulatedIdentity


func _process(_delta: float) -> void:
	# Floats over your own racer
	($Arrow as Node3D).visible = is_owner
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Racer.cs" %}
```csharp
public partial class Racer : SimulatedIdentity
{
    // Floats over your own racer
    [Export] public Node3D Arrow;

    [View]
    void ShowArrow() => Arrow.Visible = IsOwner;
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="racer.ts" %}
```ts
import { Simulated, view } from "@purrnet/cheetah";
import type { Object3D } from "three";

export class Racer extends Simulated {
    @view show(model: Object3D) {
        // Floats over your own racer
        model.getObjectByName("Arrow")!.visible = this.isOwner;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Racer.h" %}
```cpp
UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// Floats over your own racer
	UPROPERTY(VisibleAnywhere) TObjectPtr<USceneComponent> Arrow;

	ARacer()
	{
		Arrow = CreateDefaultSubobject<USceneComponent>(TEXT("Arrow"));
		Arrow->SetupAttachment(RootComponent);
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		Arrow->SetHiddenInGame(!IsOwner(), true);
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

Simulated code runs on every machine and must get the same result. There, compare the owner with a player instead.

## Children get the owner too

Give a player a tank, and its turret is theirs as well. The turret's own code then reads that player's input, with nothing more to write:

{% tabs %}
{% tab title="Unity" %}
```csharp
// Its turret, a child, is now theirs too
tank.GiveOwnership(player);
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
# Its turret, a child, is now theirs too
tank.give_ownership(player)
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
// Its turret, a child, is now theirs too
tank.GiveOwnership(player);
```
{% endtab %}
{% tab title="Three.js" %}
```ts
// Its turret, a child, is now theirs too
tank.giveOwnership(player);
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
// Its turret, an Actor attached to it, is now theirs too
Tank->GiveOwnership(Player);
```
{% endtab %}
{% endtabs %}

* **Want a child to differ?** Give it its own owner after the parent's.
* **Taking the owner away** also takes it from the children, except those that another player owns.
* **A child you add later** keeps the owner it has. When a player picks up a weapon, give them the weapon too.

{% tabs %}
{% tab title="Unity" %}
**Every child its own owner?** Turn this off for the whole game with `[assembly: Settings(propagateOwnership = false)]`.
{% endtab %}
{% tab title="Godot" %}
**Every child its own owner?** Turn off **Project Settings > Cheetah > Propagate Ownership**. It is for the whole game.
{% endtab %}
{% tab title="Godot C#" %}
**Every child its own owner?** Turn this off for the whole game with `[assembly: Settings(propagateOwnership = false)]`, or in **Project Settings > Cheetah** if your game has no such line.
{% endtab %}
{% tab title="Three.js" %}
**Every child its own owner?** Turn this off for the whole game with `purr({ propagateOwnership: false })` in `vite.config.ts`.
{% endtab %}
{% tab title="Unreal" %}
**Every child its own owner?** Turn off **Project Settings > Plugins > PurrNet Cheetah > Propagate Ownership**. It is for the whole game.
{% endtab %}
{% endtabs %}

## Remember a player

Keep a player in a field to compare with later. Here a round remembers the first player who joined as its seeker:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class Round : SimulatedIdentity
{
    // The player who seeks
    public PlayerID seeker;
    public bool hasSeeker;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        if (hasSeeker) return;
        seeker = e.player;
        hasSeeker = true;
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="round.gd" %}
```gdscript
class_name Round
extends SimulatedIdentity

# The player who seeks
var seeker: int
var has_seeker := false


#@on(Simulated.player_joined)
func _on_player_joined(player: int) -> void:
	if not has_seeker:
		seeker = player
		has_seeker = true
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Round.cs" %}
```csharp
public partial class Round : SimulatedIdentity
{
    // The player who seeks
    public PlayerID Seeker;
    public bool HasSeeker;

    [On<Events.PlayerJoined>]
    void Join(Events.PlayerJoined e)
    {
        if (HasSeeker) return;
        Seeker = e.Player;
        HasSeeker = true;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="round.ts" %}
```ts
import { Events, noPlayer, on, Simulated, type PlayerID } from "@purrnet/cheetah";

export class Round extends Simulated {
    // The player who seeks
    static seeker: PlayerID = noPlayer;
    static hasSeeker = false;

    @on(Events.PlayerJoined) static join(e: Events.PlayerJoined) {
        if (Round.hasSeeker) return;
        Round.seeker = e.player;
        Round.hasSeeker = true;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="Round.h" %}
```cpp
UCLASS()
class ARound : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// The player who seeks
	UPROPERTY() FPlayerID Seeker;
	UPROPERTY() bool bHasSeeker = false;

	ON(PlayerJoined) void Join(FPlayerID Player);
};
```
{% endcode %}

{% code title="Round.cpp" %}
```cpp
void ARound::Join(FPlayerID Player)
{
	if (bHasSeeker) return;
	Seeker = Player;
	bHasSeeker = true;
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Details

{% tabs %}
{% tab title="Unity" %}
- `isOwner` in simulated code gives an error (PCS0587). Compare `owner` with a player instead.
- `sender.id`, a player's number, is only for a view or plain C# (PCS0586).
- Cheetah supplies `PlayerID` in a standalone project. When PurrNet Lion is installed, Cheetah uses Lion's own type.
{% endtab %}
{% tab title="Godot" %}
- Compare players with `==` and `!=`. For a seat or a color, keep a field such as `var slot: int`.
- Plain scripts read `owner_id`, and fields that hold a player, as integers that start at 1. **0 means nobody.**
- A field becomes a player field when you assign it a player, even if you declared it as an `int`. For example, assign the player from `player_joined` to `second`.
- Start such a field at 0 (`var second := 0`), and wait for `board.second != 0` in a test. A negative value such as `-1` also means nobody and reads back as 0. A test for `board.second != -1` can then pass before the guest arrives.
- `give_ownership` and `remove_ownership` are queued. In the same handler, `owner_id` can still be the previous owner.
- To give a player two nodes, call `give_ownership` on each with the same player: `explorer.give_ownership(player)` and `compass.give_ownership(player)`.
{% endtab %}
{% tab title="Godot C#" %}
- `IsOwner` in simulated code gives an error (PCS0587). Compare `OwnerId` with a player instead.
- You can keep a player in a field or as a `Dictionary` key. Test for nobody with `== default`.
- `PlayerID.Id`, a player's number, gives an error in simulated code (PCS0586).
- Local code can read `player.Id`: a HUD, a `[View]`, an `[On<T>, Local]` or `View(() => ...)`. It is 1 for the first player and 0 for nobody. For example, in a `[View]`: `Badge.Text = IsOwner ? "You" : $"Player {OwnerId.Id}";`.
{% endtab %}
{% tab title="Three.js" %}
- You can read `isOwner` in an instance `@local` event handler, with or without `@verified`.
- In simulated code, compare `this.owner` with the command's sender to check who may act.
{% endtab %}
{% tab title="Unreal" %}
- `IsOwner()` in simulated code gives an error. Compare `OwnerId` with a player instead.
- Compare players with `==` and `!=`, and keep them in a `UPROPERTY`.
- Local code can read a player's number, `Player.Number`, to show it.
- `SIMULATE(WithOwner)` runs a method only for Actors that a player owns.
{% endtab %}
{% endtabs %}

## Next

* [Get a player's object](player-objects.md): find the object a player owns, such as the one of who clicked a button.
* [Commands](commands.md): let a player take an object, or press a button that changes the match.
* [Player input](../world/input/README.md): read the owner's keys and sticks.
