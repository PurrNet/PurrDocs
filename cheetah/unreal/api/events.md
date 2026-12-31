---
description: "API reference of Cheetah for Unreal. What a match can tell your code, and how to hear it."
---

# Events

To learn how to use this, read [Events](../../simulated-code/events.md).

## FMatchEvent

`struct FMatchEvent`

What an event of the match derives from.

{% version range=">=0.37.0" %}
## FConstraintBroken

`struct FConstraintBroken : FMatchEvent`

ON(ConstraintBroken): a Physics Constraint that held this Actor broke, as its Linear or Angular Breakable says. Both of the two it held hear of it.

| Property | What it is |
|---|---|
| `TObjectPtr<ASimulatedActor> Other` | What it was held to. Nothing where that is the level's own, or is gone. |
| `FVector Force` | What the constraint held this Actor by in the step it broke in, in the units of its Linear Break Threshold. |
| `FVector Torque` | What the constraint held this Actor by in the step it broke in, in the units of its Angular Break Threshold. |
{% endversion %}

## FHit

`struct FHit : FMatchEvent`

ON(Hit): this Actor's body met another's faster than 1 m a second, each tick they go on meeting that fast.

| Property | What it is |
|---|---|
| `TObjectPtr<ASimulatedActor> Other` | Nothing where it's scenery, or is gone. |
| `FVector ImpactPoint` | Where they met, in the world. |
| `FVector ImpactNormal` | The way this Actor was pushed, from the other towards it. |
| `float Speed` | How fast they closed on each other there, in centimeters a second. |

## FParted

`struct FParted : FMatchEvent`

ON(Parted): they stopped touching.

| Property | What it is |
|---|---|
| `TObjectPtr<ASimulatedActor> Other` | Nothing where it's scenery, or is gone. |
| `bool bSensor` | One of the two overlaps, and stopped nothing. |

## FTouched

`struct FTouched : FMatchEvent`

ON(Touched): this Actor's collision started touching another's, or one that overlaps was entered.

| Property | What it is |
|---|---|
| `TObjectPtr<ASimulatedActor> Other` | Nothing where it's scenery. |
| `bool bSensor` | One of the two overlaps, and stops nothing. |
