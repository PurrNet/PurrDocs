---
icon: globe
---

# Web games

Put a web build of your game online and share the link. Whoever opens it plays in the browser, with no download and no account. It is free and works with Unity, any other engine or framework that exports to the web, and plain HTML and JavaScript.

There are four ways to publish. All of them print a link you can send to a friend.

## Ask your AI assistant

[Connect your assistant](ai-assistants.md) and say what you want, all in one go:

> Make a small two-player tank game, publish it and give me the link.

A small HTML and JavaScript game is sent directly. For anything larger the assistant builds the game and uploads the build. This works without an account too. Without one, the link is [temporary](#temporary-games).

## From Unity

You need the [PurrServices](backend/getting-started.md) package, and the **Web Build Support** module of your Unity version (add it in the Unity Hub).

1. Open **Tools → PurrNet → Publish Web Game**.
2. Pick a project, or publish without one for a temporary link.
3. Press **Build and publish**. Unity switches the project to the Web platform, builds the scenes of your build settings and uploads the build.

The first build of a project takes a while. Publishing again updates the same link.

From code, for example in your own build script:

```csharp
using PurrNet.Services.Editor;

string problem = WebGamePublisher.Build(); // null when it worked
if (problem == null)
{
    var game = await WebGamePublisher.PublishAsync(title: "Tank Duel");
    Debug.Log(game.ok ? game.url : game.error);
}
```

In a project on another platform the first `Build()` only switches it to Web and says so: call it again once Unity has finished compiling. It builds to `Builds/WebGame` and never replaces a folder it didn't make.

## From the dashboard

Open your project on [purrnet.dev](https://purrnet.dev/dashboard), then **Web games**, and drop in the build folder or a zip of it.

## From the command line

This needs Node.js 18 or newer.

```bash
curl -fsSL https://purrnet.dev/publish-game.mjs -o publish-game.mjs
node publish-game.mjs "<build folder>" --title "Tank Duel"
```

The build folder is the one with `index.html` at its top. If your engine lets you name the exported page, name it `index.html`.

The script writes `.purrnet-web-game-<build folder>.json` next to the build folder, so that publishing again updates the same link. For a temporary game it also holds the token that manages it: do not commit it to a public repository.

## Temporary games

A game published without a project is for testing, not for a real release. It is deleted after 7 days without a play, and its start page says so.

To keep it, open the keep link you got when you published it and pick one of your projects. The link to play stays the same. Keep that second link to yourself: whoever has it controls the game.

## Limits

| | |
| --- | --- |
| One game | 500 MB unzipped, 200 MB for one file, 1,000 files |
| One project | 10 games, 1 GB together |
| Without a project | 5 games from one network |

Hidden files such as `.env` and `.git` are never uploaded.

## What the web can't run

- **Engines without a web export.** Some engines, or some of their scripting languages, can't build for the web. Check yours first.
- **UDP.** Browsers only open WebSocket and WebRTC connections. Use [PurrTransport](../systems-and-modules/transports/purr-transport.md) for online play.
- **Dedicated servers.** A player's tab can host through the relay, and the game ends when they close it.
- **Native plugins** (`.dll`, `.so`, `.dylib`).
- **Threads in Safari.** They work in Chrome, Edge and Firefox. Make them optional.
- **Sound before a click.** Browsers start sound and lock the pointer only after the player clicks in the game.

Phones run out of memory much sooner than computers: keep the build small and try it on one.

## Good to know

- Players first see a start page with the game's name and a **Play** button. After that the game has the whole browser window.
- The game's folder can use absolute paths, relative paths, and scripts from a CDN.
- Add a query to the link to pass something to the game, such as a room code: `https://<your game>/?join=ABCD`. The game reads it from its own address.
- Unity's compressed builds (Brotli or Gzip) work as they are.
- Players can report a game from its start page. Games that break the law or trick people are taken down.
