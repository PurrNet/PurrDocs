---
description: >-
  What we're building next, in priority order, and every feature that has
  already shipped.
---

# 🗺️ Roadmap

## In progress

Roughly in priority order, top first.

* PurrDiction sample
* Client owned scenes
* Predicted Animator

## Shipped

These are available today. Linked items go to their documentation.

* [Host migration for PurrNet Lion](https://purrnet.dev/docs/systems-and-modules/host-migration)
* PurrVoice (WWise support)
* PurrLobby V2
* Platform orchestration
* Network visualization tooling
* Network Pipe logic (local transporting layer to components)
* PurrVoice (FMOD support)
* Easy network conversion tools (Components)
* Easy network conversion tools (Code)
* [Full game sample](../full-game-guides/incremental-game-sample.md) (w. source code)
* [Addressables](../systems-and-modules/addressables/) support (scenes, objects, RPC's)
* [Async serialization](../systems-and-modules/bitpacker-serialization/async-serialization-packing.md) (async packing)
* Epic Games Transport (EOS)
* [Network Any Asset](../systems-and-modules/network-manager/network-assets.md)
* PurrNet Plug-n-play **[voice chat](../tools/purrvoice-voice-chat/)**
* Plug-n-play prediction components
* Compression of prediction
* Modularized delta compression
* [Code-stripping](../systems-and-modules/code-stripping.md)
* Network LOD tiers (`NetworkLOD`: a distance tier per object and player for your own sync code; built-in components don't use it yet)
* [Network Profiler tool](../systems-and-modules/bandwidth-profiler.md)
* Improved logging
* Lag compensation component ([collider rollback](../systems-and-modules/collider-rollback.md))
* [Predicted state machine](../client-side-prediction/predicted-state-machine/)
* [Client Side Prediction](../client-side-prediction/)
* Delta serialization
* Easy packet compression
* [Authentication](../systems-and-modules/network-manager/authentication.md)
* Plug n' play [lobby setup](../addons/lobby-system.md)
* [Free PurrRelay](../systems-and-modules/transports/purr-transport.md) for development and production
* Auto network [object pooling](../systems-and-modules/network-identity/pooling.md)
* Nesting network modules
* [Steamworks Transport](../systems-and-modules/transports/steam-transport.md) (Steamworks.NET or Facepunch.Steamworks)
* Auto [networked state machine](../plug-n-play-components/state-machine-auto-networked.md)
* [Auto Sync Component](../plug-n-play-components/network-reflection-auto-sync.md)
* [Returnable/Awaitable RPCs](../systems-and-modules/remote-procedure-call-rpc/awaitable-rpc.md)
* [SyncList](../systems-and-modules/network-modules/sync-types/synclist.md) & [SyncDictionary](../systems-and-modules/network-modules/sync-types/syncdictionary.md) & [SyncHashset](../systems-and-modules/network-modules/sync-types/synchashset.md)
* [SyncTimer](../systems-and-modules/network-modules/sync-types/synctimer.md)
* [SyncEvent](../systems-and-modules/network-modules/sync-types/syncevent.md) (Auto network invoked events)
* Auto serialization
* Awaitable Coroutines
