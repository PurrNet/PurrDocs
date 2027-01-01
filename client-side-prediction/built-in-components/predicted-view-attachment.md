---
version: ">=1.5.0-beta.25"
description: Show one object's graphics in another object's hand, or at any other point that moves with an animation.
---

# Predicted View Attachment

`PredictedViewAttachment` makes the graphics of one object follow a point in the graphics of another, such as a sword in an animated hand. It only changes what you see. The simulation knows nothing about it.

## Set it up

1. The item needs a [Predicted Transform](predicted-transform.md) with **Graphics** set.
2. Add **PurrDiction > Predicted View Attachment** next to it.
3. **Position Offset** and **Rotation Offset** place the item in the hand. Leave **Anchor** empty if nobody holds it at the start.

## Attach it

Do it in `UpdateView`, from what the state says:

```csharp
public class HeldItem : PredictedIdentity<HeldItemState>
{
    [SerializeField] private PredictedViewAttachment attachment;

    protected override void UpdateView(
        HeldItemState view, HeldItemState? verified)
    {
        if (hierarchy.TryGetComponent(view.holder, out PlayerView player))
        {
            if (attachment.anchor != player.itemHold)
                attachment.Attach(player.itemHold);
        }
        else if (attachment.isAttached)
        {
            attachment.Detach();
        }
    }
}

public struct HeldItemState : IPredictedData<HeldItemState>
{
    public PredictedObjectID? holder;
    public void Dispose() { }
}
```

`PlayerView` is your own script on the player, with an `itemHold` transform.

## Good to know

* **Detaching jumps to the item's real place.** Add a [Predicted Parent](predicted-parent.md) as well, so the item itself travels with its holder and the jump is small.
* **It detaches on its own** when the hand is destroyed.
* **Call `Apply()`** if something moves the hand after `LateUpdate`, such as your own IK.
* **`Attach` can take the offsets too:** `Attach(hand, position, rotation)`.
* **Scale is ignored.** The item keeps its own.

## Next

* [Predicted Parent](predicted-parent.md): attach the object itself, for everyone.
* [Views and interpolation](../views-and-interpolation.md): when `UpdateView` runs, and what to do in it.
