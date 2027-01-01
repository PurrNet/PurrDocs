---
description: Let PurrNet start a Gameye server for each lobby or match, with a cloud function you can copy.
---

# Gameye servers for lobbies and matches

With [Game Hosts](../../services/backend/game-hosts.md), PurrNet starts a Gameye server for each lobby or match and sends every player its address. You don't need your own backend. This uses [PurrLobby](../../tools/purrlobby/README.md) 2.0.0-beta.3 or newer, and a [Gameye account](../gameye.md).

## 1. Build the server image

Build for **Linux Server**, and set the port your server listens on in your Dockerfile. PurrLobby reads the public address and port from Gameye by itself.

```docker
ENV PURR_LISTEN_PORT=7777
EXPOSE 7777/udp
```

Then [add the image to Gameye](../gameye.md#3-add-it-to-gameye) with UDP port `7777`.

## 2. Add the function

Add this [cloud function](../../services/backend/cloud-code/README.md) and change `Application` and `Location` to yours. `Api` is the address for trial accounts:

```csharp
using System;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;
using PurrNet.Functions;

public class GameHostCall
{
    public string action;
    public string gameId;
    public string serverKey;
    public string reportUrl;
    public int maxMinutes;
}

public static class GameyeHost
{
    const string Api = "https://api.sandbox-gameye.gameye.net";
    const string Application = "my-game";
    const string Location = "us-east-1";

    [PurrFunction("gameHost", callers = FunctionCallers.Servers,
        timeoutMs = 10000)]
    public static async Task<object> GameHost(
        FunctionContext ctx, GameHostCall call)
    {
        if (call.action == "stop")
        {
            // 404 and 409: it has already stopped
            var path = $"/session/{call.gameId}";
            await Send(ctx, HttpMethod.Delete, path, null, 404, 409);
            return new { };
        }

        var body = new
        {
            // The game's own id, so a game never gets two servers
            id = call.gameId,
            location = Location,
            image = Application,
            ttl = $"{call.maxMinutes}m",
            env = new
            {
                PURR_SERVER_KEY = call.serverKey,
                PURR_REPORT_URL = call.reportUrl
            }
        };
        // 409: this game's server has already started
        await Send(ctx, HttpMethod.Post, "/session", body, 409);
        return new { serverId = call.gameId };
    }

    static async Task Send(FunctionContext ctx, HttpMethod method,
        string path, object body, params int[] alsoFine)
    {
        using var request = new HttpRequestMessage(method, Api + path);
        request.Headers.Add(
            "Authorization", "Bearer " + ctx.secrets["GameyeToken"]);
        if (body != null)
            request.Content = new StringContent(
                JsonConvert.SerializeObject(body),
                Encoding.UTF8, "application/json");

        using var answer = await ctx.http.SendAsync(
            request, ctx.cancellationToken);
        int status = (int)answer.StatusCode;
        if (answer.IsSuccessStatusCode
            || Array.IndexOf(alsoFine, status) >= 0)
            return;

        var text = await answer.Content.ReadAsStringAsync();
        ctx.Log($"Gameye answered {status}: {text}");
        throw new FunctionError("gameye_refused");
    }
}
```

## 3. Turn it on

1. On the dashboard under **Cloud code**, add `api.sandbox-gameye.gameye.net` to **Allowed hosts**.
2. Add your token to **Secrets** as `GameyeToken`.
3. Under **Lobbies → Game Host**, choose **My own servers** and enter `gameHost`.
4. Press **Save and test**. This starts a real server and stops it again.

## Next

* [Game Hosts](../../services/backend/game-hosts.md): how players start a game and get the address.
* [Start a server for each game](../../services/backend/game-hosts/my-own-servers.md): everything the function gets and may return.
