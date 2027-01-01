---
description: Look up every time value of the match, time real seconds in slow motion, and see the limits of the time scale.
---

# The match clock

Read the time from `Match` in simulated code. It is the same on every machine.

{% tabs %}
{% tab title="Unity" %}
| Read | What it is |
|---|---|
| `Match.deltaTime` | Length of a tick in seconds. It follows the time scale, so it is `0` while paused |
| `Match.time` | Seconds the match has run. It follows the time scale |
| `Match.tick` | The number of this tick, counted from `0` |
| `Match.timeScale` | The [time scale](../time-scale.md), which you can also set |
| `Match.timeSinceLevelLoad` | Seconds since the match's [scene last changed](../../world/scene-loads.md) |

You rarely need the others:

| Read | What it is |
|---|---|
| `Match.unscaledDeltaTime`, `Match.unscaledTime` | The same as `deltaTime` and `time`, without the time scale |
| `Match.fixedDeltaTime` | Length of a tick, and of a physics step, whatever the time scale is |
| `Match.fixedTime` | The time of the last physics step |
| `Match.dt`, `Match.t` | Short names for the unscaled length of a tick and the unscaled time |

In physics messages such as `OnCollisionEnter`, and in `FixedUpdate`, `deltaTime` is a whole physics step and `time` is `fixedTime`.

`UnityEngine.Time` in simulated code gives an error (PCS0588), because it differs between machines. A quick fix writes `Match` instead.
{% endtab %}
{% tab title="Godot" %}
| Read | What it is |
|---|---|
| `delta`, in a `#@simulate` function | Length of a tick in seconds. It follows the time scale, so it is `0` while paused. `Match.delta_time` is the same value |
| `Match.time` | Seconds the match has run. It follows the time scale |
| `Match.tick` | The number of this tick, counted from `0` |
| `Match.time_scale` | The [time scale](../time-scale.md), which you can also set |
| `Match.time_since_level_load` | Seconds since the match's [scene last changed](../../world/scene-loads.md) |

You rarely need the others:

| Read | What it is |
|---|---|
| `Match.unscaled_delta_time`, `Match.unscaled_time` | The same as `delta_time` and `time`, without the time scale |
| `Match.fixed_delta_time` | Length of a tick, and of a physics step, whatever the time scale is |
| `Match.fixed_time` | The time of the last physics step |
| `Match.dt`, `Match.t` | Short names for the unscaled length of a tick and the unscaled time |

When two bodies touch, `delta_time` is a whole physics step in your handler, and `time` is `fixed_time`.
{% endtab %}
{% tab title="Godot C#" %}
| Read | What it is |
|---|---|
| `Match.DeltaTime` | Length of a tick in seconds. It follows the time scale, so it is `0` while paused |
| `Match.Time` | Seconds the match has run. It follows the time scale |
| `Match.Tick` | The number of this tick, counted from `0` |
| `Match.TimeScale` | The [time scale](../time-scale.md), which you can also set |
| `Match.TimeSinceLevelLoad` | Seconds since the match's [scene last changed](../../world/scene-loads.md) |

You rarely need the others:

| Read | What it is |
|---|---|
| `Match.UnscaledDeltaTime`, `Match.UnscaledTime` | The same as `DeltaTime` and `Time`, without the time scale |
| `Match.FixedDeltaTime` | Length of a tick, and of a physics step, whatever the time scale is |
| `Match.FixedTime` | The time of the last physics step |
| `Match.Dt`, `Match.T` | Short names for the unscaled length of a tick and the unscaled time |

When two bodies touch, `DeltaTime` is a whole physics step in your handler, and `Time` is `FixedTime`.

`Godot.Time` in simulated code gives an error (PCS0588), because it differs between machines. Read `Match` instead.
{% endtab %}
{% tab title="Three.js" %}
| Read | What it is |
|---|---|
| `Match.deltaTime` | Length of a tick in seconds. It follows the time scale, so it is `0` while paused |
| `Match.time` | Seconds the match has run. It follows the time scale |
| `Match.tick` | The number of this tick, counted from `0` |
| `Match.timeScale` | The [time scale](../time-scale.md), which you can also set |

You rarely need the others:

| Read | What it is |
|---|---|
| `Match.unscaledDeltaTime`, `Match.unscaledTime` | The same as `deltaTime` and `time`, without the time scale |
| `Match.fixedDeltaTime` | Length of a tick, and of a physics step, whatever the time scale is |
| `Match.fixedTime` | The time of the last physics step |
| `Match.dt`, `Match.t` | Short names for the unscaled length of a tick and the unscaled time |

