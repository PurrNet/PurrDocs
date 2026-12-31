---
description: "API reference of Cheetah for Godot. What a match can tell your code, and how to hear it."
---

# Events

To learn how to use this, read [Events](../../simulated-code/events.md).

## SimulatedEvents

`class SimulatedEvents extends Node`

Signals of the whole match, not of one node. Extend it in a script and add that script as an autoload (Project Settings > Globals), for example `Events`:

```gdscript
signal round_over(winner: int)            # in events.gd, `extends SimulatedEvents`
Events.round_over.emit(3)                 # in simulated code: sends it to the whole match
#@on(Events.round_over)                   # above a function of a simulated script: runs for each of its nodes
#@on(Events.round_over) @local            # ...on this machine, as predicted
#@on(Events.round_over) @local @verified  # ...on this machine, once the server confirms it
Simulated.local(Events.round_over, _banner)   # in a script that isn't simulated (Simulated.verified: once confirmed)
```

Simulated code can only use its signals. Its fields and functions are local to this machine. See addons/purr/docs/getting-started.md for more.

## Stages

`class Stages extends Object`

Points in a tick to order functions around: the tick itself, the animation step or the physics step.

```gdscript
#@simulate @before(Stages.TICK)
#@simulate @after(Stages.PHYSICS)
#@simulate @after(Stages.ANIMATION)   # before the physics; a bone moved here stays moved for the tick
```

| Constant | What it means |
|---|---|
| `TICK = &"tick"` | The tick's own functions, `_step` among them. |
| `PHYSICS = &"physics"` | The physics step. |

{% version range=">=0.57.0" %}
| Constant | What it means |
|---|---|
| `ANIMATION = &"animation"` | The animation step, before the physics. |
{% endversion %}
