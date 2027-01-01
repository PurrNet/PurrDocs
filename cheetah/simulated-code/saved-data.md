---
description: Save a best score or a setting on one player's device.
---

# Save data on a player's device

A best score, a volume setting or the last name a player typed belongs to one device, not to the match. Keep it in a *local* field, which each machine has for itself, and save it to disk the way you usually do.

To save the match itself, for a **Continue** button, see [Save the match to continue later](saved-data/save-the-match.md).

## Save a best score

The score is part of the match, the same on every machine. The best score is local. This script loads it when the object appears, and saves it when the score beats it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public partial class GameManager : SimulatedIdentity
{
    public int Score { get; private set; }
    [Local] int highScore;

    void OnEnable()
    {
        highScore = PlayerPrefs.GetInt("HighScore", 0);
    }

    void Update()
    {
        if (Score <= highScore) return;
        highScore = Score;
        PlayerPrefs.SetInt("HighScore", highScore);
    }
}
```

`[Local]` makes a field local. `OnEnable` and `Update` have no mark, so they are plain C# that runs on each machine and can use `PlayerPrefs`.
{% endtab %}

{% tab title="Godot" %}
{% code title="game_manager.gd" %}
```gdscript
class_name GameManager
extends SimulatedIdentity

const SAVED := "user://saved.cfg"

var score := 0
var _high_score := 0


func _ready() -> void:
	var saved := ConfigFile.new()
	if saved.load(SAVED) == OK:
		_high_score = saved.get_value("best", "high_score", 0)


func _process(_delta: float) -> void:
	if score <= _high_score:
		return
	_high_score = score
	var saved := ConfigFile.new()
	saved.set_value("best", "high_score", _high_score)
	saved.save(SAVED)
```
{% endcode %}

A name that starts with `_` makes a field local. `_ready` and `_process` run on each machine, so they can read and write files.
{% endtab %}

{% tab title="Godot C#" %}
```csharp
public partial class GameManager : SimulatedIdentity
{
    const string Saved = "user://saved.cfg";

    public int Score;
    [Local] int highScore;

    public override void _Ready()
    {
        var saved = new ConfigFile();
        if (saved.Load(Saved) == Error.Ok)
            highScore = (int)saved.GetValue("best", "high_score", 0);
    }

    public override void _Process(double delta)
    {
        if (Score <= highScore) return;
        highScore = Score;
        var saved = new ConfigFile();
        saved.SetValue("best", "high_score", highScore);
        saved.Save(Saved);
    }
}
```

`[Local]` makes a field local. `_Ready` and `_Process` have no mark, so they are plain C# that runs on each machine and can use files.
{% endtab %}

{% tab title="Three.js" %}
{% code title="game-manager.ts" %}
```ts
import { local, Simulated, view, type i32 } from "@purrnet/cheetah";
import type { Object3D } from "three";

export class GameManager extends Simulated {
    score: i32 = 0;
    @local highScore = -1;      // -1 until it's loaded

    @view keepBest(model: Object3D) {
        if (this.highScore < 0) {
            this.highScore = Number(localStorage.getItem("highScore") ?? 0);
        }
        if (this.score > this.highScore) {
            this.highScore = this.score;
            localStorage.setItem("highScore", String(this.highScore));
        }
    }
}
```
{% endcode %}

`@local` makes a field local. A `@view` method runs on each player's page, so it can use `localStorage`.
{% endtab %}

{% tab title="Unreal" %}
{% code title="GameManager.h" %}
```cpp
UCLASS()
class UBestScore : public USaveGame
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 HighScore = 0;
};

UCLASS()
class AGameManager : public ASimulatedActor
{
	GENERATED_BODY()
public:
	UPROPERTY() int32 Score = 0;
	int32 HighScore = 0;            // no UPROPERTY: local

