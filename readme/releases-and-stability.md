---
description: >-
  Which PurrNet version to use for a game in production, how to pin it, and what
  a new version may change.
icon: box-archive
---

# 📦 Releases and stability

PurrNet Lion has two release channels:

| Channel | What it is | Install from |
| --- | --- | --- |
| **Stable** | Tested releases such as `1.27.0`. Use this for a game in production. | The `release` branch, a version tag, the [Unity Asset Store](https://assetstore.unity.com/packages/slug/297320) or a `.unitypackage` from [GitHub releases](https://github.com/PurrNet/PurrNet/releases) |
| **Beta** | New features and fixes, often several times a day. Versions look like `1.28.0-beta.18`. | The `dev` branch or a beta tag |

A beta becomes stable once it has been tried on `dev`. The Asset Store can show a new stable version a few days later, because Unity reviews each upload.

## Pin a version for production

The `#release` URL always gives you the newest stable release. To stay on one version until you choose to upgrade, install it by its tag:

```
https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0
```

To upgrade, change the tag and read the [changelog](https://github.com/PurrNet/PurrNet/blob/dev/Assets/PurrNet/CHANGELOG.md) between your old version and the new one.

## What a new version changes

Lion uses [semantic versioning](https://semver.org/):

* `1.27.0` to `1.27.1`: a fix.
* `1.27.1` to `1.28.0`: a new feature. Your code still compiles and runs.
* `1.x` to `2.0.0`: a breaking change, listed in the release notes.

Lion 1.x is supported for the long term. Fixes come in the newest 1.x release and not in older ones, so upgrade within 1.x to get them.

## PurrNet Cheetah

[Cheetah](../cheetah/README.md) has its own version numbers and [release notes](https://github.com/PurrNet/Cheetah/releases). Its versions start with `0.`, so a new minor version can rename or change something your code uses. Pin the version you build with, and read the release notes before you upgrade.

## How we test

Lion's automated tests run on GitHub Actions, where anyone can see them:

* [Network tests](https://github.com/PurrNet/PurrNet/actions/workflows/network-tests.yml) start a server and several clients, and play networking scenarios between them.
* [Build compatibility tests](https://github.com/PurrNet/PurrNet/actions/workflows/build-compatibility-tests.yml) check that a server and clients built separately still understand each other.
* [Benchmarks](https://github.com/PurrNet/unity-netcode-benchmark) compare bandwidth, CPU and memory with other networking libraries.

## Report a problem

* **Bugs**, including in add-ons such as PurrDiction: [GitHub issues](https://github.com/PurrNet/PurrNet/issues), or the `bug-reports` channel on [Discord](https://discord.gg/NP9tP9Qx9R). [Pull requests](https://github.com/PurrNet/PurrNet/pulls) with a fix are welcome.
* **Security issues:** tell us privately on the [contact page](https://purrnet.dev/contact).

Studios that need a guaranteed response time can arrange [support](for-studios.md).
