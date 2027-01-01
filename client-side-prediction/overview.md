---
description: >-
  How PurrDiction predicts a tick, corrects it when the server disagrees, and
  keeps the picture smooth.
---

# How PurrDiction works

The client doesn't wait for the server. It simulates your input right away, the server simulates the same input a moment later, and the client corrects itself when the two results differ.

## From key press to correction

```mermaid
flowchart LR
  A["Read input"] --> B["Client simulates the tick"]
  B --> C["Server simulates the same tick"]
  C --> D["Client gets the verified state"]
  D --> E["Rollback and replay"]
  E --> F["Smooth the picture"]
```

1. Every tick, the client reads your input and simulates the tick with it. You see the result right away.
2. It sends the input to the server. The client runs a few ticks ahead, so the input arrives before the server needs it.
3. The server simulates the same tick and sends the result to everyone. This is the **verified** state.
4. The client goes back to that state (**rollback**) and simulates the ticks since then again with the inputs it saved (**replay**).
5. If the prediction was right, you notice nothing. If it was wrong, the visible object moves to the corrected position smoothly.

A client only ever sends input. It can't tell the server where it is, what it hit or how much health it has.

## Input, state and view

A predicted script splits gameplay into three parts:

| Part | What it holds | When it runs |
| --- | --- | --- |
| Input | What the player wants to do this tick, such as a direction or a jump | Read once per tick, on the player's own client |
| State | Everything the next tick depends on, such as velocity, health or a cooldown | Changed in `Simulate`, once per tick and again on every replay |
| View | What the player notices: the mesh, animations, sounds, UI | `UpdateView`, once per frame, never replayed |

Input and state are structs, so PurrDiction can save, compare and send them. The view reads state and never changes it.

## The pieces

| Piece | What it's for |
| --- | --- |
| Prediction Manager | One per scene. Runs the ticks, the rollbacks and Unity's physics. |
| [Predicted Identity](predicted-identities.md) | The base class of your predicted scripts. |
| [Predicted Module](predicted-modules/README.md) | A part with its own state that you can use in several predicted scripts, such as a timer. |
| [Predicted Hierarchy](predicted-hierarchy.md) | Creates and deletes objects during prediction. |
| Predicted Prefabs | The list of prefabs the hierarchy can create. |
| [Prediction policy](prediction-policies.md) | Per object: whether clients predict it or show what the server sent. |

## Good to know

* **Predicting costs CPU time.** A client with 100 ms of latency simulates several ticks again for every server update. Objects that nobody controls can often [follow the server](prediction-policies.md) instead.
* **Unity's physics can differ a little between two machines.** The corrections take care of that. If you need the exact same result everywhere, use a [Deterministic Identity](deterministic-identity.md).
* **The rest of Lion works as before.** Chat, menus and lobbies can keep using Network Identities, RPCs and SyncVars.

## Next

* [Execution order](flow.md): every method you can override and when it runs.
* [What PurrDiction sends](overview/network-traffic.md): bandwidth, and what happens to lost packets.
* [Views and interpolation](views-and-interpolation.md): draw predicted objects smoothly.
* [Security](security.md): what the server checks and what you have to check.
