---
icon: cloud
---

# Backend

PurrBackend is a free hosted game backend for development and production. You can grow your player base without a subscription, per-player fees or usage charges.

{% embed url="https://youtu.be/RwgfWUI4Z3c" %}

PurrBackend handles [sign-in](sign-in/README.md), small saved values ([player data](player-data.md)), saved files ([player files](player-files.md)), values shared by all your games ([shared data](shared-data.md)), numbers ranked into leaderboards ([stats & leaderboards](stats-and-leaderboards.md)), characters and other things a player has ([entities](entities.md)), [friends](friends.md), and your own server functions ([cloud code](cloud-code/README.md)). Lobbies, matchmaking and everything here know a player by the same session.

The game talks to it through PurrServices:

```csharp
await PurrServices.auth.SignInAsync(SignIn.Device(SystemInfo.deviceUniqueIdentifier));

await PurrServices.data.SetAsync("loadout", new Loadout { hat = "wizard" });
var loadout = await PurrServices.data.GetAsync<Loadout>("loadout");
```

Every service is a static member of `PurrServices` (`PurrServices.auth`, `.data`, `.stats`...), set up on first use. `PurrServices.instance.auth` from earlier versions still works and is the same object.

New here? [Getting started](getting-started.md) goes from an empty project to a signed-in player with saved data.

| Page                                              | What it covers                                                                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| [Sign-in](sign-in/README.md)                      | the ways a player gets a session                                                                                                |
| [Player data](player-data.md)                     | small JSON values per player: settings, progress, a loadout                                                                     |
| [Player files](player-files.md)                   | files per player: a save slot, a replay                                                                                         |
| [Access policy](access-policy.md)                 | what a player may read and change; server-only and hidden values                                                                |
| [Game servers](game-servers.md)                   | your dedicated server acting on any player with the secret key                                                                  |
| [Shared data](shared-data.md)                     | values every game of your account reads: news, a minimum version                                                                |
| [Project data](project-data.md)                   | one game's shared state its servers change: an XP boost, an event's end, a kill switch                                          |
| [Stats & leaderboards](stats-and-leaderboards.md) | numbers per player (a best score, kills this week) and leaderboards of them                                                     |
| [Entities](entities.md)                           | characters, pets, save slots: things a player has, each with its own data, files and stats                                      |
| [Friends](friends.md)                             | two-way friends, one-way follows, blocks, and a friends leaderboard                                                             |
| [Lobbies](lobbies.md)                             | rooms where players meet before a match: list, codes, quick join, metadata, chat                                                |
| [Matchmaking](matchmaking.md)                     | queues that put players and parties in matches, ready checks, dedicated or player hosts, Elo ratings                            |
| [Payments](payments/README.md)                    | coming soon: sell products for real money through Stripe, Xsolla, Steam, Apple and Google Play, and test each in its sandbox                 |
| [Cloud code](cloud-code/README.md)                | your own C#, TypeScript or JavaScript functions the game (or only your servers) calls by name, acting for the player who called |
| [AI assistants (MCP)](ai-assistants.md)           | change your configuration in plain words from Claude, Cursor or another MCP client                                              |
| [Deleting & exporting accounts](accounts.md)      | what the app stores require, and what is kept                                                                                   |
| [Limits & errors](limits-and-errors.md)           | every limit, with its value, and every error code                                                                               |

## Three keys, three jobs

A project has three kinds of key. Each one does one job, and none can do another's.

| Key                 | Lives in                                              | May                                                                        | May not                                            |
| ------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------- |
| public `pk_pub_...` | the game, in every build                              | act for the signed-in player, within the [access policy](access-policy.md) | anything else                                      |
| secret `sk_...`     | your game server only                                 | read and change any player's data and files                                | change configuration                               |
| admin `ak_...`      | your own tooling: an editor script, a deploy step, CI | change configuration (the access policy, stat definitions, shared data)    | read or change any player's data, sign a player in |

* **The public key is not a secret.** It names your project; what it can do is limited to the signed-in player and what the access policy allows.
* **The secret key never goes in a game build.** Anyone who has the build can read it, and with it every player's data. The service refuses a secret key on the routes a game client uses, so a key shipped by mistake is noticed on the first request (`public_key_required`).
* **The admin key never goes in a game or a game server.** A game server that is broken into must not also be able to rewrite the rules it enforces. In Unity, `BackendAdminClient` lives in the editor assembly, so it cannot be compiled into a build.
* PurrServices stops a build when it finds an `sk_` or `ak_` key in the project's files. Supply those keys at runtime, from an environment variable or a launch argument. If one was ever in your files, revoke it on the dashboard and treat it as leaked.

Keys are created on the project's **API keys** page on the dashboard.

{% hint style="warning" %}
Keys travel in the `Authorization` header only, and the player's session in `X-Player-Session`. Nothing is read from cookies. Never put a key or a session token in a URL, a log or an error message.
{% endhint %}

## Scopes

Every request names a scope (`X-Purr-Scope`, `production` by default). Each scope is a separate world: its own players, sessions, data, files, access policy and shared data. Trying things in an `editor` or `staging` scope never touches what live players have.

In Unity, the scope is the **Scope** field in **Tools → PurrNet → PurrServices**, set separately for builds and for the editor profile. A key acts only inside its own project and the scope it is sent with.

On the dashboard, the **Scope** dropdown lists the scopes your project uses, and your pick stays selected on every page of the project. For a scope that is not in the list yet, choose **Other scope…** and type its name.

## Where it is

The backend has its own address, set in PurrServices as the `PurrServices.backendUrl` application constant. Point it at a backend on your machine for testing with `PurrServicesSettings.OverrideForThisRun(backendUrl: "http://127.0.0.1:47613")` in a build. Plain HTTP is accepted only for your own machine.

A backend that signs players in itself (a standalone backend, such as one running on your machine) also needs its public key in the `PurrServices.backend.apiKey` constant, and optionally a scope in `PurrServices.backend.scope`. The backend then has a sign-in of its own, `PurrServices.backendAuth`: sign the player in there as well (for example with the same device id). Lobbies keep `PurrServices.auth`. Without that key there is one sign-in for everything.

## Not available yet

* **Groups and clans.** Planned, not built.
* **Leaderboards of groups, and prizes at a reset.** [Leaderboards](stats-and-leaderboards.md) rank all of a project's players, or a player's [friends](friends.md#friends-leaderboard); only the current and the previous period are kept.
* **Partial updates.** A value is replaced whole. The service does not change one field inside a value: read it, change it, write it back with its version. A number the service adds to or compares is a [stat](stats-and-leaderboards.md), not player data.
* **Several changes as one for files or shared data.** Items change hands between two players with a trade.
* **Per-player data shared across your games** (a wallet two games both use). An account belongs to one project.
* **Direct downloads from storage.** Files go through the service, which is why a file is at most 5 MiB.
* **An audit log of what a secret key did.** Deletions and exports are recorded; other server writes are not.
* **A dashboard browser that edits players' data.** The dashboard can [look at](accounts.md#looking-at-a-players-data) a player's data, not change it.
