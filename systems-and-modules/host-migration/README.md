---
description: Keep a PurrNet Lion session alive when the host leaves.
icon: arrows-rotate
---

# Host Migration for PurrNet Lion

{% hint style="info" %}
This package is for [PurrNet Lion](../../cheetah/README.md#cheetah-and-lion). PurrNet Cheetah has its own host migration built in, so a Cheetah match doesn't need it. See [When the host leaves](../../cheetah/multiplayer/where-a-match-is-played/when-the-host-leaves.md).
{% endhint %}

**Host Migration** keeps a session alive when the host leaves. If the host crashes or loses connection, one of the remaining players becomes the new host and everyone else reconnects to them. If the host wants to leave on purpose, it can hand the session over to another player first.

It's a small layer on top of what Lion has built in. Lion does the heavy lifting of turning a client into a server (`NetworkManager.PromoteToServer()`) and moving the other clients over (`NetworkManager.TransferToNewServer()`). The Host Migration package decides *who* becomes the new host, prepares the transport so everyone can find them, and drives the whole process for you.

## Features

* Automatic migration when the host is lost, with no code needed
* Graceful host handoff, so a host can leave without ending the session
* Picks the new host with the lowest player ID by default, or use your own strategy
* Works out of the box with PurrTransport relay rooms, the UDP Transport and the Steam Transport (peer-to-peer)
* Keeps players' `PlayerID`s across the migration, so returning players are recognized
* Keeps the client world alive while the new host is being set up
* Events for every step, so your UI and gameplay can react

## Requirements

* PurrNet Lion (the **PurrNet** package) **1.26.0-beta.6** or newer

## Installing

Host Migration is a separate package, installed through the PurrNet package manager.

1. Open **Tools → PurrNet → PurrNet Packages** (`Ctrl+Shift+Alt+P`)
2. Find **Host Migration for PurrNet Lion** in the list
3. Pick a version and hit **Install**

Once installed, head over to [Getting started](getting-started.md) to set it up.

## How it works

While the host is healthy, every client keeps track of who is in the session, who the host is, and how to reach each player. When the host goes away, every client uses that same information to come to the same decision:

```
Host lost → Pick new host → Prepare transport → New host:  PromoteToServer()
                                              → Everyone else: TransferToNewServer()
```

The player that was picked turns their current world into the authoritative one and starts hosting. Everyone else reconnects to them and receives the world just like a normal joining client would.

## What it doesn't do

Host Migration does **not** replicate your game state for you. The new host continues with whatever its own client already had. Anything that never reached that client, like private scenes, owner-only objects or objects hidden by [visibility](../network-manager/network-visibility/), can't be rebuilt. If your game relies on that kind of state, see [State continuity](events-and-state.md#state-continuity).

{% hint style="info" %}
Host Migration 1.0 is stable. Version 1.1 is in preview, so expect things to change there.
{% endhint %}
