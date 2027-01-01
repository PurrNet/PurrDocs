---
description: Run a Cheetah match in an engine, framework or game loop that has no ready-made package.
---

# Use your own engine

You can run a Cheetah match in any engine. Your game reads the input and draws each frame, and Cheetah runs the match between the two. You write the match in [Purr](purr-language.md), Cheetah's own language.

{% hint style="info" %}
**These have a ready-made package:** [Unity](unity/README.md), [Godot](godot/README.md), [Unreal](unreal/README.md), [Three.js](three-js/README.md), [React Three Fiber](three-js/react-three-fiber.md), [Babylon.js](three-js/babylon-js.md), [Phaser](three-js/phaser.md) and [PixiJS](three-js/pixijs.md).
{% endhint %}

## Connect a native engine

Use the [C API in embed.h](https://github.com/PurrNet/Cheetah/blob/dev/platform/include/purr/embed.h):

1. **Start the match.** Check that `purr_embed_abi()` equals `PURR_EMBED_ABI`. Then pass your compiled game to `purr_embed_create`.
2. **Every frame, run it.** Fill a `purr_embed_input` with the state of the devices, and call `purr_embed_frame` with the seconds since the last frame.
3. **Draw it.** Read the frame with `purr_embed_view`, and move your engine's objects. The [guide to the view reader](https://github.com/PurrNet/Cheetah/blob/dev/docs/embed-view.md#usage) has an example in C.
4. **Stop it.** Call `purr_embed_destroy` when the game closes.

## Connect a browser engine

Install `@purrnet/cheetah`, and call `Simulation` from your render loop. The [TypeScript API](https://github.com/PurrNet/Cheetah-Web/tree/main/packages/cheetah#simulation-and-loadoptions) lists what it can do.

## Choose where matches run

An online match runs in a [Consensus room](multiplayer/consensus.md), which no player hosts.

* **While you develop a native game,** call `purr_embed_consensus_registers(e, true)` right after `purr_embed_create`, and leave `project_key` out. You get temporary rooms that last an hour, with no project. Don't call it in a release.
* **To let a player host instead,** add `--hosting player` to `argv` in `purr_embed_desc`, or set `hosting: "player-hosted"` in `Simulation.load`. This needs no project.

## Release your game

Consensus rooms only accept builds that your project knows:

1. Create a free project on [purrnet.dev](https://purrnet.dev) and copy its public key, which starts with `pk_pub_`.
2. Put the key in your game: `project_key` in `purr_embed_desc`, or `projectKey` in `Simulation.load`.
3. On the project's **Relay** page, create a publisher token. On the computer that builds, set `PURR_CONSENSUS_PUBLISHER_TOKEN` to it. Keep it out of your game and your repository.
4. Build with your key:

{% tabs %}
{% tab title="Native engine" %}
```sh
purr unity game -o build --release --project pk_pub_...
```

The command is `purr unity` for every native engine. Add `--linux`, `--android`, `--ios` or `--web` for another system.
{% endtab %}
{% tab title="Browser engine" %}
```sh
purr web game -o src/game --release --project pk_pub_...
```

With `@purrnet/vite`, `npm run build` does this for you.
{% endtab %}
{% endtabs %}

Do this again each time you change the simulation. The build sends purrnet.dev the match's code and the data it reads, so you can [watch and check matches](multiplayer/check-match.md) there. It never sends your engine's code, your art or your source files.

## Good to know

* **Keep the rules in the match, and the camera, sound and effects outside.** Cheetah can run a tick again when a player's input arrives late.
* **For replays,** tell Cheetah where the player's camera is and which way your axes point. See [The player's camera](https://github.com/PurrNet/Cheetah/blob/dev/docs/embed-view.md#the-players-camera).
* **Start small.** Make one character jump in a local match, and then test it with a second player.
* **If the build can't be registered,** `purr` prints the reason and exits with 1.

## Next

* [How Cheetah works](how-it-works.md): ticks, prediction and rollback.
* [Ask on Discord](https://discord.gg/NP9tP9Qx9R) if you need help with your engine.
