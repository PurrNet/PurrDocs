---
description: Use raycasts and overlaps in Simulate so they work in every scene, in 3D and 2D.
---

# Raycasts and overlaps

`Physics.Raycast` and the other static queries only look in Unity's default physics scene. A scene you loaded with its [own physics](../scenes.md#load-a-scene) isn't in it, so they find nothing there. Ask your own scene instead. That works in every scene.

## In 3D

```csharp
[SerializeField] private LayerMask groundMask;
private readonly Collider[] hits = new Collider[16];

protected override void Simulate(
    MoveInput input, ref MoveState state, float delta)
{
    var physics = gameObject.scene.GetPhysicsScene();

    state.grounded = physics.Raycast(
        transform.position, Vector3.down, 1.1f, groundMask);

    int count = physics.OverlapSphere(
        transform.position, 2f, hits, ~0, QueryTriggerInteraction.Ignore);
    for (int i = 0; i < count; i++)
    {
        if (hits[i].transform.IsChildOf(transform))
            continue; // the player's own collider

        // Use hits[i]
    }
}
```

## In 2D

```csharp
[SerializeField] private LayerMask groundMask;
private readonly Collider2D[] hits = new Collider2D[16];

protected override void Simulate(
    MoveInput input, ref MoveState state, float delta)
{
    var physics = gameObject.scene.GetPhysicsScene2D();

    state.grounded = physics.Raycast(
        transform.position, Vector2.down, 1.1f, groundMask);

    int count = physics.OverlapCircle(transform.position, 2f, hits);
    for (int i = 0; i < count; i++)
    {
        if (hits[i].transform.IsChildOf(transform))
            continue; // the player's own collider

        // Use hits[i]
    }
}
```

## Good to know

* **Give the ground its own layer.** In 2D, a raycast that starts inside the player hits the player, who then counts as grounded in midair.
* **An overlap also finds the player's own collider.** Skip it in the loop, or leave the player's layer out of the mask.
* **Keep the array in a field.** It is filled again each time. What doesn't fit in it is left out, so make it large enough.

## Next

* [Lag compensation](../lag-compensation.md): check a shot against what the shooter saw.
* [Predicted Rigidbody](../built-in-components/predicted-rigidbody-2d-and-3d.md): get an event when something touches your object.
