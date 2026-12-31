---
description: "API reference of Cheetah for Unity. Save data, call a web server, and handle what can fail."
---

# Files, web and data

To learn how to use this, read [Save data on a player's device](../../simulated-code/saved-data.md).

## Clipboard

`static class Clipboard`

This machine's clipboard.

| Method | What it does |
|---|---|
| `void Copy(string text)` | Copies `text` to this machine's clipboard after the frame, up to 255 bytes. |

## Directory

`static class Directory`

Reads and changes this machine's folders. Local code only.

| Method | What it does |
|---|---|
| `bool Exists(string path)` | Whether a directory exists on this machine. |
| `void CreateDirectory(string path)` | Creates a directory and its parents. Does nothing if it exists. Fails with IOError. |
| `List<string> GetFiles(string path, bool recursive = false)` | Lists the files in a directory, sorted by name. With `recursive`, includes subfolders. Fails with IOError. |
| `List<string> GetDirectories(string path, bool recursive = false)` | Lists the directories in a directory, sorted by name. With `recursive`, includes subfolders. Fails with IOError. |
| `void Delete(string path, bool recursive = false)` | Deletes an empty directory, or with `recursive`, everything in it. Fails with IOError. |
| `void Move(string source, string destination)` | Moves a directory. The destination must not exist. Fails with IOError. |

## File

`static class File`

Reads and writes this machine's files. Local code only.

| Method | What it does |
|---|---|
| `bool Exists(string path)` | Whether a file exists on this machine. False if the path can't be accessed. |
| `void Create(string path)` | Creates or replaces an empty file. Fails with IOError. |
| `string ReadAllText(string path)` | Reads the whole file as UTF-8 text. Fails with IOError. |
| `void WriteAllText(string path, string contents)` | Writes text to a file as UTF-8, creating or replacing it. Fails with IOError. |
| `void AppendAllText(string path, string contents)` | Adds text to the end of a file as UTF-8, creating it if needed. Fails with IOError. |
| `List<byte> ReadAllBytes(string path)` | Reads the whole file as bytes. Fails with IOError. |
| `void WriteAllBytes(string path, List<byte> contents)` | Writes bytes to a file, creating or replacing it. Fails with IOError. |
| `void Copy(string source, string destination, bool overwrite = false)` | Copies a file. Replaces an existing one only if `overwrite` is true. Fails with IOError. |
| `void Move(string source, string destination, bool overwrite = false)` | Moves a file. Replaces an existing one only if `overwrite` is true. Fails with IOError. |
| `void Delete(string path)` | Deletes a file. Does nothing if it doesn't exist. Fails with IOError. |

## IOError

`enum IOError`

Why a file, storage or web call failed.

| Value | What it means |
|---|---|
| `None` | Nothing failed. |
| `NotFound` | There is nothing there. |
| `AlreadyExists` | Something is already there. |
| `AccessDenied` | The system doesn't allow it. |
| `InvalidPath` | The path, key or URL isn't valid. |
| `NotDirectory` | It isn't a folder. |
| `DirectoryNotEmpty` | The folder isn't empty. |
| `OutOfSpace` | There is no room left. |
| `StorageUnavailable` | This machine gives the game nowhere to store files. |
| `InvalidData` | The data is damaged, or not of the kind asked for. |
| `Failed` | It failed for another reason. |
| `TimedOut` | The response didn't arrive within the request's time limit. |

## Json

`static class Json`

Reads and writes JSON, the same on every machine.

| Method | What it does |
|---|---|
| `T? Read<T>(string json)` | Reads JSON as a `T`, or null if the text isn't valid JSON or doesn't fit `T`. Works the same on every machine. |
| `T? Read<T>(List<byte> json)` | Reads JSON from UTF-8 bytes as a `T`, or null if they aren't valid JSON or don't fit `T`. |
| `string Write<T>(T value)` | Writes the value as JSON without spaces. `Json.Read<T>` reads it back. |

## Path

`static class Path`

Works with path text. It doesn't access files.

| Method | What it does |
|---|---|
| `string Combine(string first, string second)` | Joins two paths. |
| `string GetFileName(string path)` | The last part of a path. |
| `string GetDirectoryName(string path)` | The parent of a path, or an empty string. |
| `string GetExtension(string path)` | The path's extension with its dot, or an empty string. |

## Storage

`static class Storage`

Saves data: the server's storage in match code, this machine's in local code.

| Method | What it does |
|---|---|
| `PurrTask Flush()` | Waits until file changes are saved to disk. Fails with IOError. |
| `void Save(string key, List<byte> bytes)` | Saves the bytes under the key in the server's storage at the end of the tick, replacing what was there. |
| `PurrTask<List<byte>> Load(string key)` | Loads what the server saved under the key. With `await` it returns the bytes, or fails with [`IOError.NotFound`](#ioerror). Without it, a `Loaded` event arrives in a later tick. |
| `void Load(string key, Entity entity)` | Loads what the server saved under the key and sends it to the entity as a `Loaded` event in a later tick. |
| `void Delete(string key)` | Deletes what the server saved under the key. |
| `PurrTask<StorageKeys> List(string prefix)` | Lists the server's keys that start with the prefix. With `await` it returns a [`StorageKeys`](#storagekeys). Without it, a `Listed` event arrives in a later tick. |
| `PurrTask<StorageKeys> List(string prefix, string after)` | Lists the keys that start with the prefix and come after `after`. Pass the last key of the previous list. |
| `void List(string prefix, Entity entity)` | Lists the keys that start with the prefix and sends them to the entity as a `Listed` event. |
| `void List(string prefix, string after, Entity entity)` | Lists the keys that start with the prefix and come after `after`, and sends them to the entity as a `Listed` event. |

## StorageKeys

`struct StorageKeys`

The keys from `await Storage.List(prefix)`. If `more` is true, go on with `await Storage.List(prefix, keys[keys.count - 1])`.

| Property | What it is |
|---|---|
| `List<string> keys` | Up to 1,024 keys, sorted. |
| `bool more` | Whether there are more keys after the last one. |

## Web

`static class Web`

HTTP requests. Local code only.

| Method | What it does |
|---|---|
| `PurrTask<List<byte>> Fetch(string url)` | Downloads a URL's bytes: `var bytes = await Web.Fetch(url)`. Local code only. Fails with IOError: NotFound for a 404, InvalidPath if it isn't an http or https URL, Failed for anything else. |
| `WebRequest Request(string url)` | Creates a web request: `await Web.Request(url).SetMethod("POST").SetBody(bytes).Send()`. |

## WebRequest

`struct WebRequest`

A web request. Create one with Web.Request(url). Each method returns a changed copy, so you can chain them: 'await Web.Request(url).SetMethod("POST").SetBody(bytes).Send()'.

| Property | What it is |
|---|---|
| `string url` | Where to send it. |
| `string method` | Its HTTP method. Default: `"GET"`. |
| `string headers` | A line each: "Name: value" |
| `List<byte> body` | The bytes it sends. |
| `float timeout` | Seconds to wait for the response; 0 or less is no limit |

| Method | What it does |
|---|---|
| `WebRequest SetMethod(string value)` | Sets the method, like "POST" or "DELETE". |
| `WebRequest SetHeader(string name, string value)` | Adds a header, like SetHeader("Content-Type", "text/plain"). |
| `WebRequest SetBody(List<byte> bytes)` | Sets the body. |
| `WebRequest SetTimeout(float seconds)` | Sets a time limit in seconds; 0 or less is no limit. Send fails with IOError.TimedOut if the whole response hasn't arrived by then. |
| `PurrTask<WebResponse> Send()` | Sends the request and waits for the response. Local async code only. Fails with IOError. |

## WebResponse

`struct WebResponse`

The response to a web request: its status, like 200 or 404, and its body.

| Property | What it is |
|---|---|
| `int status` | The HTTP status, like 200 or 404. |
| `List<byte> body` | The bytes the server sent. |

## Failure

`struct Failure<E>`

What [`Results.Fail`](#results) returns: the error of a method that failed.

| Constructor | What it function Object() { [native code] } |
|---|---|
| `Failure(E error)` | A failure with this error. |

| Property | What it is |
|---|---|
| `E error` | Why it failed. |

## Result

`struct Result<E>`

What a method of the simulation returns when it can fail but has no value: `Result<E>.Ok`, or `Fail(error)`. Simulated code only.

| Property | What it is |
|---|---|
| `static Result<E> Ok` | It worked. |

| Method | What it does |
|---|---|
| `void Try()` | Goes on if it worked. If it failed, this method returns the same error to its own caller. |
| `void OrDefault()` | Goes on whether it worked or not. |
| `bool Succeeded()` | Whether it worked. |
| `bool Failed(out E error)` | Whether it failed, with why in `error`. |
| `bool Is(E error)` | Whether it failed with this error. |

`struct Result<T, E>`

What a method of the simulation returns when it can fail: a value, or an error that says why. Return the value itself, or `Fail(error)`. Simulated code only.

| Method | What it does |
|---|---|
| `T Try()` | The value. If it failed, this method returns the same error to its own caller. |
| `T Or(T fallback)` | The value, or `fallback` if it failed. |
| `T OrDefault()` | The value, or its type's default if it failed. |
| `bool TryGet(out T value)` | Whether it worked, with the value in `value`. |
| `bool Failed(out E error)` | Whether it failed, with why in `error`. |
| `bool Is(E error)` | Whether it failed with this error. |

## Results

`static class Results`

Makes the failures a method that returns a [`Result`](#result) gives back.

| Method | What it does |
|---|---|
| `Failure<E> Fail<E>(E error)` | Returns a failure from a method that returns a [`Result`](#result): `return Fail(BuyError.TooExpensive);`. |
