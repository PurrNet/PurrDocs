---
description: Pause the match for everyone from a menu, or play it in slow motion.
---

# Pause and slow motion

The match has its own clock, `Match`. Set its time scale in simulated code, and the match pauses or slows down on every machine on the same tick.

{% tabs %}
{% tab title="Unity / Three.js" %}
| `Match.timeScale` | What happens |
|---|---|
| `0` | The match is paused |
| `0.5` | Half speed |
| `1` | Full speed, the default |
{% endtab %}
{% tab title="Godot" %}
| `Match.time_scale` | What happens |
|---|---|
| `0.0` | The match is paused |
| `0.5` | Half speed |
| `1.0` | Full speed, the default |
{% endtab %}
{% tab title="Godot C#" %}
| `Match.TimeScale` | What happens |
|---|---|
| `0` | The match is paused |
| `0.5` | Half speed |
| `1` | Full speed, the default |
{% endtab %}
{% tab title="Unreal" %}
| `Match::SetTimeScale(...)` | What happens |
|---|---|
| `0` | The match is paused |
| `0.5` | Half speed |
| `1` | Full speed, the default |
{% endtab %}
{% endtabs %}

## Make a pause menu

Any player can press Escape. The match stops for everyone, and every machine shows the panel.

A button can't change the match directly, so the menu sends a [command](commands.md). This script receives it:

{% tabs %}
{% tab title="Unity" %}
{% code title="MatchPause.cs" %}
```csharp
public class MatchPause : SimulatedIdentity
{
    public bool paused;

    [Command]
    public void SetPaused(bool pause, [Sender] PlayerID sender = default)
    {
        paused = pause;
        Match.timeScale = pause ? 0f : 1f;
    }
}
```
{% endcode %}

The menu is a plain script. It sends the command, and shows the panel while the match is paused:

{% code title="PauseMenu.cs" %}
```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PauseMenu : MonoBehaviour
{
    public MatchPause match;
    public GameObject panel;

    void Update()
    {
        if (Keyboard.current.escapeKey.wasPressedThisFrame)
            match.SetPaused(!match.paused);

        panel.SetActive(match.paused);
    }

    // For the panel's Resume button
    public void Resume() => match.SetPaused(false);
}
```
{% endcode %}

1. Add `MatchPause` to an object in your scene.
2. Add `PauseMenu` to an object outside the panel, so it still runs while the panel is hidden. Set **Match** and **Panel**.
3. Press **Play**, then Escape. The panel appears and everything stops.
{% endtab %}
{% tab title="Godot" %}
{% code title="match_pause.gd" %}
```gdscript
class_name MatchPause
extends SimulatedIdentity

var paused := false


#@command @sender
func set_paused(_sender: int, pause: bool) -> void:
	paused = pause
	Match.time_scale = 0.0 if pause else 1.0
```
{% endcode %}

The menu is a plain script on the panel. It sends the command, and shows the panel while the match is paused:

{% code title="pause_menu.gd" %}
```gdscript
extends Control

@export var match_pause: MatchPause


func _input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_cancel"):
		Simulated.send_command(match_pause.set_paused, [not match_pause.paused])


func _process(_delta: float) -> void:
	visible = match_pause.paused


# For the panel's Resume button
func _on_resume_pressed() -> void:
	Simulated.send_command(match_pause.set_paused, [false])
```
{% endcode %}

1. Add a node with `match_pause.gd` to your scene.
2. Put `pause_menu.gd` on your panel, and set **Match Pause**.
3. Press **Play**, then Escape. The panel appears and everything stops.
{% endtab %}
{% tab title="Godot C#" %}
{% code title="MatchPause.cs" %}
```csharp
public partial class MatchPause : SimulatedIdentity
{
    public bool Paused;

    [Command]
    public void SetPaused(bool pause, [Sender] PlayerID sender = default)
    {
        Paused = pause;
        Match.TimeScale = pause ? 0f : 1f;
    }
}
```
{% endcode %}

The menu is a plain script on the panel. It sends the command, and shows the panel while the match is paused:

{% code title="PauseMenu.cs" %}
```csharp
public partial class PauseMenu : Control
{
    [Export] public MatchPause MatchPause;

    public override void _Input(InputEvent @event)
    {
        if (@event.IsActionPressed("ui_cancel"))
            MatchPause.SetPaused(!MatchPause.Paused);
    }

    public override void _Process(double delta)
    {
        Visible = MatchPause.Paused;
    }

    // For the panel's Resume button
    public void Resume() => MatchPause.SetPaused(false);
}
```
{% endcode %}

1. Add a node with `MatchPause.cs` to your scene.
2. Put `PauseMenu.cs` on your panel, and set **Match Pause**.
3. Press **Play**, then Escape. The panel appears and everything stops.
{% endtab %}
{% tab title="Three.js" %}
{% code title="match_pause.ts" %}
```ts
import { command, Match, Simulated, type Sender } from "@purrnet/cheetah";

export class MatchPause extends Simulated {
    static paused = false;

    @command static setPaused(pause: boolean, _sender?: Sender) {
        MatchPause.paused = pause;
        Match.timeScale = pause ? 0 : 1;
    }
}
```
{% endcode %}

The menu is part of your page. It sends the command, and shows the panel while the match is paused:

{% code title="pause_menu.ts" %}
```ts
import { MatchPause } from "./match_pause.js";

const panel = document.querySelector<HTMLElement>("#pause")!;
const resume = document.querySelector<HTMLElement>("#resume")!;

addEventListener("keydown", (event) => {
    if (event.key === "Escape") MatchPause.setPaused(!MatchPause.paused);
});
resume.onclick = () => MatchPause.setPaused(false);

// Call it each frame, after sim.frame()
export function showPauseMenu() {
    panel.hidden = !MatchPause.paused;
}
```
{% endcode %}

