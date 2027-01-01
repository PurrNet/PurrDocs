---
description: Store who won and the scores, finish the match on every machine, and show the winner.
---

# Finish a match and store its result

When someone wins, store it in the match's **result** and finish the match. Every machine can still read the result afterwards, so you can show who won.

## Store the result and finish

This race ends when someone has done three laps:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct RaceResult
{
    public PlayerID winner;
    public Dictionary<PlayerID, int> laps;
}

public struct LapDone : IEvent { }   // Your finish line raises it

public class Racer : SimulatedIdentity
{
    [MatchResult] static RaceResult result;
    public static RaceResult Result => result;

    public int lap;

    [On<LapDone>]
    void CountLap()
    {
        lap++;
        result.laps[owner] = lap;
        if (lap < 3 || result.winner != default) return;

        result.winner = owner;
        Match.Finish();
    }
}
```

You write the result struct yourself. Mark one static field of that type with `[MatchResult]`.
{% endtab %}
{% tab title="Godot" %}
{% code title="racer.gd" %}
```gdscript
class_name Racer
extends SimulatedIdentity

signal lap_done   # Your finish line emits it

#@match_result
static var winner := 0
#@match_result
static var laps: Dictionary[int, int] = {}

var lap := 0


#@on(lap_done)
func _count_lap() -> void:
	lap += 1
	laps[owner_id] = lap
	if lap < 3 or winner != 0:
		return
	winner = owner_id
	Match.finish()
```
{% endcode %}

Write `#@match_result` above each `static var` of the result. Keep them all in one script.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Racer.cs" %}
```csharp
public struct RaceResult
{
    public PlayerID Winner;
    public Dictionary<PlayerID, int> Laps;
}

public struct LapDone : IEvent { }   // Your finish line raises it

public partial class Racer : SimulatedIdentity
{
    [MatchResult] static RaceResult result;
    public static RaceResult Result => result;

    public int Lap;

    [On<LapDone>]
    void CountLap()
    {
        Lap++;
        result.Laps[OwnerId] = Lap;
        if (Lap < 3 || result.Winner != default) return;

        result.Winner = OwnerId;
        Match.Finish();
    }
}
```
{% endcode %}

You write the result struct yourself. Mark one static field of that type with `[MatchResult]`.
{% endtab %}
{% tab title="Three.js" %}
{% code title="racer.ts" %}
```ts
import {
    Match, MatchEvent, matchResult, noPlayer, on, Simulated,
    type i32, type PlayerID
} from "@purrnet/cheetah";

export type RaceResult = { winner: PlayerID; laps: Map<PlayerID, i32> };

export class LapDone extends MatchEvent { }   // Your finish line sends it

export class Racer extends Simulated {
    @matchResult static result: RaceResult = { winner: noPlayer, laps: new Map() };

    lap: i32 = 0;

    @on(LapDone) countLap() {
        this.lap++;
        Racer.result.laps.set(this.owner, this.lap);
        if (this.lap < 3 || Racer.result.winner !== noPlayer) return;

        Racer.result.winner = this.owner;
        Match.finish();
    }
}
```
{% endcode %}

You write the result type yourself. Mark one static field of that type with `@matchResult`.
{% endtab %}
{% tab title="Unreal" %}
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

// Your finish line sends it
USTRUCT() struct FLapDone : public FMatchEvent { GENERATED_BODY() };

UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() int32 Lap = 0;

	ON(LapDone) void CountLap()
	{
		Lap++;
		Match::Result<FRaceResult>().Laps.Add(OwnerId, Lap);
		if (Lap < 3) return;
		if (Match::Result<FRaceResult>().Winner != FPlayerID()) return;

		Match::Result<FRaceResult>().Winner = OwnerId;
		Match::Finish();
	}
};
```
{% endcode %}

You write the result struct yourself, and derive it from `FMatchResult`. In a simulated Blueprint graph, use **Set Match Result**.
{% endtab %}
{% endtabs %}

A game has one result, so put everything in it that you need after the match. It can hold players, numbers, text, enums, and lists and maps of these. It can't hold objects of the match, so store their owner instead.

## Show the winner

Any script can read the result, during the match and after it. It stays until this machine starts its next match.

{% tabs %}
{% tab title="Unity" %}
```csharp
public class WinnerScreen : MonoBehaviour
{
    public GameObject panel;
    public Text line;

    void Update()
    {
        bool won = Racer.Result.winner != default;
        panel.SetActive(won);
        if (won) line.text = $"Player {Racer.Result.winner} wins";
    }
}
```
{% endtab %}
{% tab title="Godot" %}
{% code title="winner_screen.gd" %}
```gdscript
extends Label


func _process(_delta: float) -> void:
	visible = Racer.winner != 0
	text = "Player %d wins" % Racer.winner
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="WinnerScreen.cs" %}
```csharp
public partial class WinnerScreen : Label
{
    public override void _Process(double delta)
    {
        Visible = Racer.Result.Winner != default;
        Text = $"Player {Racer.Result.Winner} wins";
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="winner_screen.ts" %}
```ts
import { noPlayer } from "@purrnet/cheetah";
import { Racer } from "./racer.js";

// Call it each frame, after sim.frame()
export function showWinner(line: HTMLElement) {
    const winner = Racer.result.winner;
    line.hidden = winner === noPlayer;
    line.textContent = `Player ${winner} wins`;
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="WinnerScreen.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "Components/TextBlock.h"
#include "Racer.h"
#include "WinnerScreen.generated.h"

UCLASS()
class UWinnerScreen : public UUserWidget
{
	GENERATED_BODY()

public:
	UPROPERTY(meta = (BindWidget)) TObjectPtr<UTextBlock> Line;

	virtual void NativeTick(const FGeometry& Geometry, float DeltaTime) override
	{
		Super::NativeTick(Geometry, DeltaTime);
		const int32 Winner = Match::Result<FRaceResult>().Winner.Number;
		const FString Text = FString::Printf(TEXT("Player %d wins"), Winner);
		Line->SetText(Winner ? FText::FromString(Text) : FText());
	}
};
```
{% endcode %}

In a Blueprint, use **Get Match Result** in any graph.
{% endtab %}
{% endtabs %}

While the match runs, a very close finish can show one winner for a moment and then the other. Once it's over, every machine shows the same result.

## Good to know

* **The match ends for everyone,** the host too, with the reason `Ended`. The host first waits until every player has the last tick, for a second at most.
* **The rest of that tick still runs,** so later code can still change the scores or the winner.
* **For a rematch, don't finish yet.** Set a field that says the round is over, ignore gameplay input, and finish when the players are done.
* **If the match stops before you finish it,** because the host left for example, the result keeps its last values.
* **Before you give rewards, check the result on your server.** A player's machine can lie about who won. [Check a finished match](../multiplayer/check-match.md) shows how. Store what happened, such as who came first, and let your server decide what that's worth.

## Next

* [Check a finished match](../multiplayer/check-match.md): find out who really won.
* [Pause and slow motion](time-scale.md): stop the match for a moment.
* [Session: all calls and events](../multiplayer/where-a-match-is-played/session.md): show why a match ended.
