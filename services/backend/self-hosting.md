---
icon: server
description: Run PurrBackend on your own computer or server, and point your game at it.
---

# Run the backend yourself

PurrNet hosts the backend for you, so most games don't need this page. PurrBackend is also [open source](https://github.com/PurrNet/PurrBackend). You can run it on your computer to try things without a connection, or host it yourself.

## Start it

You need [Node.js](https://nodejs.org) 24 and Git:

```bash
git clone https://github.com/PurrNet/PurrBackend.git
cd PurrBackend
npm install
npm run dev
```

It runs at `http://127.0.0.1:47613` and keeps its data in the folder `.data`. Delete that folder to start from nothing.

| Key | Value on your computer |
| --- | --- |
| Public | `pk_pub_local` |
| Secret | `sk_local` |
| Admin | `ak_local` |

## Point your game at it

Close Unity, add these two lines to `ProjectSettings/ApplicationConstants.json`, and open the project again:

```json
"PurrServices.backendUrl": "http://127.0.0.1:47613",
"PurrServices.backend.apiKey": "pk_pub_local",
```

A build that has the hosted backend's address can change it when it starts, before its first request:

```csharp
PurrServicesSettings.OverrideForThisRun(
    backendUrl: "http://127.0.0.1:47613",
    backendApiKey: "pk_pub_local");
```

## Sign in

Your own backend signs players in itself. Use `PurrServices.backendAuth` in place of `PurrServices.auth`:

```csharp
await PurrServices.backendAuth.SignInAsync(
    SignIn.Device(PurrDeviceSignIn.DeviceId()));

await PurrServices.data.SetAsync("coins", 250);
```

Lobbies and matchmaking still run at PurrNet. If your game uses them too, also sign in with `PurrServices.auth`.

## Good to know

* **It knows two ways to sign in:** the device, and a username with a password. With PostgreSQL, only the device.
* **Plain HTTP works only on your own computer.** Any other address has to use HTTPS.
* **Several games on one backend** stay apart with a scope each. Set it as `PurrServices.backend.scope` in the same file.
* **For a real server,** the [README of PurrBackend](https://github.com/PurrNet/PurrBackend#production-stores) shows how to use PostgreSQL and S3 storage.

## Next

* [Player names](self-hosting/player-names.md): rename players, and give each name to one player only.