When two bodies touch, `deltaTime` is a whole physics step in your handler, and `time` is `fixedTime`.
{% endtab %}
{% tab title="Unreal" %}
| Read | What it is |
|---|---|
| `Match::DeltaTime()` | Length of a tick in seconds. It follows the time scale, so it is `0` while paused |
| `Match::Time()` | Seconds the match has run. It follows the time scale |
| `Match::Tick()` | The number of this tick, counted from `0` |
| `Match::TimeScale()`, `Match::SetTimeScale(Scale)` | The [time scale](../time-scale.md) |
| `Match::TimeSinceLevelLoad()` | Seconds since the match's [level last changed](../../world/scene-loads.md) |

You rarely need the others:

| Read | What it is |
|---|---|
| `Match::UnscaledDeltaTime()`, `Match::UnscaledTime()` | The same as `DeltaTime` and `Time`, without the time scale |
| `Match::FixedDeltaTime()` | Length of a tick, and of a physics step, whatever the time scale is |
| `Match::FixedTime()` | The time of the last physics step |
| `Match::Dt()`, `Match::T()` | Short names for the unscaled length of a tick and the unscaled time. C++ only |

When two bodies touch, `DeltaTime` is a whole physics step in your handler, and `Time` is `FixedTime`.

In a simulated Blueprint graph, use the nodes under **Cheetah > Match**, such as **Match Delta Time**.

These are for simulated code. In `Tick`, use Unreal's own `DeltaSeconds`. `GetWorldDeltaSeconds` in simulated code gives an error (PUE0002).
{% endtab %}
{% endtabs %}

## Time real seconds in slow motion

Slow motion that lasts three seconds shouldn't last six because the match runs at half speed. Count such a time with the unscaled values:

{% tabs %}
{% tab title="Unity" %}
```csharp
public struct BossDied : IEvent { }

public class SlowMotion : SimulatedIdentity
{
    public float left;

    [On<BossDied>]
    void Begin()
    {
        left = 3;
        Match.timeScale = 0.5f;
    }

    [Simulate]
    void CountDown()
    {
        if (left <= 0) return;
        left -= Match.unscaledDeltaTime;
        if (left <= 0) Match.timeScale = 1;
    }
}
```

In a coroutine, `WaitForSecondsRealtime` does the same.
{% endtab %}
{% tab title="Godot" %}
{% code title="slow_motion.gd" %}
```gdscript
class_name SlowMotion
extends SimulatedIdentity

var left := 0.0


func begin() -> void:
	left = 3.0
	Match.time_scale = 0.5


#@simulate
func _count_down(_delta: float) -> void:
	if left <= 0.0:
		return
	left -= Match.unscaled_delta_time
	if left <= 0.0:
		Match.time_scale = 1.0
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
{% code title="SlowMotion.cs" %}
```csharp
public partial class SlowMotion : SimulatedIdentity
{
    public float Left;

    public void Begin()
    {
        Left = 3;
        Match.TimeScale = 0.5f;
    }

    [Simulate]
    void CountDown()
    {
        if (Left <= 0) return;
        Left -= Match.UnscaledDeltaTime;
        if (Left <= 0) Match.TimeScale = 1;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
{% code title="slow_motion.ts" %}
```ts
import { Match, simulate, Simulated } from "@purrnet/cheetah";

export class SlowMotion extends Simulated {
    left = 0;

    begin() {
        this.left = 3;
        Match.timeScale = 0.5;
    }

    @simulate countDown() {
        if (this.left <= 0) return;
        this.left -= Match.unscaledDeltaTime;
        if (this.left <= 0) Match.timeScale = 1;
    }
}
```
{% endcode %}
{% endtab %}
{% tab title="Unreal" %}
{% code title="SlowMotion.h" %}
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Simulated.h"
#include "SlowMotion.generated.h"

UCLASS()
class ASlowMotion : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY() float Left = 0;

	void Begin()
	{
		Left = 3;
		Match::SetTimeScale(0.5f);
	}

	SIMULATE() void CountDown()
	{
		if (Left <= 0) return;
		Left -= Match::UnscaledDeltaTime();
		if (Left <= 0) Match::SetTimeScale(1);
	}
};
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Limits of the time scale

* **From `0` to `1`.** While the match runs, a value between `1` and `100` becomes `1`.
* **A wrong value is ignored.** That's anything below `0`, above `100` or `NaN`. The scale stays as it was.
* **A wrong constant** in your code gives an error when you build.

## Good to know

* **The time scale is part of the match,** like any simulated field. It is rolled back, and a saved match keeps it.
* **A guest can move a little past a pause.** It had already predicted a few ticks more, so what it shows eases back.
* **A host that freezes loses match time.** After a freeze, the host runs at most eight ticks per update and skips the rest. A freeze of 600 ms at 60 ticks per second skips about 28 ticks. A guest that freezes catches up instead.
