---
icon: qq
---

# Code stripping

When you ship a client build of your game, all your code goes with it. That includes server-side logic like damage calculations, loot tables, or anti-cheat checks. Anyone who decompiles your build can read that code and use it to find exploits. Code stripping removes server-only code from client builds, so that sensitive logic never leaves your server.

This allows for an added layer of safety to your Server-Client games. And it's all handled for you by PurrNet.

Code stripping is off by default (`DoNotStrip`). Turn it on in Project Settings -> Multiplayer -> PurrNet -> Strip Code Mode by choosing a strip mode: from then on, server-specific code is stripped from every build except server builds.

<figure><img src="../.gitbook/assets/image (34) (1).png" alt=""><figcaption></figcaption></figure>

You also have `ServerOnly` attribute at your disposal to strip and ensure methods are only ever executed by server.

```csharp
public class TestingClass
{
    [ServerOnly(StripCodeModeOverride.ReplaceWithLogError)]
    public void Testy()
    {
        Debug.Log("Testy called!");
    }
}
```
