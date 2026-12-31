---
description: "API reference of Cheetah for Godot C#. Save data, call a web server, and handle what can fail."
---

# Files, web and data

To learn how to use this, read [Save data on a player's device](../../simulated-code/saved-data.md).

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
