---
description: SendMessage, BroadcastMessage and SendMessageUpwards in simulated Unity scripts, and how they differ from Unity's.
---

# Messages by name

`SendMessage` and its relatives call a method by its name on every script of an object. This page covers how they work
in simulated code.

{% tabs %}
{% tab title="Godot" %}
{% hint style="info" %}
This page is for Unity. In Godot, call the method through a reference, or send one of the match's
[events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Godot C#" %}
{% hint style="info" %}
This page is for Unity. In Godot C#, call the method through a reference, or send one of the match's
[events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Three.js" %}
{% hint style="info" %}
This page is for Unity. In Three.js, call the method through a reference, or send one of the match's
[events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
This page is for Unity. In Unreal, call the method through a pointer to the Actor, or send one of the match's
[events](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Unity" %}
`SendMessage("Heal", amount)` calls the method named `Heal` on each script of the object that has one, as in Unity.
In your simulated code, write the name directly in the line. The scripts that have such a method are then known when
your game is compiled, and the message calls each of them that the object has, right there, inside the match.

```csharp
SendMessage("Heal", 5);                                              // this object's scripts with a Heal
other.SendMessage("OnHit");                                          // another object's
SendMessage("Heal", amount, SendMessageOptions.DontRequireReceiver); // fine where no script has one
```

For a game whose scripts `Health` and `Shield` both have a `Heal`, the first line does what these lines would do:

```csharp
if (TryGetComponent(out Health health)) health.Heal(5);
if (TryGetComponent(out Shield shield)) shield.Heal(5);
```

## How it behaves

- **Which methods hear it**: the method of that name on each simulated script of your game, private or public, that
  takes the value's type, or takes nothing. (A method that takes nothing hears a message with a value, as in Unity.) A
  method that overrides another hears it as the one it overrides, with the body of the object's own class.
- **The order**: the scripts are called in the order of their files in your project (by path), whereas Unity calls them
  in the order of the object's components. This only matters where two scripts on one object both hear the message and
  change the same thing. In that case, call them yourself in the order you want.
- **The value** is worked out once, before any script hears it, and also when none does, as in Unity.
- **An object that is off, and a disabled script, still hear it.** Unity sends no message to an object that is off, but
  the match turns objects on and off at the end of the tick, so a message sent right after `SetActive(true)`, which
  Unity delivers, would otherwise be lost. To leave out an object that is off, test it:
  `if (other.gameObject.activeInHierarchy)`.
- **When no script hears it**: with `SendMessageOptions.DontRequireReceiver`, nothing is called, as in Unity. Without
  it, the line is refused, just as Unity would log an error each time it is sent.
- **What it costs**: the same as the calls written by hand. A message to the object's own scripts, like a
  `TryGetComponent` in the middle of a method, keeps the method on one thread. A hint (PCS0901) tells you so, and how
  to keep the work spread over threads.

## What is refused

Each of these is refused, with what to write instead (PCS0504):

- **A name worked out while the game runs** (`SendMessage(methodName)`): write the name, or the call itself.
- **A method of that name in a plain `MonoBehaviour`**: the match can't call plain C#. Give it another name, or send
  the message from plain C#.
- **Two methods of that name in one script**, a `static` one, a coroutine (start it with `StartCoroutine`), or one that
  takes more than one value, or a `ref` or `out` parameter: call the one you mean.
- **A value of a different type than the method takes** (`SendMessage("SetSpeed", 5)` to `SetSpeed(float speed)`):
  write it as that type, `5f`.
- **One of Unity's own messages** (`SendMessage("Update")`): put what it does in a method with a name of its own.
- **`other?.SendMessage(...)`**: write the test out, `if (other != null) other.SendMessage(...);`.

## To what is under the object, or above it

`BroadcastMessage("Heal", 5)` sends the message to the object and every object under it. `SendMessageUpwards("Heal", 5)`
sends it to the object and each one above it: its parent, its parent's parent, and so on. The same rules hold, and
each script that hears it is called on each of those objects that has it, as these lines would do:

```csharp
foreach (var health in GetComponentsInChildren<Health>()) health.Heal(5);   // BroadcastMessage
foreach (var shield in GetComponentsInChildren<Shield>()) shield.Heal(5);
foreach (var health in GetComponentsInParent<Health>()) health.Heal(5);     // SendMessageUpwards
```

- **The order**: script by script, in the order of their files, and for each script its objects in Unity's order
  (going down: the object, then each child and what is under it, in the Hierarchy's order; going up: the object, then
  each one above). Unity goes object by object instead, calling each object's scripts before the next object's. With
  `Health` and `Shield` on one tree, Unity calls the root's Health, then a child's Health and Shield, and so on; the
  match calls every Health, then every Shield. This only matters where two scripts that hear it change the same thing.
  In that case, write the loops yourself in the order you want.
- **An object that is off** is left out, the way `GetComponentsInChildren` and `GetComponentsInParent` leave it out
  (and, going down, what is under it), and the way Unity leaves it out. (`SendMessage` to the object alone still
  reaches it, as described above.)
- **Refused** in the same cases as `SendMessage`, with the loop to write in place of the `TryGetComponent`.

## What to read next

- [C# events, UnityEvents and delegates](csharp-events.md): events and listeners between simulated scripts.
- [Events](../events.md): the match's own events.
{% endtab %}
{% endtabs %}
