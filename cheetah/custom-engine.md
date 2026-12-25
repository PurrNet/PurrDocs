---
description: Connect PurrNet Cheetah to your own engine, framework or game loop.
---

# Use your own engine

You can run a Cheetah match in any engine or framework. Your game collects input and draws frames. Cheetah runs the match in fixed steps, called *ticks*.

When a player's input arrives late, Cheetah can replay a tick with it. So keep the game's rules in the match, and drawing and sound outside it.

## Connect a native game loop

Start with the [C API in embed.h](https://github.com/PurrNet/Cheetah/blob/dev/platform/include/purr/embed.h) and the [view reader implementation guide](https://github.com/PurrNet/Cheetah/blob/dev/docs/embed-view.md#usage).

1. **Load the match.**
   * Check that `purr_embed_abi()` matches `PURR_EMBED_ABI`.
   * Pass your compiled game in a `purr_embed_desc` to `purr_embed_create`.
   * Read the component layout with `purr_embed_schema`.
2. **Advance one frame.** Fill a `purr_embed_input` with the current device state. Call `purr_embed_frame` once per frame, with the elapsed time in seconds and the viewport's dimensions.
3. **Update the renderer.** Read the latest packet with `purr_embed_view`, and apply its positions to your engine's objects. The C example in the guide shows how to open the packet, find changed transforms and read positions.
4. **Close the match.** Free the view reader's resources and call `purr_embed_destroy` when you shut down.

## Connect a browser engine

Follow the [TypeScript simulation API](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/cheetah#simulation-and-loadoptions), and drive `Simulation` from your renderer.

## Try a small example first

1. **Collect input.** Map one action, such as a jump, to an input for the match.
2. **Run the rules.** Keep the character's position, speed and jump rules in the match. The same starting state and inputs must give the same result each time.
3. **Draw the result.** Read the character's position in your engine. Keep the camera, audio and effects separate, so that replaying a tick doesn't play a sound twice.
4. **Check two players.** Start with a local match. Then test with a second player and delayed inputs. Both players should see the same outcome after a correction.

## Next

* [How Cheetah works](how-it-works.md): ticks, prediction and rollback.
* [About Cheetah for Three.js](three-js/README.md): a game that uses a separate renderer.
* [Ask the PurrNet community](https://discord.gg/NP9tP9Qx9R) if you need help with your own integration.
