---
description: In Unity, Instantiate can spawn an object in the match or show an effect. How Cheetah tells them apart.
---

# Spawn or effect?

In Unity, you use `Instantiate` both to [spawn objects in the match](../spawning.md) and to show [effects](../effects.md). This page explains how Cheetah tells them apart.

{% tabs %}
{% tab title="Godot" %}
{% hint style="info" %}
This page is for Unity. In Godot, simulated nodes are spawned as in [Spawning objects](../spawning.md), and effects are shown as in [Effects and sounds](../effects.md).
{% endhint %}
{% endtab %}

{% tab title="Godot C#" %}
{% hint style="info" %}
This page is for Unity. In Godot C#, simulated nodes are spawned as in [Spawning objects](../spawning.md), and effects are shown as in [Effects and sounds](../effects.md).
{% endhint %}
{% endtab %}

{% tab title="Three.js" %}
{% hint style="info" %}
This page is for Unity. In Three.js, simulated objects are spawned as in [Spawning objects](../spawning.md), and effects are shown as in [Effects and sounds](../effects.md).
{% endhint %}
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
This page is for Unity. In Unreal, simulated Actors are spawned as in [Spawning objects](../spawning.md), and effects are shown as in [Effects and sounds](../effects.md).
{% endhint %}
{% endtab %}

{% tab title="Unity" %}
## Say which one you want

You rarely have to think about it if you follow two rules:

| You want | Write |
|---|---|
| An object in the match | Give the field the type of your class: `public Bullet bullet;` |
| An effect | Put the line in a View: `View(() => Instantiate(hitEffect, ...));` |

If you forget the `View` and Cheetah sees that the line is an effect, you get an error. Your IDE's quick fix wraps it for you.

## Let the Inspector decide

A `GameObject` field can hold either kind. This gun can shoot bullets, or only show a flash:

```csharp
public partial class Gun : SimulatedIdentity
{
    public GameObject shot;
    public int ticks;

    [Simulate]
    void Fire()
    {
        ticks += 1;
        if (ticks % 30 != 0 || shot == null) return;
        var made = Instantiate(shot, transform.position, transform.rotation);
        Destroy(made, 1f);
    }
}
```

| `shot` holds | What happens |
|---|---|
| A prefab with a simulated class | It spawns in the match, and is destroyed after one second |
| A prefab without one, such as particles | Each screen shows it as an effect for one second |
| Nothing | `shot == null` is true, as usual |

Each gun can hold a different kind. Your IDE marks the line with PCS0924, so you know that the Inspector decides.

This only works if the code does things that both kinds can do:

* Spawn it, also as a child of this object: `Instantiate(shot, transform)`.
* Set its position, rotation or scale on the next lines.
* Destroy it on the next lines, right away or after a delay.
* Check that the field is set: `if (shot == null) return;`.

## When it is always a spawn

* The field's type is a simulated class: `public Bullet shot;`.
* You store the result, or pass it to another method: `lastShot = Instantiate(shot);`.
* You use something simulated on the result: `Instantiate(shot).GetComponent<Bullet>()`.
* You spawn it as a child of another object: `Instantiate(crate, hold)`.
* Another line uses the field: `other = shot;`.
* The class isn't `partial`.

## When it is always an effect

* The field's type is a Unity component: `public ParticleSystem shot;`.
* You use something of Unity's on the result: `made.GetComponent<ParticleSystem>().Play()`.

## If you get an error

| What happened | Fix |
|---|---|
| The field of an effect holds a simulated prefab | Give the field the type of the class on the prefab: `public Enemy enemyPrefab;` |
| The field of a spawn holds a prefab without a simulated class | Show it as an effect, in a View |
| The field holds a simulated object from the scene | Use a prefab |
| `if (hitEffect == null) return;` before an effect | Check it inside the View: `View(() => { if (hitEffect != null) Instantiate(hitEffect); });` |
| You spawn an element of a list or an array: `Instantiate(hitEffects[i])` | Store the prefab in a field of its own |
{% endtab %}
{% endtabs %}
