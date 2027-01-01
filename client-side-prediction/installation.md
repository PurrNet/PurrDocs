---
description: >-
  Install PurrDiction with a Git URL or OpenUPM, set up the Prediction Manager
  in your scene and check that it works.
---

# Install PurrDiction

PurrDiction is a separate package for Unity 2022 and Unity 6. [Install PurrNet Lion](../getting-started/installation-setup.md) first, because PurrDiction doesn't install it for you.

## Add the package

With a Git URL:

1. Open **Window > Package Manager**, press **+** and choose **Add package from git URL**.
2. Paste this URL:

```text
https://github.com/PurrNet/PurrDiction.git?path=/Assets/PurrDiction#release
```

Or with [OpenUPM](https://openupm.com):

```shell
openupm add dev.purrnet.purrdiction
```

For features that aren't released yet, use the Git URL with `#dev` at the end instead of `#release`.

## Set up a scene

Every scene with predicted objects needs one Prediction Manager:

1. Add an empty object and give it a **Prediction Manager**.
2. Next to **Predicted Prefabs**, press **New**. Open the new asset and set its **Folder / Scene** to your prefabs folder. The list then updates itself when you add a prefab with a predicted script.
3. If you use rigidbodies, select **Unity Physics 3D** or **Unity Physics 2D** in **Physics Provider**. Nothing is selected by default.

{% hint style="warning" %}
With a physics provider selected, PurrDiction steps Unity's physics in its own ticks. Move predicted bodies in `Simulate`, not in `FixedUpdate`.
{% endhint %}

## Check that it works

1. Make a player prefab with **PurrDiction > Prebuilt > Transform > Top Down Movement** on it. This adds a Character Controller and a Predicted Transform as well.
2. Add a **Predicted Player Spawner** to the scene and drag the prefab into **Player Prefab**.
3. Press Play. You can move with WASD.

The package also has an example scene, `Examples/SimpleSetup`. Copy it into your `Assets` folder to open it.

## The other settings

| Setting on the Prediction Manager | What it does |
| --- | --- |
| Built In Systems | Time, random numbers, players, object creation and physics. All are on, and most games keep them. |
| Update View Mode | Whether [view code](views-and-interpolation.md) runs in `Update` (default), in `LateUpdate`, or not at all. |
| Extrapolate Missing Inputs | What the server does when [a player's input is missing](input-handling/missing-input.md). |
| Server Update Rate | How often the server [sends updates](overview/network-traffic.md#send-fewer-updates). |
| Lag Compensation | How far a [hit test](lag-compensation.md) can look back. |
| Desync Policy | What happens when a [Deterministic Identity](deterministic-identity.md) differs between machines. |

## Next

* [Move a player](README.md#move-a-player): your first predicted script.
* [Built-in components](built-in-components/README.md): predicted transforms, rigidbodies and projectiles.
