---
description: Decide which player controls an object, check if it is yours, and give it to someone else.
---

# Ownership

The owner of an object is the player who controls it. If nobody owns it, the host controls it.

You usually set the owner [when you spawn the object](spawning.md#give-each-player-an-object).

## Give, take and check

{% tabs %}
{% tab title="Unity" %}
| Write | What it does |
|---|---|
| `owner` | The player who owns it, or `default` for nobody |
| `GiveOwnership(player)` | Makes a player the owner |
| `RemoveOwnership()` | Removes the owner |
| `isOwner` | True on the owner's machine, false on the others |
{% endtab %}
{% tab title="Godot" %}
| Write | What it does |
|---|---|
| `owner_id` | The player who owns it, or 0 for nobody |
| `give_ownership(player)` | Makes a player the owner |
| `remove_ownership()` | Removes the owner |
| `is_owner` | True on the owner's machine, false on the others |
{% endtab %}
{% tab title="Godot C#" %}
| Write | What it does |
|---|---|
| `OwnerId` | The player who owns it, or `default` for nobody |
| `GiveOwnership(player)` | Makes a player the owner |
| `RemoveOwnership()` | Removes the owner |
| `IsOwner` | True on the owner's machine, false on the others |
{% endtab %}
{% tab title="Three.js" %}
| Write | What it does |
|---|---|
| `owner` | The player who owns it, or `noPlayer` for nobody |
| `giveOwnership(player)` | Makes a player the owner |
| `removeOwnership()` | Removes the owner |
| `isOwner` | True on the owner's machine, false on the others |
{% endtab %}
{% tab title="Unreal" %}
| Write | What it does |
|---|---|
| `OwnerId` | The player who owns it, or `FPlayerID()` for nobody. (`Owner` is a different field, from Unreal) |
| `GiveOwnership(Player)` | Makes a player the owner |
| `RemoveOwnership()` | Removes the owner |
| `IsOwner()` | True on the owner's machine, false on the others |
{% endtab %}
{% endtabs %}

* **Change the owner in simulated code.** For example, when a player presses a key to pick something up, do it in the method that reads that key.
* **Use "is it mine?" only for visuals and sounds.** In simulated code, compare the owner with a player instead.

This shows an arrow above your own racer:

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

## Children get the same owner

When you give a player a tank, they also own its turret. The turret's code can then read that player's input:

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

* **To give a child a different owner,** set it after you set the parent's.
* **Removing the owner** also removes it from the children, except those that another player owns.
* **A child you add later** keeps its own owner. When a player picks up a weapon, give them ownership of the weapon too.

{% tabs %}
{% tab title="Unity" %}
**Don't want this?** Turn it off for the whole game with `[assembly: Settings(propagateOwnership = false)]`.
{% endtab %}
{% tab title="Godot" %}
**Don't want this?** Turn it off for the whole game with **Project Settings > Cheetah > Propagate Ownership**.
{% endtab %}
{% tab title="Godot C#" %}
**Don't want this?** Turn it off for the whole game with `[assembly: Settings(propagateOwnership = false)]`, or in **Project Settings > Cheetah** if your game has no such line.
{% endtab %}
{% tab title="Three.js" %}
**Don't want this?** Turn it off for the whole game with `purr({ propagateOwnership: false })` in `vite.config.ts`.
{% endtab %}
{% tab title="Unreal" %}
**Don't want this?** Turn it off for the whole game with **Project Settings > Plugins > PurrNet Cheetah > Propagate Ownership**.
{% endtab %}
{% endtabs %}

## Remember a player

You can store a player in a field and use it later. In this round, the first player who joins becomes the seeker:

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

{% tabs %}
{% tab title="Godot" %}
## Good to know

* **`owner_id` changes when the function ends.** Right after `give_ownership`, it can still be the previous owner.
* **Use 0 for "nobody", not -1.** A player field set to -1 reads back as 0.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Godot C#" %}
## Good to know

* **To show a player's number,** read `OwnerId.Id` in a `[View]` or a HUD. The first player is 1.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unreal" %}
## Good to know

* **To show a player's number,** read `OwnerId.Number` in `Tick` or a HUD.
* **`SIMULATE(WithOwner)`** runs a method only for Actors that a player owns.
{% endtab %}
{% endtabs %}

## Next

* **[Get a player's object](player-objects.md)**: find the object a player owns.
* **[Player input](../world/input/README.md)**: read the owner's input.
