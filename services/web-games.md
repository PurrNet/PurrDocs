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

## Show it on the games site

[purrnet.dev/games](https://purrnet.dev/games) is where anyone can browse, play and star games. Your game isn't there until you put it there: publishing alone only gives you the link. The game has to be in a project, so a [temporary one](#temporary-games) needs to be kept first.

Open your project's **Web games** page and press **List it** next to the game. Then fill in:

- **Made by**: the name to show, such as yours or your studio's. Your account name and email are never shown.
- **Description**: what the game is and how to play it.
- **Tags**: up to 5, so people can find it.
- **Cover**: any picture. The middle of it is kept, 16:9.

You can change all of it later, or take the game off the site. Its link works either way. In Unity, **Show it on the games site** in the Publish Web Game window opens that page after you publish.

An assistant connected to your account can list a game too: ask it to, and say which name to show. With the script, add:

```bash
node publish-game.mjs "<build folder>" --title "Tank Duel" --list --by "Your name" --description "A tank game for two" --tags multiplayer,action --cover cover.jpg
```

This needs a project's publish key in `PURRNET_PUBLISH_KEY`, which your assistant gets for you. There the cover must be a JPEG of at most 1280 × 720 pixels and 500 KB.

What you list:

- is a finished or playable game that you have the right to publish,
- has a name, cover and description that say what it is,
- has nothing sexual, hateful or illegal, and no gambling for money,
- doesn't ask for passwords or payments, or pretend to be somebody else's game.

Games that break these are taken off the site, and your project's Web games page says why. You can list 20 games per account. That page also shows how often each game was played and how many stars it has.

## Temporary games

A game published without a project is for testing, not for a real release. It is deleted after 7 days without a play, and its start page says so.

To keep it, open the keep link you got when you published it and pick one of your projects. The link to play stays the same. Keep that second link to yourself: whoever has it controls the game.

No account yet? Open the keep link anyway. That browser remembers the game, and once you have signed up your [dashboard](https://purrnet.dev/dashboard) offers to add it to a project.

- **The script** puts your last 5 temporary games in the keep link it prints, whatever folder you published them from. It remembers them in `.purrnet/web-games.json` in your user folder.
- **Unity** (PurrServices 1.6.0-beta.8 or newer) lists the ones you published from that Unity project in **Tools → PurrNet → Publish Web Game** after you sign in there. Press **Keep in** next to a game.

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
- **Some files from other sites, in Safari.** A script or picture from another site loads there, and in any iPhone browser, only if that site allows it. Files in your build always load.
- **Sound before a click.** Browsers start sound and lock the pointer only after the player clicks in the game.

Phones run out of memory much sooner than computers: keep the build small and try it on one.

## Good to know

- Players first see a start page with the game's name and a **Play** button. After that the game has the whole browser window.
- The game's folder can use absolute paths, relative paths, and scripts from a CDN.
- Add a query to the link to pass something to the game, such as a room code: `https://<your game>/?join=ABCD`. The game reads it from its own address.
- Unity's compressed builds (Brotli or Gzip) work as they are.
- Players can report a game from its start page. Games that break the law or trick people are taken down.
