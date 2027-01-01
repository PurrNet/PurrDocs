---
version: ">0.58.0"
description: Send voice chat, cursors and map pings from one player to the others.
---

# Send packets: voice chat and cursors

A *packet* is a small message from one player to the others. Use it for voice chat, a cursor or a ping on the map. A packet can get lost, and it isn't part of the match.

If the game's rules depend on it, send a [command](../simulated-code/commands.md) instead.

## Write a packet

Write a type with what you want to send:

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
    data: Uint8Array = new Uint8Array();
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

## Send and receive it

This voice chat sends sound to the others, and plays what they send:

{% tabs %}
{% tab title="Unity" %}
```csharp
using PurrNet;

public class VoiceChat : MonoBehaviour
{
    ushort next;

    void OnEnable() => Session.Subscribe<VoiceFrame>(Received);
    void OnDisable() => Session.Unsubscribe<VoiceFrame>(Received);

    // Call this with each piece of sound from the microphone
    public void Say(byte[] sound) =>
        Session.SendPacket(new VoiceFrame { sequence = next++, data = sound });

    void Received(PlayerID sender, VoiceFrame frame)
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
	Session.subscribe(VoiceFrame, _received)


func _exit_tree() -> void:
	Session.unsubscribe(VoiceFrame, _received)


# Call this with each piece of sound from the microphone
func say(sound: PackedByteArray) -> void:
	var frame := VoiceFrame.new()
	frame.sequence = _next
	frame.data = sound
	_next += 1
	Session.send_packet(frame)


func _received(_sender: int, _frame: VoiceFrame) -> void:
	pass # Decode _frame.data and play it
```
{% endtab %}
{% tab title="Godot C#" %}
```csharp
public partial class VoiceChat : Node
{
    ushort _next;

    public override void _EnterTree() => Session.Subscribe<VoiceFrame>(Received);
    public override void _ExitTree() => Session.Unsubscribe<VoiceFrame>(Received);

    // Call this with each piece of sound from the microphone
    public void Say(byte[] sound) =>
        Session.SendPacket(new VoiceFrame { Sequence = _next++, Data = sound });

    void Received(PlayerID sender, VoiceFrame frame)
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

// Call this with each piece of sound from the microphone
export function say(sound: Uint8Array): void {
    const frame = new VoiceFrame();
    frame.sequence = next++;
    frame.data = sound;
    Session.sendPacket(frame);
}

// Call stop() to stop listening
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
	// Call this with each piece of sound from the microphone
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
		Match()->Subscribe<FVoiceFrame>(this, &UVoiceChat::Received);
	}

private:
	uint16 Next = 0;

	UPurrMatch* Match() const { return GetWorld()->GetGameInstance()->GetSubsystem<UPurrMatch>(); }

	void Received(FPlayerID Sender, const FVoiceFrame& Frame)
	{
		// Decode Frame.Data and play it
	}
};
```

In a Blueprint, add **On Voice Frame (Packet)** to an event graph. Send with **Send Packet**, **Send Packet to Player** or **Send Packet to Players**. The structure can be one that you made in the editor, or a C++ one that derives from `FMatchPacket`.
{% endtab %}
{% endtabs %}

You don't get your own packets, and only the types you subscribed to.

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

A packet can hold what [a command can carry](../simulated-code/commands/details.md#what-a-command-can-carry), and also raw bytes, lists of text, and lists inside lists.

You can send an object of the match. The other player gets their own copy of it, or nothing if they can't see it.

| Limit | How much |
|---|---|
| Size of a packet | 512 bytes |
| Packets of one type | 60 a second from each player |
| All packets | 240 a second from each player |

If a packet can't be sent, the call returns `false`, and a warning says why.

## Good to know

* **Packets can be late, lost or in the wrong order.** Number them, as `VoiceFrame` does, and skip the ones that are too old.
* **You can't send one from simulated code.** Every machine runs that code, so each one would send it.
* **Two add-ons can each have a `VoiceFrame`.** They don't get each other's packets.
* **After you change a packet, old and new builds can still play together.** They ignore each other's packets of that type.

## Next

* [Commands](../simulated-code/commands.md): change the match from a button or a menu.
* [Hide information from players](hiding-state.md): keep secrets off other machines.
