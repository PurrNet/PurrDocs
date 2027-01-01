---
description: Draw a curve in the editor, such as how a door eases open, and read it in simulated code or a Blueprint.
---

# Curves

Draw a curve in the editor, and read it in simulated code. Every machine gets the same number. Use one for how hard an engine pulls at each speed, how a door eases open, or how a gun's recoil dies away.

## Read a curve

This turbine gives more power as it heats up, and almost none once it overheats:

{% code title="Turbine.h" %}
```cpp
#pragma once

#include "Curves/CurveFloat.h"
#include "Simulated.h"
#include "Turbine.generated.h"

UCLASS()
class ATurbine : public ASimulatedActor
{
	GENERATED_BODY()

public:
	// Drawn in the Details panel
	UPROPERTY(EditAnywhere) FRuntimeFloatCurve PowerByHeat;
	// A curve asset
	UPROPERTY(EditAnywhere) TObjectPtr<UCurveFloat> WhenOverheated;
	UPROPERTY() float Heat = 0;
	UPROPERTY() float Power = 0;

	SIMULATE() void Run()
	{
		Heat = FMath::Min(Heat + 10 * Match::DeltaTime(), 100.0f);
		if (Heat >= 100 && WhenOverheated)
			Power = WhenOverheated->GetFloatValue(Heat);
		else
			Power = PowerByHeat.GetRichCurveConst()->Eval(Heat);
	}
};
```
{% endcode %}

In a Blueprint, use **Get Float Value**, **Get Vector Value**, **Get Linear Color Value**, **Get Time Range** and **Get Curve Value**.

## Good to know

* **You can't change a curve during the match.** Draw a second one and choose between them, as above.
* **For a curve that plays by itself,** use a [Timeline](blueprints/details.md#wait-with-delay).
* **These curves work:** `UCurveFloat`, `UCurveVector` and `UCurveLinearColor` assets, `FRuntimeFloatCurve`, `FRuntimeVectorCurve`, `FRuntimeCurveLinearColor` and `FRichCurve`.
* **A curve can also be in** a `USTRUCT`, a `TArray` or a [Data Asset](data-assets.md). You can send a curve asset in a [command](../simulated-code/commands.md).

## Next

* [Data Assets and Data Tables](data-assets.md): share one curve between many Actors.
* [Timers and waiting](../simulated-code/waiting-and-timers.md): run something over a few seconds.
