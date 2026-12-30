---
version: ">0.58.0"
description: Send voice chat, cursors and pings from one player to the others, outside the match.
---

# Send packets: voice chat and cursors

A *packet* is a small message from one player's machine to the others, outside the match. Use it for voice chat, a cursor or a ping on the map. It's sent once and can be lost. Nothing in the match waits for it, and no replay has it.

For anything the game's rules depend on, send a [command](../simulated-code/commands.md) instead.

## Make a packet

Give it a type of its own, with the fields it carries:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct VoiceFrame : IPacket
{
    public ushort sequence;
    public byte[] data;
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
class_name VoiceFrame
extends MatchPacket

var sequence: int
var data: PackedByteArray
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public struct VoiceFrame : IPacket
{
    public ushort Sequence;
    public byte[] Data;
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
import { MatchPacket, type i32 } from "@purrnet/cheetah";

export class VoiceFrame extends MatchPacket {
    sequence: i32 = 0;
    data = new Uint8Array();
}
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "PurrMatch.h"
#include "VoiceFrame.generated.h"

USTRUCT(BlueprintType)
struct FVoiceFrame : public FMatchPacket
{
	GENERATED_BODY()

	UPROPERTY() uint16 Sequence = 0;
	UPROPERTY() TArray<uint8> Data;
};
```
{% endtab %}
{% endtabs %}

## Send and hear it

Subscribe to the type to hear it, and send one:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class VoiceChat : MonoBehaviour
{
    ushort next;

    void OnEnable() => Session.Subscribe<VoiceFrame>(Heard);
    void OnDisable() => Session.Unsubscribe<VoiceFrame>(Heard);

    // Your microphone's code calls this with each piece of encoded sound
    public void Say(byte[] sound) => Session.SendPacket(new VoiceFrame { sequence = next++, data = sound });

    void Heard(PlayerID sender, VoiceFrame frame)
    {
        // Decode frame.data and play it
    }
}
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
class_name VoiceChat
extends Node

var _next := 0


func _enter_tree() -> void:
	Session.subscribe(VoiceFrame, _heard)


func _exit_tree() -> void:
	Session.unsubscribe(VoiceFrame, _heard)


# Your microphone's code calls this with each piece of encoded sound
func say(sound: PackedByteArray) -> void:
	var frame := VoiceFrame.new()
	frame.sequence = _next
	frame.data = sound
	_next += 1
	Session.send_packet(frame)


func _heard(_sender: int, _frame: VoiceFrame) -> void:
	pass # Decode _frame.data and play it
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public partial class VoiceChat : Node
{
    ushort _next;

    public override void _EnterTree() => Session.Subscribe<VoiceFrame>(Heard);
    public override void _ExitTree() => Session.Unsubscribe<VoiceFrame>(Heard);

    // Your microphone's code calls this with each piece of encoded sound
    public void Say(byte[] sound) => Session.SendPacket(new VoiceFrame { Sequence = _next++, Data = sound });

    void Heard(PlayerID sender, VoiceFrame frame)
    {
        // Decode frame.Data and play it
    }
}
```
{% endtab %}
{% tab title="Three.js" %}
```ts
import { Session } from "@purrnet/cheetah";
import { VoiceFrame } from "./voice_frame";

let next = 0;

// Your microphone's code calls this with each piece of encoded sound
export function say(sound: Uint8Array): void {
    const frame = new VoiceFrame();
    frame.sequence = next++;
    frame.data = sound;
    Session.sendPacket(frame);
}

// Call `stop` when nobody listens any more
export const stop = Session.onPacket(VoiceFrame, (sender, frame) => {
    // Decode frame.data and play it
});
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Components/ActorComponent.h"
#include "Engine/GameInstance.h"
#include "Engine/World.h"
#include "VoiceFrame.h"
#include "VoiceChat.generated.h"

UCLASS()
class UVoiceChat : public UActorComponent
{
	GENERATED_BODY()
public:
	// Your microphone's code calls this with each piece of encoded sound
	void Say(const TArray<uint8>& Sound)
	{
		FVoiceFrame Frame;
		Frame.Sequence = Next++;
		Frame.Data = Sound;
		Match()->SendPacket(Frame);
	}

protected:
	virtual void BeginPlay() override
	{
		Super::BeginPlay();
		Match()->Subscribe<FVoiceFrame>(this, &UVoiceChat::Heard); // Until this component is gone
	}

private:
	uint16 Next = 0;

	UPurrMatch* Match() const { return GetWorld()->GetGameInstance()->GetSubsystem<UPurrMatch>(); }

	void Heard(FPlayerID Sender, const FVoiceFrame& Frame)
	{
		// Decode Frame.Data and play it
	}
};
```

In a Blueprint, add **On Voice Frame (Packet)** to an event graph. Send with **Send Packet**, **Send Packet to Player** or **Send Packet to Players**. The structure can be one made in the editor, or a C++ one that derives from `FMatchPacket`.
{% endtab %}
{% endtabs %}

A machine only gets the types it listens to. You never hear your own packets.

## Choose who gets it

{% tabs %}
{% tab title="Unity" %}
```csharp
Session.SendPacket(frame);            // Everyone else
Session.SendPacket(frame, player);    // One player
Session.SendPacket(frame, teammates); // A List<PlayerID>
```
{% endtab %}
{% tab title="Godot" %}
```gdscript
Session.send_packet(frame)            # Everyone else
Session.send_packet(frame, player)    # One player
Session.send_packet(frame, teammates) # An Array of players
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
Session.SendPacket(frame);            // Everyone else
Session.SendPacket(frame, player);    // One player
Session.SendPacket(frame, teammates); // A List<PlayerID>
```
{% endtab %}
{% tab title="Three.js" %}
```ts
Session.sendPacket(frame);            // Everyone else
Session.sendPacket(frame, player);    // One player
Session.sendPacket(frame, teammates); // An array of players
```
{% endtab %}
{% tab title="Unreal" %}
```cpp
Match()->SendPacket(Frame);            // Everyone else
Match()->SendPacket(Frame, Player);    // One player
Match()->SendPacket(Frame, Teammates); // A TArray<FPlayerID>
```
{% endtab %}
{% endtabs %}

An empty list sends to nobody.

## What it can hold

A packet can hold everything [a command can carry](../simulated-code/commands.md#what-a-command-can-carry). It can also hold raw bytes, text in lists, and lists and maps inside each other. An object of the match arrives as that machine's own copy of it, or as nothing if it has none.

| Limit | How much |
|---|---|
| A whole packet | 512 bytes |
| Packets of one type | 60 a second from each machine |
| All types together | 240 a second from each machine |

A short burst can go over. A packet that can't be sent returns `false`, and a warning says why.

## Good to know

* **Packets can be late or lost.** With a host or a dedicated server, they can also arrive out of order. In a [Consensus](consensus.md) room they arrive in order, but on a bad connection several can come late and at once. Number them, as `VoiceFrame` does, and skip those that are too old to play.
* **Don't send one from simulated code.** Every machine runs that code, so each would send its own. It gives an error when you build.
* **Add-ons don't clash.** A packet type is known by its full name and its fields. Two add-ons that each have a `VoiceFrame` ignore each other's, and so do two versions of one add-on. A changed packet type never stops two builds from playing together.

## Next

* [Commands](../simulated-code/commands.md): change the match from a button or a menu.
* [Hide information from players](hiding-state.md): keep secrets off other machines.
