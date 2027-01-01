---
description: Let a button or a menu change the match. Write a command, choose which players can send it, and call it from your UI.
---

# Commands: changing the match from UI

Your buttons and menus are ordinary scripts. They can read the match, but they can't change it. To change it, they send a **command**: a method that you call from your UI and that runs in the match.

{% tabs %}
{% tab title="Unity" %}
{% embed url="https://youtu.be/5C3n--WSLAM" when="available" %}
{% endtab %}
{% endtabs %}

## Write a command

Any player can claim this racer. After that, only its owner can rename it:

{% tabs %}
{% tab title="Unity" %}
```csharp
public class Racer : SimulatedIdentity
{
    public string displayName = "Player";
    public bool taken;

    [Command]
    public void Claim([Sender] PlayerID sender = default)
    {
        if (taken) return;
        taken = true;
        GiveOwnership(sender);
    }

    [Command, WithOwnership]
    public void Rename(string newName)
    {
        if (newName.Length == 0 || newName.Length > 16) return;
        displayName = newName;
    }
}
```

| Write | Who can send it |
|---|---|
| `[Command]` with a `[Sender]` parameter | Any player. `sender` is the player who sent it |
| `[Command, WithOwnership]` | Only the player who [owns](ownership.md) the object |
{% endtab %}
{% tab title="Godot" %}
{% code title="racer.gd" %}
```gdscript
class_name Racer
extends SimulatedIdentity

var display_name := "Player"
var taken := false


#@command @sender
func claim(sender: int) -> void:
	if taken:
		return
	taken = true
	give_ownership(sender)


#@command @with_ownership
func rename(new_name: String) -> void:
	if new_name.length() == 0 or new_name.length() > 16:
		return
	display_name = new_name
```
{% endcode %}

| Write | Who can send it |
|---|---|
| `#@command @sender` | Any player. The first parameter is the player who sent it |
| `#@command @with_ownership` | Only the player who [owns](ownership.md) the node |
{% endtab %}
{% tab title="Godot C#" %}
{% code title="Racer.cs" %}
```csharp
public partial class Racer : SimulatedIdentity
{
    public string DisplayName = "Player";
    public bool Taken;

    [Command]
    public void Claim([Sender] PlayerID sender = default)
    {
        if (Taken) return;
        Taken = true;
        GiveOwnership(sender);
    }

    [Command, WithOwnership]
    public void Rename(string newName)
    {
        if (newName.Length == 0 || newName.Length > 16) return;
        DisplayName = newName;
    }
}
```
{% endcode %}

| Write | Who can send it |
|---|---|
| `[Command]` with a `[Sender]` parameter | Any player. `sender` is the player who sent it |
| `[Command, WithOwnership]` | Only the player who [owns](ownership.md) the node |
{% endtab %}
{% tab title="Three.js" %}
{% code title="racer.ts" %}
```ts
import { command, Simulated, withOwnership, type Sender } from "@purrnet/cheetah";

export class Racer extends Simulated {
    displayName = "Player";
    taken = false;

    @command claim(sender?: Sender) {
        if (this.taken) return;
        this.taken = true;
        this.giveOwnership(sender!);
    }

    @command @withOwnership rename(newName: string) {
        if (newName.length === 0 || newName.length > 16) return;
        this.displayName = newName;
    }
}
```
{% endcode %}

| Write | Who can send it |
|---|---|
| `@command` with `sender?: Sender` last | Any player. `sender` is the player who sent it |
| `@command @withOwnership` | Only the player who [owns](ownership.md) the object |
{% endtab %}
{% tab title="Unreal" %}
{% code title="Racer.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "Racer.generated.h"

UCLASS()
class ARacer : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() FString DisplayName = TEXT("Player");
	UPROPERTY() bool bTaken = false;

	COMMAND(WithSender) void Claim(FPlayerID Sender);
	COMMAND(WithOwnership) void Rename(const FString& NewName);
};
```
{% endcode %}

{% code title="Racer.cpp" %}
```cpp
#include "Racer.h"

