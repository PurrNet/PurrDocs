---
description: >-
  Every method you can override in a predicted script, what it is for, and the
  order PurrDiction calls them in.
---

# Execution order

A page to look things up in: which method runs when, on which machine, and how often. New to PurrDiction? Read [how it works](overview.md) first.

## One tick

The server and every client run the same steps, each tick:

```mermaid
flowchart LR
  A["Read input"] --> B["Save state"]
  B --> C["Simulate"]
  C --> D["Physics"]
  D --> E["LateSimulate"]
  E --> F["Send"]
  F --> G["PostSimulate"]
```

Each step runs for all objects before the next one starts. So in `LateSimulate`, every object has moved and physics has run.

## When the server's result arrives

A client applies new updates once per frame, before it draws:

1. It restores the server's state for the last verified tick (**rollback**).
2. It simulates the newly verified ticks with the inputs the server used.
3. It simulates every tick after that again, up to the present, with its own saved inputs (**replay**).
4. The difference is blended away in the view.

Steps 2 and 3 run `Simulate`, physics, `LateSimulate` and `PostSimulate` like any other tick. Input isn't read again. [Prediction policies](prediction-policies.md) other than `FullPrediction` leave some of these steps out.

## Every frame

`UpdateInput` runs for the objects you control. Then `UpdateView` runs for all objects, and after that `LateUpdateView` for all objects. Set **Update View Mode** on the Prediction Manager to run both view methods in Unity's `LateUpdate` instead. They run on clients and hosts, not on a dedicated server.

## Methods for spawning

| Method | When it runs |
| --- | --- |
| `LateAwake()` | On every spawn, on every machine. For references, events and [modules](predicted-modules/README.md). |
| `GetInitialState()` | Right after `LateAwake`. Returns the first state. |
| `SimulationStart()` | Before the first `Simulate`. A client that joins later skips it. See [where setup code goes](predicted-identities.md#put-setup-code-in-the-right-place). |
| `OnPreSetup()` | Before the object gets its ID and its owner. Rarely needed. |
| `Destroyed()` | When the object is deleted or goes back to the pool. |
| `OnAddedToPool()`, `OnRemovedFromPool()` | When a pooled object is put away and used again. |
| `ResetState()` | When a pooled object is prepared for its next use. Clear your own fields here and call `base.ResetState()`. |

## Methods for input

Only in `PredictedIdentity<INPUT, STATE>`. See [input handling](input-handling.md).

| Method | When it runs |
| --- | --- |
| `UpdateInput(ref INPUT)` | Every frame, for the objects you control. Collect key presses here. |
| `GetFinalInput(ref INPUT)` | Once per tick, for the objects you control. |
| `SanitizeInput(ref INPUT)` | Right after `GetFinalInput`, and again on the server. |
| `ModifyExtrapolatedInput(ref INPUT)` | When an old input is used for a tick without one. |
| `GetDefaultInput()` | When there is no input to use. Returns `default` unless you override it. |

## Methods for simulation

| Method | When it runs |
| --- | --- |
| `Simulate(...)` | Every tick, and again on replays. |
| `LateSimulate(...)` | After `Simulate` of all objects and after physics. |
| `PostSimulate()` | At the end of the tick, after `LateSimulate` of all objects. |
| `GetUnityState(ref STATE)` | After `PostSimulate`, and once on spawn. Copy values from Unity components into state. |
| `SetUnityState(STATE)` | On a rollback. Put those values back into the components. |

## Methods for the view

| Method | When it runs |
| --- | --- |
| `ViewStart(viewState, verified)` | Once per spawn, before the first `UpdateView`. |
| `UpdateView(viewState, verified)` | Every frame. |
| `LateUpdateView(viewState, verified)` | Every frame, after `UpdateView` of all objects. For cameras and IK. |
| `OnViewOwnerChanged(old, new)` | In the first frame after the owner changed. |
| `Interpolate(from, to, t)` | When the view needs a state between two ticks. |

## Check what is running

These are on `predictionManager`, for code that is called from `Simulate`:

| Property | `true` when |
| --- | --- |
| `isSimulating` | A tick is running, new or replayed. |
| `isReplaying` | A client is going through ticks again after an update. |
| `isVerified` | The tick is final: always on the server, and on a client with the server's inputs and state. |
| `isVerifiedView` | The same, but never twice for one tick. Use it for something that may happen only once. |

For effects, a [Predicted Event](effects-and-sounds.md) makes this choice for you.

`predictionManager` also has the events `onStartingToRollback`, `onRollbackFinished`, `onBeforePhysicsPass` and `onAfterPhysicsPass`.
