---
description: Point to an object that may spawn later or live in another scene with a SyncLazyRef.
---

# SyncLazyRef

A SyncLazyRef points to a networked object, even if some players don't have that object yet. Once it spawns or its scene loads for them, the reference fills in. Use it for objects in other scenes, and for objects that players may not see yet.

## Point to an object

`T` is `NetworkIdentity` or any script that inherits from it:

```csharp
private SyncLazyRef<Vehicle> vehicle = new();

protected override void OnSpawned()
{
    vehicle.onChanged += OnVehicleChanged;
}

// Call this on the server
private void Enter(Vehicle target)
{
    vehicle.value = target;
}

private void OnVehicleChanged(Vehicle before, Vehicle now)
{
    if (now)
        Debug.Log($"Now in {now.name}");
    else
        Debug.Log("No vehicle, or it isn't here yet");
}
```

Set it to `null` to clear it for everyone.

## Good to know

* **The object has to be spawned when you set it.** Otherwise you get an error, and nothing changes.
* **When the object despawns, the reference becomes `null`.** If the object comes back, the reference fills in again. `onChanged` runs both times.
* **The object needs to be a `T`.** If it isn't, the reference is `null` and an error is logged.
* **The owner can set it instead.** Use `new(ownerAuth: true)`.

## Next

* [SyncVar](syncvar.md): a value, or a reference to an object that everyone has.
* [Scene Management](../../scene-module.md): load scenes for all players or for some.
* [Network Visibility](../../network-manager/network-visibility/README.md): choose which players see an object.
