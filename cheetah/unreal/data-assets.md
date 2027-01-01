---
description: Read Data Assets and Data Tables in simulated code, and change which one an Actor uses.
---

# Data Assets and Data Tables

Keep your game's numbers in Data Assets or Data Tables, such as a weapon's damage or a level's waves, and read them straight from simulated code. Their values are built into the match, the same on every machine.

## Read a Data Asset

Write the asset as usual. It can have methods, and point to other assets:

{% code title="MachineSpec.h" %}
```cpp
UCLASS(BlueprintType)
class UMachineSpec : public UPrimaryDataAsset
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) float BaseSpeed = 600;
	UPROPERTY(EditAnywhere) TArray<float> Tiers = { 1, 1.5f, 2.25f, 3 };
	UPROPERTY(EditAnywhere) TObjectPtr<UMachineSpec> Next;

	float SpeedAt(int32 Tier) const
	{
		return BaseSpeed * Tiers[FMath::Clamp(Tier, 0, Tiers.Num() - 1)];
	}
};
```
{% endcode %}

Create one with **Add > Miscellaneous > Data Asset** in the Content Browser. Then give a simulated Actor a property for it, and set it in Details:

{% code title="Forge.h" %}
```cpp
UCLASS()
class AForge : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<UMachineSpec> Spec;
	UPROPERTY(EditAnywhere) int32 Tier = 0;
	UPROPERTY() float Speed = 0;

	SIMULATE() void Step()
	{
		if (Spec) Speed = Spec->SpeedAt(Tier);
	}

	COMMAND(WithOwnership) void Upgrade()
	{
		if (Spec && Spec->Next) Spec = Spec->Next;
	}
};
```
{% endcode %}

`Upgrade` changes which asset the forge uses. Every player gets the new one.

In a Blueprint, derive from `PrimaryDataAsset`, add variables, and create assets of it with **Data Asset**.

## Read a Data Table

Keep the name of the row, and find the row when you need it:

{% code title="Hunter.h" %}
```cpp
USTRUCT(BlueprintType)
struct FWeaponRow : public FTableRowBase
{
	GENERATED_BODY()

	UPROPERTY(EditAnywhere) int32 Damage = 5;
	UPROPERTY(EditAnywhere) FName Better;       // the row it upgrades to
};

UCLASS()
class AHunter : public ASimulatedActor
{
	GENERATED_BODY()

public:
	UPROPERTY(EditAnywhere) TObjectPtr<UDataTable> Weapons;
	UPROPERTY(EditAnywhere) FName Weapon = TEXT("Knife");

	COMMAND(WithOwnership) void Upgrade()
	{
		const FWeaponRow* Row =
			Weapons->FindRow<FWeaponRow>(Weapon, TEXT("Upgrade"));
		if (Row && !Row->Better.IsNone()) Weapon = Row->Better;
	}
};
```
{% endcode %}

`GetRow`, `GetAllRows`, `ForeachRow` and `GetRowNames` work too. A Blueprint has **Get Data Table Row**, **Get Data Table Row Names** and **Does Data Table Row Exist**.

## Good to know

* **Assets and rows are read-only in the match.** Changing a value in one gives an error in simulated code. Keep what changes in a property of your Actor, like `Speed` above.
* **An asset can hold** numbers, `bool`, `FString`, vectors, enums, a `USTRUCT`, a `TArray` of those, a `TSubclassOf` of a simulated class, and other Data Assets.
* **Textures and sounds can be in there too**, for a widget or a `VIEW_CALL()` to read.
* **One asset class can derive from another.** Its virtual methods work, and `Cast<UBow>(Weapon)` tells you which one it is.
* **Keep a row's `FName` or an `FDataTableRowHandle`**, not the pointer to it. You can send both in a command. `Held = *Row` keeps a copy that you can change.
* **Changes show while you play.** A value you change in an open asset or table is in the running match when you let go of it.

## Next

* [What a field can hold](../simulated-code/simulated-scripts/field-types.md): numbers, text, lists and other objects.
* [Commands](../simulated-code/commands.md): send a single request to the match.
* [Blueprints](blueprints.md): simulated events and their nodes.
