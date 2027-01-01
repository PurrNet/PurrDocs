---
description: Keep a fixed number of projectiles in the scene and reuse them, instead of spawning new ones.
---

# Reuse projectiles

Instead of spawning and destroying projectiles, you can place a few in the scene and reuse them. This gun has eight bouncing balls.

## Set up the scene

1. Place eight `Shot` objects in the scene.
2. Give each one a dynamic `PurrRigidbody2D` with **Simulated** off and gravity scale zero, and a circle collider with a bouncy material.
3. Assign the eight shots to the gun's `pool` in the Inspector.
4. Give the gun to its player with `GiveOwnership`.

## Fire a free shot

The gun fires the first shot that isn't in use:

{% code title="GalleryGun.cs" %}
```csharp
public class GalleryGun : SimulatedIdentity
{
    public Shot[] pool;
    public int ammo = 12;
    public int cooldown;

    void Fire(Vector2 origin, Vector2 velocity)
    {
        if (ammo <= 0 || cooldown > 0) return;
        foreach (Shot shot in pool)
        {
            if (shot == null || shot.active) continue;
            shot.Launch(origin, velocity);
            ammo--;
            cooldown = 6;
            return;
        }
    }

    [Simulate]
    void TickGun()
    {
        if (cooldown > 0) cooldown--;
        if (Input.GetKeyDown(KeyCode.Space))
            Fire(transform.position, Vector2.up * 10f);
    }
}
```
{% endcode %}

## Return a shot after some hits

Each shot counts its hits, and leaves the physics after the fourth:

{% code title="Shot.cs" %}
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
{% endcode %}

## Good to know

* **Hide a shot that isn't in use.** Turning off the physics leaves the sprite visible, so set its visibility from `active` in a `[View]` method.
* **Call `Recycle()` in every case that ends a shot:** when a target scores, when the shot has flown too long, and on all shots when the round restarts.
* **Two guns can share a pool.** Shots are taken one after another, so none is given out twice in a tick.
* **A shot's new velocity after a bounce can come later than the collision message.** In a test, wait for the velocity too. The message's `relativeVelocity` is the one before the bounce.

## Next

* [Spawn objects](../simulated-code/spawning.md): spawn and destroy instead.
* [Turn objects on and off](turning-objects-off.md): make a pool with `SetActive`.
* [2D physics](../world/physics-2d/README.md): bodies that move the same on every machine.
