---
description: Link your game to a free PurrNet project, so that players of your released game can open and join rooms.
---

# Link your project

Before you share a build, link your game to a project on purrnet.dev. It's free. Without one, rooms only work while you play from the editor, or on a [temporary web link](invite-link.md).

{% tabs %}
{% tab title="Unity" %}
1. Open **Edit > Project Settings > PurrNet Cheetah**.
2. Press **Sign In & Link Free Project**. Your browser opens so that you can sign in. If you already have a project on purrnet.dev, press **Use Existing...** and pick it.
3. **Project** now shows its name. Build your game again.
{% endtab %}
{% tab title="Godot / Godot C#" %}
1. Open the **Cheetah** panel at the bottom of the editor.
2. In its first line, press **Sign In & Link Free Project**. Your browser opens so that you can sign in. If you already have a project on purrnet.dev, press **Use Existing...** and pick it.
3. The line now says **Project:** and its name. Export your game again.

If the panel has no such button, the `addons/purrnet` folder is missing. Copy it from [the addon's zip](https://github.com/PurrNet/Cheetah-Godot/archive/refs/heads/main.zip) into your project's `addons` folder, and choose **Project > Reload Current Project**.
{% endtab %}
{% tab title="Three.js" %}
1. On [purrnet.dev](https://purrnet.dev), open your project, or create a free one. Copy its **public key** from the **API keys** page. It starts with `pk_pub_`.
2. Give the key to `Simulation.load`:

```ts
await Simulation.load(game, { projectKey: "pk_pub_..." });
```

3. Run `npm run dev` and open a room. The first time, you get a link to sign in instead. Sign in, and open the room again.
4. Run `npm run build` again.
{% endtab %}
{% tab title="Unreal" %}
1. On [purrnet.dev](https://purrnet.dev), open your project, or create a free one. Copy its **public key** from the **API keys** page. It starts with `pk_pub_`.
2. Paste it in **Project Settings > Plugins > PurrNet Cheetah > Project Key**.
3. Extract [the PurrNet plugin's zip](https://github.com/PurrNet/Cheetah/releases/latest/download/purrnet-unreal-plugin.zip) into `Plugins`, beside `Plugins/Purr`, and open the editor again.
4. Sign in under **Tools > PurrNet > PurrNet Packages**.
5. Package your game again.
{% endtab %}
{% endtabs %}

Players of the new build can now open and join rooms. They show on your project's dashboard on purrnet.dev.

## Good to know

* **Old builds stay unlinked.** That's why you build again.

{% tabs %}
{% tab title="Unity / Godot / Godot C#" %}
* **Your team gets the link too.** It's saved in the project's settings. Each teammate signs in once, as a member of the project.
{% endtab %}
{% tab title="Three.js / Unreal" %}
* **The public key is safe in your game.** Never put a secret key (`sk_`) there.
* **Each teammate signs in once,** as a member of the project.
{% endtab %}
{% endtabs %}

* **Do you build on a build machine?** Nobody is signed in there. Copy the token from your project's **Relay** page into the environment variable `PURR_CONSENSUS_PUBLISHER_TOKEN`. Keep it out of your game and your repository.
* **Builds of a linked project send us the match's code.** With it, you can watch a match again on your project's **Matches** page, and we can check results and fix broken matches. Nothing else in your project is sent.
* **Player Hosted rooms open without a project,** but on a shared relay that is only for testing.

{% tabs %}
{% tab title="Unity" %}
* **Do you use Lion's `NetworkManager` with PurrTransport?** Link the project in the transport's Inspector instead.
{% endtab %}
{% endtabs %}

## Next

* [Invite friends with a link](invite-link.md): let friends play in their browser.
* [Choose who can join](../who-may-join.md): check accounts or a password.