	virtual void BeginPlay() override
	{
		Super::BeginPlay();
		USaveGame* File = UGameplayStatics::LoadGameFromSlot(TEXT("Best"), 0);
		if (UBestScore* Saved = Cast<UBestScore>(File))
		{
			HighScore = Saved->HighScore;
		}
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		if (Score <= HighScore) return;
		HighScore = Score;
		UBestScore* Save = NewObject<UBestScore>();
		Save->HighScore = HighScore;
		UGameplayStatics::SaveGameToSlot(Save, TEXT("Best"), 0);
	}
};
```
{% endcode %}

A member with no `UPROPERTY` is local. `BeginPlay` and `Tick` run on each machine, so they can use a `USaveGame`.

In a Blueprint, use a variable with **Replication** set to None in Event BeginPlay and Event Tick, with Unreal's own **Save Game to Slot**.
{% endtab %}
{% endtabs %}

## Save when the round ends

The score on a player's screen can be a [guess](../how-it-works.md#3-your-moves-show-instantly) for a moment. To save only a final score, wait for an event that the server has confirmed:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct GameOver : IEvent { public int Score; }

public partial class ScoreScreen : SimulatedIdentity
{
    [On<GameOver>, Local, Verified]
    void SaveBest(GameOver e)
    {
        if (e.Score > PlayerPrefs.GetInt("HighScore", 0))
            PlayerPrefs.SetInt("HighScore", e.Score);
    }
}
```
{% endtab %}

{% tab title="Godot" %}
{% code title="round.gd" %}
```gdscript
class_name Round
extends SimulatedIdentity

signal finished(score: int)

var _high_score := 0


#@on(finished) @local @verified
func _save_best(score: int) -> void:
	if score <= _high_score:
		return
	_high_score = score
	var saved := ConfigFile.new()
	saved.set_value("best", "high_score", _high_score)
	saved.save("user://saved.cfg")
```
{% endcode %}
{% endtab %}

{% tab title="Godot C#" %}
```csharp
public struct GameOver : IEvent { public int Score; }

public partial class ScoreScreen : SimulatedIdentity
{
    [Local] int highScore;

    [On<GameOver>, Local, Verified]
    void SaveBest(GameOver e)
    {
        if (e.Score <= highScore) return;
        highScore = e.Score;
        var saved = new ConfigFile();
        saved.SetValue("best", "high_score", highScore);
        saved.Save("user://saved.cfg");
    }
}
```
{% endtab %}

{% tab title="Three.js" %}
{% code title="score-screen.ts" %}
```ts
import {
    local, MatchEvent, on, Simulated, verified, type i32,
} from "@purrnet/cheetah";

export class GameOver extends MatchEvent { score: i32 = 0; }

export class ScoreScreen extends Simulated {
    @on(GameOver) @local @verified saveBest(e: GameOver) {
        const best = Number(localStorage.getItem("highScore") ?? 0);
        if (e.score <= best) return;
        localStorage.setItem("highScore", String(e.score));
    }
}
```
{% endcode %}
{% endtab %}

{% tab title="Unreal" %}
{% code title="ScoreScreen.h" %}
```cpp
USTRUCT()
struct FGameOver : public FMatchEvent
{
	GENERATED_BODY()
	UPROPERTY() int32 Score = 0;
};

UCLASS()
class AScoreScreen : public ASimulatedActor
{
	GENERATED_BODY()
public:
	int32 HighScore = 0;

	ON(GameOver, Local, Verified) UFUNCTION()
	void SaveBest(const FGameOver& Over)
	{
		if (Over.Score <= HighScore) return;
		HighScore = Over.Score;
		UBestScore* Save = NewObject<UBestScore>();
		Save->HighScore = HighScore;
		UGameplayStatics::SaveGameToSlot(Save, TEXT("Best"), 0);
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Good to know

* **Simulated code can't use a local field.** Each machine has a different value, so each would decide differently. The build gives an error at that line. Local code can read both.
* **To use a saved value in the match, send it as a [command](commands.md).** An example is a character the player picked last time. The server takes it into the match, and every machine has it from then on.
* **A player can edit what's on their device.** Don't trust a saved score or unlock that matters to others. See [Protect against cheating](../multiplayer/cheating.md).

## Next

* [Save the match to continue later](saved-data/save-the-match.md): put it away, and carry on another day.
* [Show the match on screen](views.md): play sounds, sparks and the score for each player.
* [Commands](commands.md): send a single request to the match.
