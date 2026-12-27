---
description: Store who won and the scores in the match's result, then finish the match on every machine.
---

# Finish a match and store its result

A match says what it came to in its **result**: who won, the scores, the laps. Simulated code (code that is part of the match) fills it in as the match goes on, and then finishes the match. This race ends when someone has done three laps:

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

* **A game has one result.** Put everything in it that means something once the match is over: players, numbers, text, enums, and lists and maps of them. Objects of the match are gone by then, so store their player instead.
* **Set it in any tick.** What it holds as the last tick ends is the final result.
* **Store facts, not rewards.** Who placed where is the match's to say. How many coins that gives is your server's.
* **A match that never finishes** keeps the standings it had: the host left, or the room closed.

Every machine can read the result during the match and after it, until its next match starts. A winner screen shows the same thing everywhere.

## Next

* [Check a finished match](../multiplayer/check-match.md): have purrnet.dev tell your server the result before you grant a reward.
* [Pause, slow motion and the match clock](time-scale.md): what happens in the match's last tick.
* [Showing the match on screen](views.md): show the result to the players.
