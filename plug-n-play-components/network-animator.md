---
description: Sync an Animator with PurrNet Lion - its parameters, triggers and layer weights.
icon: circle-play
---

# Network Animator

Network Animator syncs an Animator. Each machine plays the animations itself, and only what changes them is sent: parameters, triggers and layer weights.

{% embed url="https://youtu.be/rNtxwYkAVT4" %}

## Add it

1. Add a **Network Animator** to your character (**Add Component > PurrNet > Network Animator**). It takes the Animator on the same object. If yours is on a child, drag it into **Animator**.
2. Leave **Owner Auth** on if the owner controls the character. Turn it off if the server does.

Your code can keep changing floats, bools and integers on the Animator itself. They are synced for you.

## Play a trigger

Triggers are the exception: call them on the Network Animator, or other players don't see them. It has the same methods as an Animator, so you can use it for everything:

```csharp
using PurrNet;
using UnityEngine;

public class PlayerAnimations : NetworkBehaviour
{
    [SerializeField] private NetworkAnimator _animator;
    [SerializeField] private CharacterController _controller;

    private void Update()
    {
        if (!isOwner)
            return;

        _animator.SetFloat("Speed", _controller.velocity.magnitude);

        if (Input.GetButtonDown("Fire1"))
            _animator.SetTrigger("Punch");
    }
}
```

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Animator | The one on this object | The Animator to sync. |
| Owner Auth | On | The owner controls the animations. When off, or when nobody owns the object, the server does. |
| Auto Sync Parameters | On | Syncs parameters and layer weights you change on the Animator itself. Turn it off if you only use the Network Animator. |
| Dont Sync Parameters | Empty | Names of parameters to leave out. |

## Good to know

* **Only the machine in control counts.** Changes made on another one aren't sent.
* **Players who join later** get the current animations.
* **Changing the model.** If you replace the Animator while playing, call `SetAnimator(newAnimator)` on every machine.
* **Parameters driven by a curve** are left out, as each machine works them out itself.

## Next

* [Network Bones](network-bones.md): sync bones that no Animator moves.
* [Network Transform](network-transform.md): sync where the character is.
