---
description: Play PurrVoice voices through a Wwise event, with your own busses, effects and attenuation.
---

# Wwise

If your game uses Wwise, PurrVoice can play each voice through a Wwise event, with your busses, effects and attenuation. You need the [Wwise Unity integration](https://www.audiokinetic.com/en/products/wwise/). It doesn't work on WebGL.

## Set it up

1. In Wwise, create a Sound with the **Wwise Audio Input** source plugin, and an event that plays it. Set up its attenuation and bus like for any other sound.
2. Generate your SoundBanks, and load the one with the event in your game.
3. Next to **Output Provider** on the `PurrVoicePlayer`, click **New** and pick **WwiseOutputProvider**.
4. Pick your event in **Audio Input Event**.

To record, keep the `DefaultInputProvider`.

## Settings

| Setting | What it does |
| --- | --- |
| Audio Input Event | The event that plays the voice. |
| Volume | The volume before Wwise, from 0 to 2. |
| Tracking Transform | Where the voice comes from. Empty uses its own object. |
| Ensure Ak Game Obj | Adds an `AkGameObj` there if it's missing. On by default. |
| Pre Buffer Ms | How much audio is kept ready before it plays, from 20 to 1000. Default 250. Higher helps on bad connections and adds delay. |
| Buffer Capacity Ms | The room for that audio, from 250 to 5000. Default 1000. |
| Sample Rate | The rate given to Wwise. Default 48000. |

`volume` and `trackingTransform` can change while the game runs.

## Good to know

* **Voice limits.** If Wwise stops the event, PurrVoice posts it again.
* **The provider isn't in the list?** Turn it on under **Tools → PurrVoice → Wwise Support**. Without Wwise in the project, it doesn't compile.

## Next

* [Audio inputs and outputs](README.md): the other providers.
