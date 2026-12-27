---
description: Store who won and the scores in the match's result, then finish the match on every machine.
---

# Finish a match and store its result

The match **result** holds what matters once a match is over: the winner, the scores, the lap times. You choose what's in it.

Fill it in from simulated code (code that is part of the match), then finish the match. In this example, a race ends when someone has done three laps:

{% tabs %}
{% tab title="Unity" %}
Mark one static with `[MatchResult]`. It's a struct of your own, with whatever your game needs.

```csharp
using System.Collections.Generic;
using PurrNet;

public struct RaceResult
{
    public PlayerID winner;
    public Dictionary<PlayerID, int> laps;
}

public struct LapDone : IEvent { }                           // your finish line raises it on the racer

public class Racer : SimulatedIdentity
{
    [MatchResult] static RaceResult result;
    public static RaceResult Result => result;               // for the winner screen

    public int lap;

    [On<LapDone>]
    void CountLap()
    {
        lap++;
        result.laps[owner] = lap;                            // the standings, as the match goes on
        if (lap < 3 || result.winner != default) return;
        result.winner = owner;
        Match.Finish();                                      // this tick is the match's last
    }
}
```
{% endtab %}

{% tab title="Godot" %}
Name the script's `static var`s that are the result, once, at the top of `_ready`, with `Simulated.match_result`.

{% code title="racer.gd" %}
```gdscript
class_name Racer
extends SimulatedIdentity

signal lap_done                                          # your finish line emits it on the racer

static var winner := 0
static var laps: Dictionary[int, int] = {}

var lap := 0


func _ready() -> void:
	Simulated.match_result(winner, laps)
	Simulated.on(lap_done, _count_lap)


func _count_lap() -> void:
	lap += 1
	laps[owner_id] = lap                                 # the standings, as the match goes on
	if lap < 3 or winner != 0:
		return
	winner = owner_id
	Match.finish()                                       # this tick is the match's last
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
Mark one static property with `[MatchResult]`. It's a struct of your own, with whatever your game needs.

```csharp
using System.Collections.Generic;

public struct RaceResult
{
    public PlayerID Winner;
    public Dictionary<PlayerID, int> Laps;
}

public struct LapDone : IEvent { }                           // your finish line raises it on the racer

public partial class Racer : SimulatedIdentity
{
    [MatchResult] static RaceResult result;
    public static RaceResult Result => result;               // for the winner screen

    public int Lap;

    [On<LapDone>]
    void CountLap()
    {
        Lap++;
        result.Laps[OwnerId] = Lap;                          // the standings, as the match goes on
        if (Lap < 3 || result.Winner != default) return;
        result.Winner = OwnerId;
        Match.Finish();                                      // this tick is the match's last
    }
}
```
{% endtab %}

{% tab title="Three.js" %}
Mark one static with `@matchResult`. It's a type of your own, with whatever your game needs.

{% code title="racer.ts" %}
```ts
import { Match, MatchEvent, matchResult, noPlayer, on, Simulated, type i32, type PlayerID } from "@purrnet/cheetah";

export type RaceResult = { winner: PlayerID; laps: Map<PlayerID, i32> };

export class LapDone extends MatchEvent { }                  // your finish line sends it to the racer

export class Racer extends Simulated {
    @matchResult static result: RaceResult = { winner: noPlayer, laps: new Map() };

    lap: i32 = 0;

    @on(LapDone) countLap() {
        this.lap++;
        Racer.result.laps.set(this.owner, this.lap);         // the standings, as the match goes on
        if (this.lap < 3 || Racer.result.winner !== noPlayer) return;
        Racer.result.winner = this.owner;
        Match.finish();                                      // this tick is the match's last
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
Derive one `USTRUCT` from `FMatchResult`, with whatever your game needs. `Match::Result<FRaceResult>()` is the match's.

{% code title="Racer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Racer.generated.h"

USTRUCT(BlueprintType)
struct FRaceResult : public FMatchResult
{
	GENERATED_BODY()
	UPROPERTY(BlueprintReadWrite) FPlayerID Winner;
	UPROPERTY(BlueprintReadWrite) TMap<FPlayerID, int32> Laps;
};

USTRUCT() struct FLapDone : public FMatchEvent { GENERATED_BODY() };  // Your finish line sends it to the racer

UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Lap = 0;

	ON(LapDone) void CountLap()
	{
		Lap++;
		Match::Result<FRaceResult>().Laps.Add(OwnerId, Lap);     // The standings, as the match goes on
		if (Lap < 3 || Match::Result<FRaceResult>().Winner != FPlayerID()) return;
		Match::Result<FRaceResult>().Winner = OwnerId;
		Match::Finish();                                         // This tick is the match's last
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

* **You have one result per game.** It can hold players, numbers, text, enums, and lists and maps of these. It can't hold objects from the match, so store the player who owns the object instead.
* **Simulated code can change it at any time.** Whatever it holds when the match ends is the final result.
* **Store what happened, not the reward.** For example, store who came first. Let your server decide how many coins that's worth.

If the match stops before it's finished, the result keeps its last values.

## Show the winner

Any script can read the result, during the match and after it. While the match is still going, two machines can briefly disagree. Once it's over, the result is the same on every machine, and it stays until the next match starts.

## Next

* [Check a finished match](../multiplayer/check-match.md): find out who really won, before you give rewards.
* [Pause, slow motion and the match clock](time-scale.md): what happens in the match's last tick.
* [Showing the match on screen](views.md): show the result to the players.
