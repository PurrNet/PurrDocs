---
description: by Shelby
---

# Purrdicted Character Controller Events

## Introduction
This guide will follow from the [Purrdicted Character Controller](character-controller-client-side-prediction.md) as well as the [Purrdicted Character Controller Knockback](character-controller-knockback-client-side-prediction.md) guides and will show you how to implement events into your character controller! These events can be adopted from any predicted identity, so the previous guides are not required, but may be helpful context!

## Getting Started
To get started, let's update our old scripts from the previous guides to include events. We will be adding an `OnJump` to our `PredictedCharacterController` and an `OnKnockback` to our `PredictedKnockback`.

## Why Predicted Events?
We will be using the `PredictedEvent` because it allows us to call events safely during simulation and reconciliation. By safely, we mean that the event will be called only once, and not called multiple times during simulation or reconciliation. Under the hood, it predicts immediately for the owner while waiting for verified ticks on other clients, and makes sure replays don't fire it again.

## PredictedCharacterController
The first thing we need to do is declare the event, and optionally, a corresponding action event (note that `Action` requires `using System;`). The reason for the action event is that it allows us to subscribe to the event without having to worry about the predicted event being null. For example, if we had a script that just handled visuals, and we tried to subscribe to the predicted event in `Awake`, we would get a null reference exception because the predicted event is not initialized until `LateAwake`. By using an action event, we can subscribe to the action event in `Awake`, and the action event will be invoked when the predicted event is invoked. It also gives us a cleaner entry point for subscribing to events. For more info, take a look at [Keep simulation replay-safe](../client-side-prediction/best-practices.md#keep-simulation-replay-safe) in best practices!

So, let's add the event and action event to our `PredictedCharacterController`, and then initialize the predicted event in `LateAwake`, and add a listener to the predicted event that invokes the action event:

```csharp
using System;
// ... rest of the using directives remain the same

public class PredictedCharacterController : PredictedIdentity<PredictedCharacterControllerInput, PredictedCharacterControllerState>
{
    public event Action OnJump;
    PredictedEvent _onJump;

    // ... rest of the code remains the same

    protected override void LateAwake()
    {
        _onJump = new PredictedEvent(predictionManager, this);
        _onJump.AddListener(() => OnJump?.Invoke());
    }
}
```

Now that we have this, the last thing we need to do is just invoke the event in our code, for jumping, we can add it where we adjust the Y velocity:
```csharp
protected override void Simulate(PredictedCharacterControllerInput input, ref PredictedCharacterControllerState state, float delta)
{
    // ... rest of the code remains the same

    if (input.Jump && groundedPlayer)
    {
        state.Velocity.y = Mathf.Sqrt(jumpHeight * -2.0f * gravity);
        _onJump?.Invoke();
    }

    // ... rest of the code remains the same
}
```

## PredictedKnockback
Next, we will do the same thing for our `PredictedKnockback` script, except this time we'll pass over a `Vector3` to the event, so that we can pass over the knockback velocity. For example, if you wanted to play an animation, you could use the velocity to determine the strength of the animation or sound.

Let's add the event and action event to our `PredictedKnockback`, and then initialize the predicted event in `LateAwake`, and add a listener to the predicted event that invokes the action event:

```csharp
using System;
// ... rest of the using directives remain the same

public class PredictedKnockback : PredictedIdentity<PredictedKnockbackState>
{
    public event Action<Vector3> OnKnockback;
    PredictedEvent<Vector3> _onKnockback;

    // ... rest of the code remains the same

    protected override void LateAwake()
    {
        _onKnockback = new PredictedEvent<Vector3>(predictionManager, this);
        _onKnockback.AddListener(v => OnKnockback?.Invoke(v));
    }
}
```

Just like `OnJump`, we can add it where we apply the velocity:

```csharp
public class PredictedKnockback : PredictedIdentity<PredictedKnockbackState>
{
    // ... rest of the code remains the same

    [SimulationOnly]
    public void ApplyKnockback(Vector3 velocity)
    {
        currentState.CurrentKnockbackVelocity += velocity;
        _onKnockback?.Invoke(velocity);
    }
}
```


## Subscribing to the Events

To actually hook into the events, it's super easy, and this will illustrate why I think using `event Action` is super handy here (mainly for keeping our visuals away from our simulation code). To get started, let's create a class called `CharacterEffects` and gather references to `PredictedCharacterController` and `PredictedKnockback`:

```csharp
public class CharacterEffects : MonoBehaviour
{
    [SerializeField] PredictedCharacterController characterController;
    [SerializeField] PredictedKnockback knockback;
}
```

Now that we have that, we can subscribe to the events in `Awake`, `Start`, `OnEnable`, etc. For this example, I'll be subscribing and unsubscribing from `OnEnable` and `OnDisable`:

```csharp
public class CharacterEffects : MonoBehaviour
{
    // ... rest of the code remains the same

    void OnEnable()
    {
        characterController.OnJump += OnJump;
        knockback.OnKnockback += OnKnockback;
    }

    void OnDisable()
    {
        characterController.OnJump -= OnJump;
        knockback.OnKnockback -= OnKnockback;
    }

    void OnJump() => Debug.Log("Jump");

    void OnKnockback(Vector3 v) => Debug.Log($"Knockback: {v}");
}
```

## Final Script

Putting it all together, our final script looks like this:

```csharp
using UnityEngine;

public class CharacterEffects : MonoBehaviour
{
    [SerializeField] PredictedCharacterController characterController;
    [SerializeField] PredictedKnockback knockback;

    void OnEnable()
    {
        characterController.OnJump += OnJump;
        knockback.OnKnockback += OnKnockback;
    }

    void OnDisable()
    {
        characterController.OnJump -= OnJump;
        knockback.OnKnockback -= OnKnockback;
    }

    void OnJump()
    {
        Debug.Log("Jump");

        // Play a jump sound

        // Play a jump animation
    }

    private void OnKnockback(Vector3 v)
    {
        Debug.Log($"Knockback: {v}");

        // Play a knockback sound

        // Play a knockback animation
    }
}
```

## Testing
1. Add `CharacterEffects` to our Player prefab from the previous guides.
2. Assign the `PredictedCharacterController` and `PredictedKnockback`.
3. Run the scene and confirm you see the logs!

## Conclusion
Congratulations! You (hopefully) have a Character Controller that can now play audio, play effects, or debug logs during predicted events! Fire up a client and use the [PurrTransport](../systems-and-modules/transports/purr-transport.md) and try it out with real world latency!

Some further resources to look into would be [PredictedEventMode](../client-side-prediction/multi-identity-interactions.md#verified-only-events-and-view-mode-dev-branch), as this can be handy in certain situations!

If you have any questions, feel free to ask in the [Discord server](https://discord.gg/HnNKdkq9ta)!