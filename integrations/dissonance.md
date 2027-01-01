---
description: Send Dissonance voice chat over your PurrNet Lion connection.
---

# Dissonance

[Dissonance](https://placeholder-software.co.uk/dissonance/) is a voice chat asset for Unity. With our integration, it uses your PurrNet connection, so players can talk as soon as they are in the same game.

1. Import Dissonance into your project.
2. In the Package Manager, choose **Install package from git URL** and paste:

```
https://github.com/PurrNet/PurrNet-Dissonance.git?path=/Assets/PurrNet-Dissonance
```

3. Add **PurrNetCommsNetwork** to the object that has your **DissonanceComms** component.

It starts and stops together with your Network Manager. Everything else is set up in Dissonance, as its own documentation describes. The source is on [GitHub](https://github.com/PurrNet/PurrNet-Dissonance).

{% hint style="info" %}
Don't have Dissonance yet? [PurrVoice](../tools/purrvoice-voice-chat/README.md) is our own voice chat and is free.
{% endhint %}
