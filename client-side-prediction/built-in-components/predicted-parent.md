---
description: Attach a predicted object to another one while the game runs, on every client.
---

# Predicted Parent

Add `PredictedParent` to an object whose parent changes during the game, such as a pickup in a hand or a passenger in a car. Without it, a new parent only counts on the machine that set it, and PurrDiction logs a warning.

## Pick something up

Set the parent in `Simulate`, as you would in Unity:

```csharp
public struct PickupState : IPredictedData<PickupState>
{
    public PredictedObjectID? holder;
    public void Dispose() { }
}

public class Pickup : PredictedIdentity<PickupState>
{
    protected override void Simulate(ref PickupState state, float delta)
    {
        if (hierarchy.TryGetGameObject(state.holder, out var holder))
            transform.SetParent(holder.transform);
        else
            transform.SetParent(null);
    }
}
```

The new parent reaches every client, including players who join later, and a correction can undo it.

To create an object that is attached from the start, pass the parent to [`Create`](../predicted-hierarchy/details.md#create-an-object-under-a-parent).

## Good to know

* **The parent must be a predicted object.** If you attach to a plain child, such as a hand bone, other machines use the nearest predicted object above it. A [Predicted View Attachment](predicted-view-attachment.md) shows the item in the hand itself.
* **Make a carried rigidbody kinematic.** A body that physics moves doesn't follow its parent.
* **Give the parent an even scale.** Smoothing ignores scale, so the child's graphics drift under a stretched parent.
* **Deleting follows the new parent.** A piece you moved away survives when its old object is deleted. An object of another prefab is detached and stays when its new parent is deleted.
* **Call `RefreshParentLink()`** if you move a plain object that sits between the child and its predicted parent.
* **Add it only where the parent changes.** It costs a little state on each object.

## Next

* [Predicted View Attachment](predicted-view-attachment.md): show the item exactly in the hand, animation included.
* [Predicted object references](../predicted-object-references.md): how to store who holds it.
