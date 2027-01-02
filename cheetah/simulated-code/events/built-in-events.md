---
description: Every event that Cheetah sends for you, and what to do when a player loses their connection and comes back.
---

# Built-in events

Cheetah sends these events for you. You react to them [the same way as to your own](../events.md#create-an-event).

{% tabs %}
{% tab title="Unity" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The object spawned, before its first tick. This runs before every `Events.Spawned` |
| `Events.Spawned` | The object spawned, and everything that spawned with it has run its `Events.EarlySpawned` |
| `Events.Destroyed` | The object was destroyed |
| `Events.PlayerJoined` | A player (`e.player`) joined the match. `e.rejoined` is true if they [were here before](#players-who-come-back) |
| `Events.PlayerLeft` | A player (`e.player`) left the match |
| `Events.Enabled`, `Events.Disabled` | The object was turned on or off. See [Turning objects off](../../unity/turning-objects-off.md) |
| `Events.Touched`, `Events.Parted` | Two 3D objects started or stopped touching. See [Physics](../../world/physics/README.md) |
| `Events.Hit` | Two 3D objects hit each other at speed |
| `Events.Touched2D`, `Events.Parted2D`, `Events.Hit2D` | The same for [2D physics](../../world/physics-2d/README.md) |
| `Events.JointBroke` | A joint broke |

These only work with `[On<T>, Local]`:

| Event | When |
|---|---|
| `Events.Shown`, `Events.Hidden` | This screen started or stopped showing the object. See [Shown and hidden](#shown-and-hidden) |
| `Events.Disconnected` | This machine left the match or couldn't join it. See [When a join is refused](../../multiplayer/refused-joins.md) |

Unity's own `Awake`, `Start`, `OnEnable`, `OnDisable` and `OnDestroy` still run, but they aren't part of the match. Use the events above for anything that changes the match, on a method with a name of your own. If you mix them up, you get `PCS0584` and a quick fix.

`EarlySpawned`, `Spawned` and `Destroyed` are about the whole object, not one script:

* **A script you add later with `AddComponent` doesn't get `Spawned`,** because its object already spawned. Set the script up in the lines after `AddComponent`.
* **A script you remove with `Destroy(this)` doesn't get `Destroyed`,** because its object is still there. Clean up in the line before.
{% endtab %}
{% tab title="Godot" %}
| Event | When |
|---|---|
| `early_spawned` | The node spawned, before its first tick. This runs before every `spawned` |
| `spawned` | The node spawned, and everything that spawned with it has run its `early_spawned` |
| `destroyed` | The node was destroyed |
| `Simulated.player_joined` | A player joined the match. Your function gets the player's number, and can take a second parameter, `rejoined: bool`: true if they [were here before](#players-who-come-back) |
| `Simulated.player_left` | A player left the match. Your function gets the player's number |
| `body_entered`, `body_exited` | A body entered or left an area. See [Physics](../../world/physics/README.md) |
| `agent.target_reached`, `agent.navigation_finished` | A navigation agent reached its target, or the end of its path |

These only work with `@local`:

| Event | When |
|---|---|
| `shown`, `hidden` | This screen started or stopped showing the node. See [Shown and hidden](#shown-and-hidden) |

`early_spawned` doesn't work with `@local`. You get `PGD0097` if you mix them up.
{% endtab %}
{% tab title="Godot C#" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The node spawned, before its first tick. This runs before every `Events.Spawned` |
| `Events.Spawned` | The node spawned, and everything that spawned with it has run its `Events.EarlySpawned` |
| `Events.Destroyed` | The node was destroyed |
| `Events.PlayerJoined` | A player (`e.Player`) joined the match. `e.Rejoined` is true if they [were here before](#players-who-come-back) |
| `Events.PlayerLeft` | A player (`e.Player`) left the match |
| `Events.Touched`, `Events.Parted` | Two 3D bodies started or stopped touching. See [Physics](../../world/physics/README.md) |
| `Events.Hit` | Two 3D bodies hit each other at speed |
| `Events.Touched2D`, `Events.Parted2D`, `Events.Hit2D` | The same for 2D bodies |
| `Events.JointBroke` | A joint broke. After 0.60.0, `Events.JointBroke2D` is the same for a 2D joint |
| `Events.TargetReached`, `Events.NavigationFinished` | A navigation agent reached its target, or the end of its path |

These only work with `[On<T>, Local]`:

| Event | When |
|---|---|
| `Events.Shown`, `Events.Hidden` | This screen started or stopped showing the node. See [Shown and hidden](#shown-and-hidden) |
| `Events.Disconnected` | This machine left the match or couldn't join it. See [When a join is refused](../../multiplayer/refused-joins.md) |

Godot's own `_Ready`, `_Process` and `_ExitTree` still run, but they aren't part of the match. Use the events above for anything that changes the match, on a method with a name of your own. If you mix them up, you get `PGC0001`.
{% endtab %}
{% tab title="Three.js" %}
| Event | When |
|---|---|
| `Events.EarlySpawned` | The object spawned, before its first tick. This runs before every `Events.Spawned` |
| `Events.Spawned` | The object spawned, and everything that spawned with it has run its `Events.EarlySpawned` |
| `Events.Destroyed` | The object was destroyed |
| `Physics3D.Touched`, `Physics3D.Parted` | Two 3D bodies started or stopped touching. See [Physics](../../world/physics/README.md) |
| `Physics3D.Hit` | Two 3D bodies hit each other at speed |
| `Physics2D.Touched`, `Physics2D.Parted`, `Physics2D.Hit` | The same for 2D bodies |

These need a `static` method:

| Event | When |
|---|---|
| `Events.Started` | The match started, before any player joined |
| `Events.PlayerJoined` | A player (`e.player`) joined the match. `e.rejoined` is true if they [were here before](#players-who-come-back) |
| `Events.PlayerLeft` | A player (`e.player`) left the match |

These only work with `@local`:

| Event | When |
|---|---|
| `Events.Shown`, `Events.Hidden` | This screen started or stopped showing the object. See [Shown and hidden](#shown-and-hidden) |
{% endtab %}
{% tab title="Unreal" %}
| Event | When |
|---|---|
| `ON(EarlySpawned)` | The Actor spawned, before its first tick. This runs before every `ON(Spawned)` |
| `ON(Spawned)` | The Actor spawned, and everything that spawned with it has run its `ON(EarlySpawned)` |
| `ON(Destroyed)` | The Actor was destroyed |
| `ON(PlayerJoined)` | A player joined the match. Your method gets their `FPlayerID`, and can take a second parameter, `bool bRejoined`: true if they [were here before](#players-who-come-back) |
| `ON(PlayerLeft)` | A player left the match. Your method gets their `FPlayerID` |
| `ON(Touched)`, `ON(Parted)` | Two Actors started or stopped touching or overlapping. `Other` is the other Actor, or empty for scenery. `bSensor` is true when they only overlap |
| `ON(Hit)` | Two Actors hit each other faster than 1 m a second. `FHit` has `Other`, `ImpactPoint`, `ImpactNormal` and `Speed` |
| `ON(Landed)` | A character landed after a fall. `FLanded` has `Speed`. See [Purr Character Movement](../../unreal/physics/character-movement.md) |

A Blueprint has **On Spawned (Simulated)**, **On Destroyed (Simulated)**, **On Player Joined (Simulated)** and **On Player Left (Simulated)**.
{% endtab %}
{% endtabs %}

## Players who come back

When a player loses their connection and comes back, they join the match again, so your "player joined" code runs again for them. Check two things:

* **Is this player new?** If so, set up what you store for each player, such as a score.
* **Do they still have their character?** If not, spawn one.

{% tabs %}
{% tab title="Unity" %}
{% code title="Lobby.cs" %}
```csharp
public class Lobby : SimulatedIdentity
{
    public Player player;                                                       // a prefab
    public Dictionary<PlayerID, int> scores = new Dictionary<PlayerID, int>();
    public Dictionary<PlayerID, Player> bodies = new Dictionary<PlayerID, Player>();

    [On<Events.PlayerJoined>]
    void Joined(Events.PlayerJoined e)
    {
        if (!e.rejoined) scores[e.player] = 0;                                  // someone new
        if (bodies.TryGetValue(e.player, out var body) && body != null) return; // they still have their character

        var made = Instantiate(player);
        made.GiveOwnership(e.player);
        bodies[e.player] = made;
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Godot" %}
{% code title="lobby.gd" %}
```gdscript
class_name Lobby
extends SimulatedIdentity

@export var player_scene: PackedScene
var scores: Dictionary[int, int] = {}


#@on(Simulated.player_joined)
func _joined(player: int, rejoined: bool) -> void:
	if not rejoined:
		scores[player] = 0                     # someone new
	for body: Player in Simulated.find_all(Player):
		if body.owner_id == player:
			return                             # they still have their character

	var made := player_scene.instantiate() as Player
	made.give_ownership(player)
	add_sibling(made)
```
{% endcode %}

`Player` is the script on the player scene's root.
{% endtab %}

{% tab title="Godot C#" %}
{% code title="Lobby.cs" %}
```csharp
public partial class Lobby : SimulatedIdentity
{
    [Export] public PackedScene PlayerScene;
    public Dictionary<PlayerID, int> Scores = new Dictionary<PlayerID, int>();

    [On<Events.PlayerJoined>]
    void Joined(Events.PlayerJoined e)
    {
        if (!e.Rejoined) Scores[e.Player] = 0;         // someone new
        if (Match.TryGetPlayer<Player>(e.Player, out _)) return;   // they still have their character

        var made = PlayerScene.Instantiate<Player>();
        made.GiveOwnership(e.Player);
        AddSibling(made);
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Three.js" %}
{% code title="lobby.ts" %}
```ts
import { Events, on, Simulated, type i32, type PlayerID } from "@purrnet/cheetah";
import { Player } from "./player.js";

export class Lobby extends Simulated {
    static scores = new Map<PlayerID, i32>();

    @on(Events.PlayerJoined) static joined(e: Events.PlayerJoined) {
        if (!e.rejoined) Lobby.scores.set(e.player, 0);      // someone new
        for (const body of Player.findAll())
            if (body.owner === e.player) return;             // they still have their character

        Player.spawn({ owner: e.player });
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="Lobby.h" %}
```cpp
UCLASS()
class ALobby : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY(EditAnywhere) TSubclassOf<AHero> HeroClass;
	UPROPERTY() TMap<FPlayerID, int32> Scores;

	ON(PlayerJoined) void Join(FPlayerID Player, bool bRejoined)
	{
		if (!bRejoined) Scores.Add(Player, 0);                   // someone new
		for (AHero* Body : Match::FindAll<AHero>())
		{
			if (Body->OwnerId == Player) return;                 // they still have their character
		}

		AHero* Made = Match::Spawn(HeroClass, GetActorLocation());
		Made->GiveOwnership(Player);
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

A player who closes the game and starts it again counts as a new player, unless your game [checks who joins](../../multiplayer/who-may-join.md).

{% hint style="info" %}
After you load a [saved match](../saved-data/save-the-match.md), every player who ever joined it counts as someone who came back.
{% endhint %}

{% tabs %}
{% tab title="Unity / Godot / Godot C# / Three.js" %}
## Shown and hidden

An object is *shown* when it appears on this screen. It just spawned, or this player just joined the match.

It is *hidden* when it disappears from this screen without being destroyed in the match. For example, your machine guessed that a bullet was fired, and the guess was wrong.
{% endtab %}
{% endtabs %}
