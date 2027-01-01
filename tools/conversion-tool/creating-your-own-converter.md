---
description: Teach the PurrNet Conversion Tool to convert projects from another networking library.
---

# Create your own converter

A converter teaches the [Conversion Tool](README.md) another networking library. It is a folder with three classes: one for code, one for prefabs and one for scenes.

## 1. Convert code

Derive from `NetworkSystemMappings` and list what each name becomes:

```csharp
using System.Collections.Generic;
using PurrNet.ConversionTool;

public class MyMappings : NetworkSystemMappings
{
    public MyMappings()
    {
        SystemName = "MyNetworkLib";

        // Files with one of these words are converted
        SystemIdentifiers = new List<string> { "MyNetworkLib" };

        NamespaceMappings = new Dictionary<string, string>
        {
            { "MyNetworkLib", "PurrNet" }
        };

        TypeMappings = new Dictionary<string, string>
        {
            { "NetConnection", "PlayerID" },
            { "NetObject", "NetworkIdentity" }
        };

        PropertyMappings = new Dictionary<string, string>
        {
            { "IsOwner", "isOwner" },
            { "IsServer", "isServer" }
        };

        MethodMappings = new Dictionary<string, string>
        {
            { "OnClientStart", "OnSpawned" }
        };
    }
}
```

There are more lists, for attributes, method calls and default values, in [`NetworkSystemMappings.cs`](https://github.com/PurrNet/PurrNet-Conversion-Tool/blob/dev/Assets/PurrNet-Conversion/NetworkSystemMappings.cs). For what a list can't say, override `SpecialCaseHandler` and change the Roslyn syntax tree yourself.

## 2. Convert prefabs

Derive from `NetworkPrefabHandling`. You get the root of each prefab. Replace the old components, also on its children, and return `true` if you changed something:

```csharp
using PurrNet;
using PurrNet.ConversionTool;
using UnityEngine;

public class MyPrefabHandling : NetworkPrefabHandling
{
    public override bool ConvertPrefab(GameObject prefab)
    {
        var olds = prefab.GetComponentsInChildren<OldTransform>(true);

        foreach (var old in olds)
        {
            old.gameObject.AddComponent<NetworkTransform>();
            UnityEngine.Object.DestroyImmediate(old, true);
        }

        return olds.Length > 0;
    }
}
```

## 3. Convert scenes

Do the same for scenes, for example to replace the old network manager. Here you get every object, children too:

```csharp
using PurrNet.ConversionTool;
using UnityEngine;

public class MySceneHandling : NetworkSceneHandling
{
    public override bool ConvertSceneObject(GameObject sceneObject)
    {
        // Replace the old components, as for prefabs
        return false;
    }
}
```

## 4. Set up the folder

1. Put each class in a file with the same name, all in one folder.
2. Add an assembly definition for the **Editor** platform only. Reference `PurrNet.ConversionTool`, `PurrNet.Runtime` and the old library.
3. Under **Define Constraints**, add a define that the old library sets, such as `FISHNET`. The converter then only compiles in projects that have it.

Press **Refresh Converters** in the Conversion Tool, and your converter is in the list. The code and prefab classes have to be there. The one for scenes is optional.

For a complete example, see the [FishNet converter on GitHub](https://github.com/PurrNet/PurrNet-Conversion-Tool/tree/dev/Assets/PurrNet-Conversion/Converters/FishNet%20Converter).
