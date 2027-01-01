---
icon: globe
description: Put a web build of your game online for free and share a link that anyone can play from.
---

# Web games

Put a web build of your game online and share the link. Anyone who opens it plays in the browser, without a download or an account. It is free, and works with Unity, every engine that exports to the web, and plain HTML and JavaScript.

## From Unity

You need the [PurrServices](install-purrservices.md) package, and the **Web Build Support** module of your Unity version.

1. Open **Tools → PurrNet → Publish Web Game**.
2. Pick one of your projects, or **None** for a [temporary link](#without-an-account).
3. Press **Build and publish**, and then **Copy link**.

The first build takes a while. When you publish again, players get the new version at the same link.

## From another engine

Export your game for the web first. The page has to be called `index.html`, at the top of the build folder. Then upload the folder in one of two ways:

* **On the dashboard:** open your project, go to **Web games** and press **Upload the build folder** or **Upload a .zip**.
* **From the command line:** with Node.js 18 or newer:

```bash
curl -fsSL https://purrnet.dev/publish-game.mjs -o publish-game.mjs
node publish-game.mjs "<build folder>" --title "Tank Duel"
```

## With an AI assistant

[Connect your assistant](ai-assistants.md) and ask for the game and the link together:

> Make a small two-player tank game, publish it and give me the link.

## Without an account

You can publish without a project to try something out. The game is deleted after 7 days in which nobody played it.

To keep it, open the **keep link** that you got with the game, and pick one of your projects. The link to play stays the same. Keep the keep link to yourself, because everyone who has it controls the game.

## Show it to everyone

A published game is only for people with the link. You can also list it on [purrnet.dev/games](https://purrnet.dev/games), where anyone can find it. [Show your game on the games site](web-games/games-site.md) explains how.

## Good to know

* **Online play works through the browser's connections.** Use [PurrTransport](../systems-and-modules/transports/purr-transport.md) or the [web transport](../systems-and-modules/transports/web-transport.md), because UDP doesn't work in a browser. A player's tab can host a match, which ends when they close it.
* **Native plugins** (`.dll`, `.so`, `.dylib`) don't run in a browser.
* **Sound starts with the first click.** Browsers also wait for a click before they lock the mouse.
* **Phones have little memory.** Keep the build small and try it on one.
* **A game** can have 500 MB, 1,000 files and 200 MB for one file. **A project** can have 10 games and 1 GB.

## Next

* [Show your game on the games site](web-games/games-site.md): a page with a cover, tags and stars.
* [More about web games](web-games/details.md): publish from a build script, pass a room code in the link, and keep temporary games.
