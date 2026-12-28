---
description: Connect PurrNet Cheetah to your own engine, framework or game loop.
---

# Use your own engine

You can run a Cheetah match in any engine or framework. Your game collects input and draws frames. Cheetah runs the match in fixed steps, called *ticks*.

When a player's input arrives late, Cheetah can replay a tick with it. So keep the game's rules in the match, and drawing and sound outside it.

{% hint style="info" %}
**These need no custom work.** Cheetah has a ready-made package for each: [Unity](unity/README.md), [Godot](godot/README.md), [Unreal](unreal/README.md), [Three.js](three-js/README.md), [React Three Fiber](three-js/react-three-fiber.md), [Babylon.js](three-js/babylon-js.md), [Phaser](three-js/phaser.md) and [PixiJS](three-js/pixijs.md).
{% endhint %}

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

Use this for a browser engine that isn't in the list above, or a renderer you wrote. Follow the [TypeScript simulation API](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/cheetah#simulation-and-loadoptions), and drive `Simulation` from your renderer.

## Choose where matches run

An online match runs in a [Consensus room](multiplayer/consensus.md) by default. No player hosts it, so it goes on when any of them leaves.

* **While you develop a native game**, leave `project_key` out and call `purr_embed_consensus_registers(e, true)` right after `purr_embed_create`. You get temporary rooms for testing, with no project to create. Don't call it in a release.
* **When you release**, link the game to a project, as shown in the next section.
* **To run the match on a player's machine instead**, pass `--hosting player` in `argv` of `purr_embed_desc`, or `hosting: "player-hosted"` in `Simulation.load`. This needs no project.

## Build what you release

Link your game to a free PurrNet project when you build it. [Consensus rooms](multiplayer/consensus.md) of a project take only builds it knows.

1. Create a project on [purrnet.dev](https://purrnet.dev) and copy its public key, which starts with `pk_pub_`.
2. Give the same key to your game: `project_key` in `purr_embed_desc`, or `projectKey` in `Simulation.load`.
3. On the project's **Relay** page, create a publisher token. Set `PURR_CONSENSUS_PUBLISHER_TOKEN` to it on the machine that builds. Keep it out of your game and your repository.
4. Build with `--release` and `--project`:

{% tabs %}
{% tab title="Native engine" %}
```sh
purr unity game -o build --release --project pk_pub_...
```

`purr unity` is the build for every native engine. Add `--linux`, `--android`, `--ios` or `--web` to build for another system.
{% endtab %}

{% tab title="Browser engine" %}
```sh
purr web game -o src/game --release --project pk_pub_...
```

With `@purrnet/vite`, `npm run build` does this for you.
{% endtab %}
{% endtabs %}

This registers the build and sends purrnet.dev the match's code and the data it reads. Your engine's code, your art and your source files are never sent. With it, you can watch a match again on purrnet.dev and have its result checked.

Build this way again each time you change the simulation. If the build can't be registered, purr says why and exits with 1.

## Try a small example first

1. **Collect input.** Map one action, such as a jump, to an input for the match.
2. **Run the rules.** Keep the character's position, speed and jump rules in the match. The same starting state and inputs must give the same result each time.
3. **Draw the result.** Read the character's position in your engine. Keep the camera, audio and effects separate, so that replaying a tick doesn't play a sound twice.
4. **Check two players.** Start with a local match. Then test with a second player and delayed inputs. Both players should see the same outcome after a correction.

## Next

* [How Cheetah works](how-it-works.md): ticks, prediction and rollback.
* [About Cheetah for Three.js](three-js/README.md): a game that uses a separate renderer.
* [Ask the PurrNet community](https://discord.gg/NP9tP9Qx9R) if you need help with your own integration.