Press Escape in the game. The panel appears and everything stops.
{% endtab %}
{% tab title="Unreal" %}
{% code title="MatchPause.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "MatchPause.generated.h"

UCLASS()
class AMatchPause : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(BlueprintReadOnly) bool bPaused = false;

	COMMAND(WithSender) void SetPaused(FPlayerID Sender, bool bPause)
	{
		bPaused = bPause;
		Match::SetTimeScale(bPause ? 0 : 1);
	}
};
```
{% endcode %}

The menu is part of the Player Controller. It sends the command, and shows the panel while the match is paused:

{% code title="PausePlayer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Blueprint/UserWidget.h"
#include "EngineUtils.h"
#include "GameFramework/PlayerController.h"
#include "MatchPause.h"
#include "PausePlayer.generated.h"

UCLASS()
class APausePlayer : public APlayerController
{
	GENERATED_BODY()

	UPROPERTY(EditDefaultsOnly) TSubclassOf<UUserWidget> PanelClass;
	UPROPERTY() TObjectPtr<UUserWidget> Panel;
	UPROPERTY() TObjectPtr<AMatchPause> Pause;

	void Send(bool bPause) { Pause->SendCommand<&AMatchPause::SetPaused>(bPause); }

public:
	virtual void BeginPlay() override
	{
		Super::BeginPlay();
		for (TActorIterator<AMatchPause> It(GetWorld()); It; ++It) Pause = *It;
		Panel = CreateWidget(this, PanelClass);
	}

	virtual void Tick(float DeltaSeconds) override
	{
		Super::Tick(DeltaSeconds);
		if (!Pause || !Panel) return;
		if (WasInputKeyJustPressed(EKeys::Escape)) Send(!Pause->bPaused);

		if (Pause->bPaused == Panel->IsInViewport()) return;
		if (Pause->bPaused) Panel->AddToViewport();
		else Panel->RemoveFromParent();
		SetShowMouseCursor(Pause->bPaused);
	}

	// For the panel's Resume button
	UFUNCTION(BlueprintCallable) void Resume() { Send(false); }
};
```
{% endcode %}

1. Put a `MatchPause` Actor in the level.
2. Use `PausePlayer` as the level's Player Controller, and set its **Panel Class**.
3. Press **Play**, then the key. The panel appears and everything stops.

In the editor, Escape ends Play. Use another key while you test, or change the editor's in **Editor Preferences > Keyboard Shortcuts > Stop**.
{% endtab %}
{% endtabs %}

To let only some players pause, check the sender in the command.

## What a pause stops

{% tabs %}
{% tab title="Unity" %}
* **It stops:** physics, waits, and everything that moves by `Match.deltaTime`, which is `0`.
* **It doesn't stop:** `[Simulate]` methods, input, commands and events. Skip what a player shouldn't do while paused with `if (Match.timeScale == 0f) return;`.
* **Unity's own time isn't paused.** Particles, sounds and plain `Update` scripts follow `Time.timeScale`, which the match never reads or changes.
{% endtab %}
{% tab title="Godot" %}
* **It stops:** physics, waits, and everything that moves by `delta`, which is `0`.
* **It doesn't stop:** `#@simulate` functions, input, commands and events. Skip what a player shouldn't do while paused with `if Match.time_scale == 0.0: return`.
* **Plain nodes aren't paused.** Particles, sounds and `_process` go on.
{% endtab %}
{% tab title="Godot C#" %}
* **It stops:** physics, waits, and everything that moves by `Match.DeltaTime`, which is `0`.
* **It doesn't stop:** `[Simulate]` methods, input, commands and events. Skip what a player shouldn't do while paused with `if (Match.TimeScale == 0f) return;`.
* **Plain nodes aren't paused.** Particles, sounds and `_Process` go on.
{% endtab %}
{% tab title="Three.js" %}
* **It stops:** physics, waits, and everything that moves by `Match.deltaTime`, which is `0`.
* **It doesn't stop:** `@simulate` methods, input, commands and events. Skip what a player shouldn't do while paused with `if (Match.timeScale === 0) return;`.
{% endtab %}
{% tab title="Unreal" %}
* **It stops:** physics, waits, timers, and everything that moves by `Match::DeltaTime()`, which is `0`.
* **It doesn't stop:** `SIMULATE()` methods, input, commands and events. Skip what a player shouldn't do while paused with `if (Match::TimeScale() == 0) return;`.
* **Unreal's own time isn't paused.** Animations, particles, sounds and `Tick` go on. The match never reads `SetGlobalTimeDilation` or `SetGamePaused`.
{% endtab %}
{% endtabs %}

## Open a menu for one player only

A settings menu or a chat box shouldn't stop the match for the others. Leave the match alone, and turn off this player's game controls while the menu is open. Do that in the plain script that opens it.

{% tabs %}
{% tab title="Unity" %}
With input actions, call `controls.Player.Disable()` when the menu opens, and `controls.Player.Enable()` when it closes. The match then reads that player's keys as released.
{% endtab %}
{% endtabs %}

## Good to know

* **Time can't run faster.** A scale above `1` counts as `1`.
* **A countdown in ticks doesn't pause.** If a timer subtracts one each tick, check the time scale first, or count down by the delta instead.
* **In slow motion, physics takes whole steps.** At half speed, it steps every other tick.

## Next

* [The match clock](time-scale/clock.md): every time value you can read, and timing real seconds in slow motion.
* [Timers and waiting](waiting-and-timers.md): waits that follow the match's time.
* [Finish a match](match-result.md): end the match for everyone.
