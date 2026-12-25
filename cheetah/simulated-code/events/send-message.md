---
description: Call a method by its name on every script of an object, with SendMessage, BroadcastMessage and SendMessageUpwards in Unity.
---

# Messages by name

`SendMessage` calls a method by its name on every script of an object that has one. It is a Unity feature, and it works in simulated code too.

{% tabs %}
{% tab title="Godot" %}
{% hint style="info" %}
This page is for Unity. In Godot, call the method through a reference, or send an [event](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Godot C#" %}
{% hint style="info" %}
This page is for Unity. In Godot C#, call the method through a reference, or send an [event](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Three.js" %}
{% hint style="info" %}
This page is for Unity. In Three.js, call the method through a reference, or send an [event](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Unreal" %}
{% hint style="info" %}
This page is for Unity. In Unreal, call the method through a pointer to the Actor, or send an [event](../events.md).
{% endhint %}
{% endtab %}

{% tab title="Unity" %}
## Send a message to one object

```csharp
SendMessage("Heal", 5);                                              // this object's scripts with a Heal
other.SendMessage("OnHit");                                          // another object's
SendMessage("Heal", amount, SendMessageOptions.DontRequireReceiver); // fine where no script has one
```

Suppose your scripts `Health` and `Shield` both have a `Heal`. The first line then does the same as these:

```csharp
if (TryGetComponent(out Health health)) health.Heal(5);
if (TryGetComponent(out Shield shield)) shield.Heal(5);
```

- Write the method's name directly in the line, as text in quotes. Cheetah finds the scripts that have it when it compiles your game.
- The methods run right there, inside the match, on every machine.
- If no script has the method, the line gives an error. Add `SendMessageOptions.DontRequireReceiver` if that is fine.

## Send it to children or parents

- `BroadcastMessage("Heal", 5)` sends to the object and every object under it.
- `SendMessageUpwards("Heal", 5)` sends to the object and each one above it: its parent, its parent's parent, and so on.

They do the same as these loops:

```csharp
foreach (var health in GetComponentsInChildren<Health>()) health.Heal(5);   // BroadcastMessage
foreach (var shield in GetComponentsInChildren<Shield>()) shield.Heal(5);
foreach (var health in GetComponentsInParent<Health>()) health.Heal(5);     // SendMessageUpwards
```

## Details

### Which methods hear it

- The method can be private or public. It must be on a simulated script of your game.
- It must take the value's type, or take nothing. As in Unity, a method that takes nothing also hears a message with a value.
- If the method overrides another, the version of the object's own class runs.
- The value is worked out once, before any script hears it. That happens even when no script does, as in Unity.

### The order

Unity calls the scripts in the order of the object's components. The match calls them in the order of their files in your project (by path).

`BroadcastMessage` and `SendMessageUpwards` also differ. The match goes script by script, and for each script through the objects in Unity's order:

- **Going down**: the object, then each child and what is under it, in the Hierarchy's order.
- **Going up**: the object, then each one above.

Unity goes object by object instead. With `Health` and `Shield` on one tree, Unity calls the root's Health, then a child's Health and Shield, and so on. The match calls every Health, then every Shield.

The order matters only when two scripts that hear the message change the same thing. In that case, write the calls or the loops yourself, in the order you want.

### Objects that are off

- **`SendMessage` still reaches an object that is off, and a disabled script.** Unity doesn't send to an object that is off. The match turns objects on and off at the end of the tick, so a message sent right after `SetActive(true)` would otherwise be lost.
- To leave out an object that is off, test it: `if (other.gameObject.activeInHierarchy)`.
- **`BroadcastMessage` and `SendMessageUpwards` leave out an object that is off**, as Unity does. Going down, they also leave out what is under it.

### What it costs

A message costs the same as the calls written by hand. A message to the object's own scripts keeps the method on one thread, like a `TryGetComponent` in the middle of a method. A hint (PCS0901) tells you about it, and how to spread the work over threads.

## If you get an error

These give an error (PCS0504) that tells you what to write instead. The same cases apply to all three methods.

| Cause | Fix |
|---|---|
| A name worked out while the game runs: `SendMessage(methodName)` | Write the name, or the call itself |
| A plain `MonoBehaviour` has a method of that name. The match can't call plain C# | Give it another name, or send the message from plain C# |
| Two methods of that name in one script | Call the one you mean |
| The method is `static`, takes more than one value, or has a `ref` or `out` parameter | Call it directly |
| The method is a coroutine | Start it with `StartCoroutine` |
| The value has another type than the method takes: `SendMessage("SetSpeed", 5)` to `SetSpeed(float speed)` | Write it as that type: `5f` |
| One of Unity's own messages: `SendMessage("Update")` | Put the code in a method with a name of its own |
| `other?.SendMessage(...)` | Write the test: `if (other != null) other.SendMessage(...);` |

## Next

- [C# events, UnityEvents and delegates](csharp-events.md): events and listeners between simulated scripts.
- [Events](../events.md): Cheetah's own events.
{% endtab %}
{% endtabs %}
