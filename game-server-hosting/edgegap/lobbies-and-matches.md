---
description: Let PurrNet start an Edgegap server for each lobby or match, with a cloud function you can copy.
---

# Edgegap servers for lobbies and matches

With [Game Hosts](../../services/backend/game-hosts.md), PurrNet starts an Edgegap server for each lobby or match and sends every player its address. You don't need your own backend. This uses [PurrLobby](../../tools/purrlobby/README.md) 2.0.0-beta.3 or newer, and an [Edgegap account](../edgegap.md).

## 1. Build the server image

Build for **Linux Server**, and set the port your server listens on in your Dockerfile. PurrLobby reads the public address and port from Edgegap by itself.

```docker
ENV PURR_LISTEN_PORT=7777
EXPOSE 7777/udp
```

## 2. Create the app version

On Edgegap, declare port `7777` with the `UDP` protocol.

If you create the version through Edgegap's API, give it `private_username` and `private_token`, even when the image is in Edgegap's own registry. Without them the server fails with "Unable to pull image from registry".

## 3. Add the function

Add this [cloud function](../../services/backend/cloud-code/README.md) and change `Application`, `Version` and the coordinates to yours:

```csharp
using System;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;
using PurrNet.Functions;

public class GameHostCall
{
    public string action;
    public string serverId;
    public string serverKey;
    public string reportUrl;
}

public static class EdgegapHost
{
    const string Application = "my-game";
    const string Version = "1";

    [PurrFunction("gameHost", callers = FunctionCallers.Servers,
        timeoutMs = 10000)]
    public static async Task<object> GameHost(
        FunctionContext ctx, GameHostCall call)
    {
        if (call.action == "stop")
        {
            // 404 and 410: it has already stopped
            var path = $"/v1/stop/{call.serverId}";
            if (call.serverId != null)
                await Send(ctx, HttpMethod.Delete, path, null, 404, 410);
            return new { };
        }

        // Edgegap picks a machine close to these places
        var near = new { latitude = 38.93, longitude = -77.79 };
        var body = new
        {
            application = Application,
            version = Version,
            users = new[]
            {
                new { user_type = "geo_coordinates", user_data = near }
            },
            environment_variables = new[]
            {
                Secret("PURR_SERVER_KEY", call.serverKey),
                Secret("PURR_REPORT_URL", call.reportUrl)
            }
        };
        var started = await Send(
            ctx, HttpMethod.Post, "/v2/deployments", body);
        return new { serverId = (string)started["request_id"] };
    }

    static object Secret(string key, string value) =>
        new { key, value, is_hidden = true };

    static async Task<JObject> Send(FunctionContext ctx, HttpMethod method,
        string path, object body, params int[] alsoFine)
    {
        using var request = new HttpRequestMessage(
            method, "https://api.edgegap.com" + path);
        request.Headers.Add(
            "Authorization", "token " + ctx.secrets["EdgegapToken"]);
        if (body != null)
            request.Content = new StringContent(
                JsonConvert.SerializeObject(body),
                Encoding.UTF8, "application/json");

        using var answer = await ctx.http.SendAsync(
            request, ctx.cancellationToken);
        var text = await answer.Content.ReadAsStringAsync();
        int status = (int)answer.StatusCode;
        if (answer.IsSuccessStatusCode)
            return JObject.Parse(text);
        if (Array.IndexOf(alsoFine, status) >= 0)
            return null;

        ctx.Log($"Edgegap answered {status}: {text}");
        throw new FunctionError("edgegap_refused");
    }
}
```

## 4. Turn it on

1. On the dashboard under **Cloud code**, add `api.edgegap.com` to **Allowed hosts**.
2. Add your token to **Secrets** as `EdgegapToken`, without the word "token" in front.
3. Under **Lobbies → Game Host**, choose **My own servers** and enter `gameHost`.
4. Press **Save and test**. This starts a real server and stops it again.

## Good to know

* **On Edgegap's free plan, set "Minutes a server may run" to 60 or less.** Edgegap ends every server after 60 minutes there.

## Next

* [Game Hosts](../../services/backend/game-hosts.md): how players start a game and get the address.
* [Start a server for each game](../../services/backend/game-hosts/my-own-servers.md): everything the function gets and may return.
