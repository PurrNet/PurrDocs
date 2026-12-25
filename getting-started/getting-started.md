---
description: >-
  This page takes you through the basics of setting up your project with
  PurrNet Lion.
icon: sign-posts-wrench
---

# Minimal Setup

In order to get started using PurrNet Lion, it doesn't require a lot of effort. You simply need to set up a [network manager](../systems-and-modules/network-manager/), and you're ready to go.

{% embed url="https://youtu.be/CGPwjSfuvv8" %}

So first, make sure to [get Lion installed](installation-setup.md).

1. After you have Lion in your project, simply create a new Object in your scene and call it something like "Network" or "Network Manager".
2. To this object, you first add the "[Network Manager](../systems-and-modules/network-manager/)" component of Lion.
3. Populate the [Network Rules](../systems-and-modules/network-manager/network-rules.md) field. Use **Unsafe** only for prototypes with players you trust. Choose **ServerStrict** when the server decides gameplay outcomes. The Network Manager then fully unfolds.
4. Populate the Network Prefabs field (Recommended: Just click the "New" button)

And that's it! Try it now! Start your Unity editor and watch the network manager light up with both the server and client. This means that you are now running as [Host](../terminology/host.md).
