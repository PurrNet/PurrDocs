---
description: Call a method by its name on every script of an object, with SendMessage, BroadcastMessage and SendMessageUpwards in Unity.
---

# Messages by name

Unity's `SendMessage` calls a method by its name on every script of an object. It works in simulated code too:

```csharp
SendMessage("Heal", 5);              // this object's scripts that have a Heal
other.SendMessage("Heal", 5);        // another object's
BroadcastMessage("Heal", 5);         // this object, and everything under it
SendMessageUpwards("Heal", 5);       // this object, and its parents
```

The methods run right there, on every machine. They can be private, but they have to be on a simulated script.

If no script has the method, you get an error. Add `SendMessageOptions.DontRequireReceiver` where that is fine:

```csharp
SendMessage("Heal", amount, SendMessageOptions.DontRequireReceiver);
```

## Good to know

* **`SendMessage` also reaches an object that is off.** Unity's doesn't. To leave it out, test `other.gameObject.activeInHierarchy`. `BroadcastMessage` and `SendMessageUpwards` do leave out objects that are off.
* **Scripts are called in the order of their files in your project,** not in the order of the components. If two scripts change the same thing, call the methods yourself in the order you want.
* **`BroadcastMessage` and `SendMessageUpwards` go script by script.** Every `Health` on the tree is called, then every `Shield`.
* **A method without a parameter** also gets a message that has a value, as in Unity.

## If you get an error

PCS0504 tells you what to write instead:

| Cause | Fix |
|---|---|
| The name isn't written in the line: `SendMessage(methodName)` | Write it there in quotes, or call the method |
| A plain `MonoBehaviour` has a method of that name | Rename that method |
| The script has two methods of that name | Call the one you mean |
| The method is `static`, or takes several values, a `ref` or an `out` | Call it directly |
| The method is a coroutine | Use `StartCoroutine` |
| The value has another type: `SendMessage("SetSpeed", 5)` for a `float` | Write `5f` |
| It is one of Unity's own messages: `SendMessage("Update")` | Move the code to a method with another name |
| `other?.SendMessage(...)` | `if (other != null) other.SendMessage(...);` |

## Next

* [C# events, UnityEvents and delegates](csharp-events.md): subscribe to what another script does.
* [Events](../simulated-code/events.md): send an event to an object, or to everyone.
