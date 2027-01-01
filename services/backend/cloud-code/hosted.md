---
icon: cloud
description: Let PurrNet run your C# functions, and deploy them, read their logs and roll them back from the Unity editor.
---

# Hosted by PurrNet

PurrNet can run your C# functions for you. You write them in a folder of your Unity project and deploy them from the editor. You don't rent a server or keep any keys.

## Set it up once

1. On the dashboard, open **Cloud code**. On the **Hosted versions** tab, choose the [scope](../README.md#scopes), allow deploys from **the Unity editor** and press **Turn on PurrNet hosting**. Start with a test scope such as `staging`. Only the project's owner can do this.
2. In Unity, open **Tools → PurrNet → PurrBackend** and press **Sign in with your browser**. Type the code from the window on the page that opens.
3. Choose the **Project** and the **Scope** in the window.
4. Press **Create Assets/PurrFunctions**. This makes the functions folder, with an example function in it.

## Write a function

Put your functions in that folder. See [Cloud code](README.md#write-a-function) for an example and [Functions in C#](csharp.md) for everything a function can do.

The folder is compiled for the editor only, so you see mistakes while you type and your server code never ends up in a game build. You can't use `UnityEngine` in it.

## Deploy

Press the **Deploy** button in the window. PurrNet builds the code, tries it and then switches every call in that scope to the new version. If something is wrong, the old version stays live and the window lists the problems. Click one to open the file.

The first deploy to a scope takes a few minutes. The window waits and tries again by itself.

## Read the logs

Write a line to the log from your function:

```csharp
ctx.Log("Opened a chest: " + chest);
```

Press **Refresh** under **Logs** to see the latest calls with their lines, the player and whether they worked. Don't log secrets or personal data, because everyone who can see the project's logs can read them.

## Go back to an older version

The window lists the last 5 versions of the scope under **Versions**. Press **Roll back** on one to make it live again. If a new deploy breaks, PurrNet does this for you and emails the owner. See [Versions & rollback](hosted/versions.md).

## Good to know

* **You stay signed in for 90 days.** You can sign an editor out on the **API Keys** tab of your profile on purrnet.dev.
* **The first deploy from a new computer** sends the project's owner an email.
* **A function can only change** the data, files, stats and inventory of the player who called it.
* **Static fields have to be `const` or `readonly`.** Keep anything that changes in the player's data.

## Next

* [Typed calls](hosted/typed-calls.md): the methods the editor writes for your game.
* [Secrets & other services](hosted/secrets.md): use an API key and call another service.
* [Versions & rollback](hosted/versions.md): what happens when a version breaks.
* [Hosting limits & errors](hosted/limits.md): find an error code from the window.