void ARacer::Claim(FPlayerID Sender)
{
	if (bTaken) return;
	bTaken = true;
	GiveOwnership(Sender);
}

void ARacer::Rename(const FString& NewName)
{
	if (NewName.Len() == 0 || NewName.Len() > 16) return;
	DisplayName = NewName;
}
```
{% endcode %}

| Write | Who can send it |
|---|---|
| `COMMAND(WithSender)` | Any player. The first parameter is the player who sent it |
| `COMMAND(WithOwnership)` | Only the player who [owns](ownership.md) the Actor |

In a Blueprint, a command is a Custom Event followed by a **Match Command** node. See [Blueprints](../unreal/blueprints.md).
{% endtab %}
{% endtabs %}

**Always check what a command receives.** A cheater can send any values they like. That's why the racer checks that nobody has claimed it yet, and that the name isn't too long.

## Send it from a button

{% tabs %}
{% tab title="Unity" %}
Call it like any other method. Leave out the sender: Cheetah fills it in.

```csharp
public class Hud : MonoBehaviour
{
    public Racer racer;

    public void OnClaimClicked() => racer.Claim();
    public void OnRenameClicked(string text) => racer.Rename(text);
}
```
{% endtab %}
{% tab title="Godot" %}
Pass the command without parentheses, then an array of its values. Leave out the sender: Cheetah fills it in.

{% code title="hud.gd" %}
```gdscript
extends CanvasLayer

@export var racer: Racer


func _on_claim_pressed() -> void:
	Simulated.send_command(racer.claim, [])


func _on_rename_pressed(text: String) -> void:
	Simulated.send_command(racer.rename, [text])
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
Call it like any other method. Leave out the sender: Cheetah fills it in.

{% code title="Hud.cs" %}
```csharp
public partial class Hud : CanvasLayer
{
    [Export] public Racer Racer;

    public void OnClaimClicked() => Racer.Claim();
    public void OnRenameClicked(string text) => Racer.Rename(text);
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
Call it like any other method. Leave out the sender: Cheetah fills it in.

{% code title="hud.ts" %}
```ts
import type { Simulation } from "@purrnet/cheetah";
import { Racer } from "./racer.js";

export function onClaimClicked(sim: Simulation) {
    sim.entities(Racer).find((racer) => !racer.taken)?.claim();
}

export function onRenameClicked(sim: Simulation, text: string) {
    sim.entities(Racer).find((racer) => racer.isOwner)?.rename(text);
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
Name the command, then pass its values. Leave out the sender: Cheetah fills it in.

{% code title="RacerHud.cpp" %}
```cpp
void URacerHud::OnClaimClicked() { Racer->SendCommand<&ARacer::Claim>(); }
void URacerHud::OnRenameClicked(const FString& Text) { Racer->SendCommand<&ARacer::Rename>(Text); }
```
{% endcode %}

Don't call `Racer->Claim(...)` directly. That runs it only on this machine and changes nothing in the match.

In a Blueprint, call the Custom Event from any graph or widget.
{% endtab %}
{% endtabs %}

The racer doesn't change on that line. The command goes to the server first, and runs in the match a moment later. To show the result, [read the match in your UI](views.md#update-the-ui-every-frame) every frame.

## Good to know

* **Use input for moving, aiming and jumping.** [Input or a command](../world/input/README.md#input-or-a-command) helps you choose.
* **Send a command once per click,** not every frame.
* **Two players can click the same button at the same time.** Both commands run, one after the other, so check that the second one still makes sense. [Here is an example](commands/details.md#when-two-players-press-the-same-button).

{% tabs %}
{% tab title="Unity" %}
* **You can also pick a command in a Button's On Click** in the Inspector, if it has no `[Sender]`.
{% endtab %}
{% endtabs %}

## Next

* [Get a player's object](player-objects.md): take the coins from the player who clicked **Buy**.
* [Events](events.md): tell other objects what happened.
* [More about commands](commands/details.md): what they can carry, commands that arrive too late, and errors.
