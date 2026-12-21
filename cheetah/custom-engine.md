---
description: Connect PurrNet Cheetah to your own engine, framework or game loop.
---

# Custom engine

PurrNet Cheetah runs a deterministic multiplayer simulation independently of your engine. Your game collects input and draws frames. Cheetah advances the match in fixed steps called ticks and can replay a tick when a player’s input arrives late.

## Connect a native game loop

Start with the [C API in embed.h](https://github.com/PurrNet/Cheetah/blob/dev/platform/include/purr/embed.h) and the [view reader implementation guide](https://github.com/PurrNet/Cheetah/blob/dev/notes/embed-view.md#usage). These links require access to the Cheetah repository.

1. **Load the match.** Check that `purr_embed_abi()` matches `PURR_EMBED_ABI`. Pass your compiled game in a `purr_embed_desc` to `purr_embed_create`. Read the component layout with `purr_embed_schema`.
2. **Advance one frame.** Fill a `purr_embed_input` with the current device state. Call `purr_embed_frame` once per frame with elapsed time in seconds and the viewport dimensions.
3. **Update the renderer.** Read the latest packet with `purr_embed_view`. The C example shows how to open it, find changed transforms and read positions. Apply those positions to your engine’s objects.
4. **Close the match.** Free the view reader’s resources and call `purr_embed_destroy` when you shut down.

For a browser engine, follow the [TypeScript simulation API](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/cheetah#simulation-and-loadoptions) and drive `Simulation` from your renderer.

## Start with a small example

1. **Collect input.** Map one local action, such as a jump, to an input for the simulation.
2. **Run the game rules.** Keep the character’s position, speed, and jump rules in the simulation. Make sure the same starting state and inputs produce the same result each time.
3. **Draw the result.** Read the character’s simulated position in your engine. Keep the camera, audio, and visual effects separate so replaying a tick doesn’t play the same sound twice.
4. **Check two players.** Start with a local match, then test with a second player and delayed inputs. Check that both players see the same outcome after a correction.

[How Cheetah works](how-it-works.md) explains ticks, prediction and rollback. [Cheetah for Three.js](three-js/README.md) shows how a game uses a separate renderer. If you need help with your own integration, [ask the PurrNet community](https://discord.gg/NP9tP9Qx9R).
