---
description: >-
  How PurrNet versions are numbered and released, which channel to use for a
  game in production, and how to pin a version.
icon: box-archive
---

# 📦 Releases and stability

## Channels

| Channel | What it is | Install from |
| --- | --- | --- |
| **Stable** | Tested releases such as `1.27.0`. Use this for a game in production. | The `release` branch, a version tag, the [Unity Asset Store](https://assetstore.unity.com/packages/slug/297320) or a `.unitypackage` from [GitHub releases](https://github.com/PurrNet/PurrNet/releases) |
| **Beta** | Pre-releases such as `1.27.1-beta.1`, built from the `dev` branch. New features and fixes land here first, often several times a day. | The `dev` branch or a beta tag |

A beta becomes stable once it has been tried on `dev` and is merged into `release`. The Asset Store can take a few days longer to show a new stable version, because Unity reviews each upload.

## Version numbers

PurrNet uses [semantic versioning](https://semver.org/). Releases are cut automatically by [semantic-release](https://github.com/semantic-release/semantic-release) from the commit history:

* a fix raises the patch number (`1.27.0` to `1.27.1`)
* a new feature raises the minor number (`1.27.1` to `1.28.0`)
* a breaking change raises the major number (`1.x` to `2.0.0`)

Every release lists its changes on [GitHub releases](https://github.com/PurrNet/PurrNet/releases) and in the [changelog](https://github.com/PurrNet/PurrNet/blob/dev/Assets/PurrNet/CHANGELOG.md).

## Compatibility and long-term support

PurrNet 1.x is supported for the long term. Within 1.x, releases keep the public API of the ones before them: code written for 1.20 compiles and runs on 1.27, and new releases add features and fixes. Fixes land in the newest 1.x release rather than in older ones, so upgrading within 1.x is how you get them.

We break compatibility only when we have to, and only in a new major version (`2.0.0`), with the changes listed in its release notes.

## Pin a version for production

The `#release` URL always follows the newest stable release. To stay on one version until you choose to upgrade, install from its tag instead:

```
https://github.com/PurrNet/PurrNet.git?path=/Assets/PurrNet#v1.27.0
```

Upgrade by changing the tag, then read the changelog entries between your old and new version.

## PurrNet Cheetah

This page is about PurrNet Lion, the Unity library. [PurrNet Cheetah](../cheetah/README.md) was released on 25 December 2026 and is at version 0.x, so a new version can still change its API. Pin the version you build with, and read the [release notes](https://github.com/PurrNet/Cheetah/releases) before you upgrade. Its Unreal Engine integration is the youngest, and names in it may still change.

## Testing

PurrNet's automated tests run on GitHub Actions, and every run is public:

* [Network tests](https://github.com/PurrNet/PurrNet/actions/workflows/network-tests.yml) start a server and several client processes and run networking scenarios between them.
* [Build compatibility tests](https://github.com/PurrNet/PurrNet/actions/workflows/build-compatibility-tests.yml) build the server and the clients separately and check they still talk to each other.
* [Benchmarks](https://github.com/PurrNet/unity-netcode-benchmark) compare bandwidth, CPU and memory with other networking libraries in public.

## Supported Unity versions

Unity 2022.3 and newer are supported, including Unity 6. Older versions are not.

## Reporting bugs and security issues

Report bugs, including bugs in addons such as PurrDiction, in [PurrNet's GitHub issues](https://github.com/PurrNet/PurrNet/issues) or in the `bug-reports` channel on [Discord](https://discord.gg/NP9tP9Qx9R). Code fixes are welcome as [pull requests on GitHub](https://github.com/PurrNet/PurrNet/pulls). Report security issues privately through the [contact page](https://purrnet.dev/contact).

Studios that need a guaranteed response time can arrange [dedicated support](for-studios.md).
