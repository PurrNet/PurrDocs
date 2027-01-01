---
icon: robot
description: Let an AI assistant set up leaderboards, items, access rules and cloud code in your project's backend.
---

# AI assistants for the backend

Your AI assistant can change the backend's configuration for you. Tell it what you want in your own words:

> Add a weekly leaderboard for kills.

> Hide everything that starts with `private.` from players.

> Add a potion that costs 50 gold, and give every new player 200 gold.

## Connect it

Follow [AI assistants](../ai-assistants.md#let-it-work-on-your-projects) and tick **Backend configuration** when you create the token. If your assistant is connected already, press **Edit access** next to its token and tick it there.

It can do the same as an [admin key](README.md#three-keys-three-jobs). It changes leaderboards, items, seasons, access rules, shared data and cloud code settings. It can't see or change a player's data, and it can't see your keys.

## Your released game is safe

The assistant always has to name the [scope](README.md#scopes) it changes. For `production`, it first gets a preview of what would change, and is told to ask you before it applies that. The same happens in every scope when a change would delete the values of a leaderboard.

Everything it changes is in your project's **Change history**, marked **via MCP**.

{% hint style="info" %}
The preview is there against mistakes. Someone who has your token can skip it, so keep the token as safe as a password.
{% endhint %}

## Cloud code deploys

With **Cloud code deploys** ticked too, the assistant can write [functions](cloud-code/README.md) and put them live, without Unity:

> Write a daily reward function and deploy it to staging.

> Why does `claimReward` fail?

> Go back to version 6 in staging.

Before the first time, [turn hosting on](cloud-code/hosted.md#set-it-up-once) for the scope and allow the Unity editor to deploy. With **Backend configuration** ticked, the assistant can do that too.

{% hint style="warning" %}
The code it deploys can read the scope's [secrets](cloud-code/hosted/secrets.md#secrets) and change your players' data. Give this permission only to an assistant you trust with both, and take it back when you are done.
{% endhint %}

## Good to know

* **A deploy replaces every function of the scope.** It can have about 400 KB of code. Deploy a larger folder from Unity.
* **You get an email** the first time a token deploys to a scope.
* **Prices and store keys stay with you.** The assistant can't see or set the credentials of your payment providers.

## Next

* [Tools for the backend](ai-assistants/tools.md): the full list.
* [Access policy](access-policy.md): what those rules mean.
* [Cloud code](cloud-code/README.md): write the functions yourself.
