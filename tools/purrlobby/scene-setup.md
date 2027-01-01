---
description: Build your own menu scene for PurrLobby, and see what your game scene needs.
icon: layer-group
---

# Scene setup

PurrLobby uses two scenes: a menu scene with its screens, and your game scene. Both have to be in the scenes of your build. The sample in [Getting started](getting-started.md) has both, and here you build your own.

## The menu scene

1. Drop the **LobbyManager** prefab from `Assets/PurrLobby/Prefabs/Setup` into your scene.
2. Assign an orchestrator to it, the asset that names your backend. There's one for each in `Assets/PurrLobby/Providers/<backend>/Preset`, for example `Orchestrator.PurrNet` or `Orchestrator.Steam`.

The screens open by themselves. To combine backends, create your own orchestrator under **Create → PurrLobby → Menu Orchestrator** and fill its four [provider](providers.md) slots.

## The game scene

Your game scene needs a `NetworkManager`. That's all.

| You don't need | Because |
| --- | --- |
| A transport | The game allocator adds the right one. |
| Start flags turned off | PurrLobby ignores them while it loads the scene. |
| A way back to the menu | PurrLobby adds a `GameSession`, which returns everyone. |

For a pause menu and a "Connecting..." screen, add the **SessionManager** prefab from the same folder.

## Which scene it loads

The game scene is set on the **game allocator** asset, not on the `LobbyManager`. Open your orchestrator, then the asset in its **Game Allocator** slot, and set **Game Scene**.

## Next

* [In the game scene](in-game.md): what the `GameSession` and the pause menu do.
* [How it works](how-it-works.md): what happens between the menu and the game.
