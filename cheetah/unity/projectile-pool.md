---
description: Keep a fixed number of projectiles in the scene and reuse them, instead of spawning new ones.
---

# Reuse projectiles

Instead of spawning and destroying projectiles, you can keep a few in the scene and reuse them. This gun has eight balls:

1. Place eight `Shot` objects in the scene.
2. Give each one a dynamic `PurrRigidbody2D` with **Simulated** off and gravity scale zero.
3. Give each one a circle collider with a bouncy material.
4. Assign the eight shots to the gun's `pool` in the Inspector.
5. Give the gun to its player with `GiveOwnership`.

The gun fires the first shot that isn't in use:

```csharp
public class GalleryGun : SimulatedIdentity
{
    public Shot[] pool;
    public int ammo = 12;
    public int cooldown;

    void Fire(Vector2 origin, Vector2 velocity)
    {
        if (ammo <= 0 || cooldown > 0) return;
        for (int i = 0; i < pool.Length; i++)
        {
            var shot = pool[i];
            if (shot == null) continue;
            if (shot.active) continue;
            shot.Launch(origin, velocity);
            ammo--;
            cooldown = 6;
            return;
        }
        // All eight are busy. Leave ammo and cooldown alone.
    }

    [Simulate]
    void TickGun()
    {
        if (cooldown > 0) cooldown--;
        if (Input.GetKeyDown(KeyCode.Space)) Fire(Vector2.zero, Vector2.up * 10f);
    }
}
```

Each shot tracks its own flight and hit count:

```csharp
public class Shot : SimulatedIdentity
{
    public bool active;
    public int hits;

    public void Launch(Vector2 origin, Vector2 velocity)
    {
        var body = GetComponent<PurrRigidbody2D>();
        body.simulated = true;
        body.position = origin;
        body.linearVelocity = velocity;
        hits = 0;
        active = true;
    }

    [On<Events.Touched2D>]
    void OnCollisionEnter2D(Collision2D collision)
    {
        if (!active) return;
        hits++;
        if (hits >= 4) Recycle();
    }

    public void Recycle()
    {
        active = false;
        var body = GetComponent<PurrRigidbody2D>();
        body.linearVelocity = Vector2.zero;
        body.angularVelocity = 0f;
        body.simulated = false;
    }
}
```

- Call `Recycle()` when a target scores, when the shot expires, and on every shot when the round resets.
- In a `[View]` method, set the sprite's visibility from `active`. Turning off the physics alone leaves the sprite visible.
- The gun reads and changes shots through a reference, which runs on one thread (PCS0902). So a shot already taken this tick can't be handed out twice.

To test a rebound:

1. Fire left at a vertical rail, with room for the ball to bounce back.
2. Wait for `hits` to increase.
3. Wait more ticks for the body's `linearVelocity.x` to become positive, and only then recycle the shot.

Give each wait a deadline. The collision message can be visible before the new velocity, and its `relativeVelocity` describes the approach (see [2D physics](../world/physics-2d/README.md)).

## Next

* [Spawning objects](../simulated-code/spawning.md): spawn and destroy instead.
* [Turn objects on and off](turning-objects-off.md): make a pool with `SetActive`.
