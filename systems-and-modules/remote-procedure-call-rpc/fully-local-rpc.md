---
description: Run an RPC on this machine without sending it, with LocalMode or PurrCompilerFlags.
---

# Run an RPC locally

Sometimes you want the body of an RPC without the network, for example to preview an effect in a menu. Lion can turn the RPC calls inside a method into ordinary calls.

## A whole method

Add `[LocalMode]` to the method that makes the calls. Every RPC it calls runs here and isn't sent:

```csharp
[ObserversRpc]
private void PlayExplosion()
{
    explosion.Play();
}

[LocalMode]
private void PreviewExplosion()
{
    PlayExplosion(); // Runs here only
}
```

Other methods that call `PlayExplosion()` still send it.

## Part of a method

Put the calls between `EnterLocalExecution` and `ExitLocalExecution`:

```csharp
private void Explode()
{
    PurrCompilerFlags.EnterLocalExecution();
    PlayExplosion(); // Runs here only
    PurrCompilerFlags.ExitLocalExecution();

    PlayExplosion(); // Sent to every player
}
```

## Good to know

* **It's decided when your code compiles.** An `if` around `EnterLocalExecution` changes nothing. Every RPC call between the two lines is local.
* **It counts for this method only.** RPCs that are called by the methods you call are still sent.
* **Close it in the same method**, and don't put one pair inside another.
* **To run an RPC here and also send it**, use `runLocally: true` in its attribute instead.

## Next

* [Remote Procedure Calls](README.md): the three kinds of RPCs and their options.
* [More about RPCs](details.md): every option, and methods that only run on the server.
