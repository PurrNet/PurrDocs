---
icon: database
---

# Player data

Small saved values of the signed-in player: settings, progress, a loadout. Each value is any JSON under a name (its key), with a version that goes up by one on every write.

| | |
| --- | --- |
| Values per player | **100 keys** |
| Size of one value | **64 KiB** of JSON |
| Key names | 1 to 64 characters: letters, digits, `.` `_` `-`, starting with a letter or digit |
| Requests | **120 per player per minute** |

Sign in first: the same session is used. A player only ever reaches their own values; who may change which key is set by the [access policy](access-policy.md).

## Read and write

```csharp
var data = PurrServices.instance.data;

var saved = await data.SetAsync("settings", new Settings { volume = 0.8f });
if (!saved.success) Debug.LogError($"{saved.errorCode}: {saved.error}");

var loaded = await data.GetAsync<Settings>("settings");
if (loaded.success)
    Apply(loaded.data.value);
else if (loaded.errorCode == PlayerDataErrors.NotFound)
    Apply(new Settings()); // never written: use the default
```

Every call returns an `HttpResult<T>`: check `success`, and switch on `errorCode` (constants in `PlayerDataErrors`), never on the `error` text. An entry (`PlayerDataEntry<T>`) has `key`, `value`, `version` and `updatedAt` (ISO 8601, UTC).

```csharp
var all = await data.ListAsync();            // every value the player may see, ordered by key
foreach (var entry in all.data.entries)
    Debug.Log($"{entry.key} = {entry.value}"); // entry.value is a JToken: entry.value.ToObject<T>()

await data.DeleteAsync("old-key");            // data.deleted is false when there was nothing to delete
```

A key name that breaks the naming rule throws an `ArgumentException` before anything is sent.

## Versions: don't overwrite another device

A player can play on two devices. Write with the version you read, and the write happens only if nobody wrote in between:

```csharp
var loaded = await data.GetAsync<Settings>("settings");
int version = loaded.success ? loaded.data.version : 0;  // 0 = "only if the key does not exist yet"

var saved = await data.SetAsync("settings", settings, ifVersion: version);
if (saved.errorCode == PlayerDataErrors.VersionConflict)
{
    // Someone else wrote first: read again, merge or ask the player, then retry.
}
```

`version` is 1 after the first write and goes up by one with every write. A conflict answers 409 `version_conflict` with the stored version; nothing is written.

Without `ifVersion`, `SetAsync` replaces whatever is there. There is no partial update: the whole value is replaced, so a value that two places change (a balance) should always be written with `ifVersion`.

## Several changes as one

A purchase is two changes that must not come apart: less gold, one more item. The service can do up to **25** changes in one request, all or none:

```json
POST /api/player/data
{ "operations": [
  { "op": "set", "key": "gold", "value": 90, "ifVersion": 4 },
  { "op": "set", "key": "items", "value": ["sword"], "ifVersion": 2 }
] }
```

- Each operation is `set` (with `value`) or `delete`, each with an optional `ifVersion`. Each key at most once.
- Every condition is checked before anything changes. If one fails, nothing changes and the answer names it: 409 `version_conflict` with `index`, `key` and the stored `version`.
- The 100-key limit counts what the player ends with, so one request can delete a value and create another at the limit.
- Each operation counts as one request of the rate limit.

{% hint style="info" %}
PurrServices does not expose several changes as one yet, and its `DeleteAsync` has no `ifVersion`. Both are in the service (`POST /api/player/data`, `DELETE /api/player/data/<key>?ifVersion=n`); call them over HTTP with the player's headers if you need them now.
{% endhint %}

## Values the player must not change

In a server-authoritative game, the coins should be written by your server and only read by the player. With nothing configured:

| Key | The player's client can |
| --- | --- |
| `server.*` | read |
| `private.*` | nothing: it does not exist for them |
| anything else | read, write, delete |

A player writing `server.coins` gets 403 `server_only`. See [Access policy](access-policy.md) to change these rules, and [Game servers](game-servers.md) for writing them.

## Good to know

- A value is any JSON: an object, an array, a number, a string, `true`, `null`. Its size is measured as JSON text in UTF-8.
- A request body is at most **256 KiB**.
- A field the request does not take is refused (`unknown_field`), never ignored: a misspelled `ifVersion` can't quietly become an unguarded write.
- Values are kept per [scope](README.md#scopes): the editor scope and production never see each other's.
