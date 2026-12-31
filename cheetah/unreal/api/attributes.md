---
description: "API reference of Cheetah for Unreal. What marks a method or a field for the match."
---

# Macros

To learn how to use this, read [Simulated scripts](../../simulated-code/simulated-scripts.md), [Commands: changing the match from UI](../../simulated-code/commands.md) or [Showing the match on screen](../../simulated-code/views.md).

## COMMAND

`COMMAND(...)`

What a player asks of the match, and who may: COMMAND(WithOwnership), the Actor's owner; COMMAND(WithSender), whoever its first parameter says. COMMAND(WithOwnership, Secret) keeps it on the server: no other player gets what it was sent with, even one who sees the Actor. They get its results, of what they can see. In a game that hides nothing Secret changes nothing.

## ON

`ON(...)`

When the match says it: ON(Spawned), ON(Damage) for a USTRUCT FDamage that derives from FMatchEvent.

## ON_CHANGED

`ON_CHANGED(...)`

When a UPROPERTY of the class changed, after everything else in the tick: ON_CHANGED(Hp) void Weaken(int32 Was). It takes nothing, what it was, or that and what it is: (int32 Was, int32 Now). This machine's own way to hear it: ON_CHANGED(Hp, Local, Verified) UFUNCTION() void ShowHp(int32 Was).

## SIMULATE

`SIMULATE(...)`

Each tick of the match: SIMULATE(), SIMULATE(WithOwner), SIMULATE(After = Method), SIMULATE(Before = Method). It takes nothing, or the input its Actor's player set: SIMULATE(WithOwner) void Move(const FAim& In). FMatchInput says how.

## VIEW_CALL

`VIEW_CALL(...)`

A method of this machine's that simulated code calls: VIEW_CALL() UFUNCTION() void PlayHit(int32 Amount). The call is sent with the tick, and each machine runs the method after it, once, with what it was handed: a sound, an effect, an animation. VIEW_CALL(Verified) waits for the server.
