---
description: "API reference of Cheetah for Unreal. What each player is sent: hidden state, and chunks that load around players."
---

# Visibility and endless worlds

To learn how to use this, read [Hide information from players](../../multiplayer/hiding-state.md) or [Endless worlds](../../world/endless-worlds.md).

## FVisibilityGroup

`struct FVisibilityGroup`

An audience several Actors share, by Visibility::CreateGroup: who joins or leaves it is shown or hidden all of them. Keep it in a UPROPERTY.

## Visibility

`namespace Visibility`

Who is shown what, for simulated code. A player who isn't is never sent it, so no cheat reads it from their machine.

```cpp
Visibility::Set(this, FAudience::Only(OwnerId));          // The whole Actor: the others have none of it
Visibility::Set<UHand>(this, FAudience::Only(OwnerId));   // One simulated component of it. TryGetComponent<UHand>() is null for the others
Clues = Visibility::CreateGroup(FAudience::None());       // One audience for many: FVisibilityGroup
```

ON(Shown, Local) hears an Actor come to be on this machine, by a spawn, by joining its match or by being shown it, and ON(Hidden, Local) one that this machine is no longer shown.

| Method | What it does |
|---|---|
| `void Set(FVisibilityGroup Group, const FAudience& Audience)` | Who a group is, from now on: every Actor in it is shown to them alone. |
| `void Reset(const ASimulatedActor* Actor)` | Whoever is shown the Actor is shown the component again. |
| `void DestroyGroup(FVisibilityGroup Group)` | No one is shown what is still in it, so give those Actors another first. |

## FAudience

`struct FAudience`

Which players are shown something of the match: FAudience::Only(OwnerId). Visibility::Set gives it to an Actor, one of its components or a group. The rest are never sent what it's of. Simulated code's to make and read; keep one in a UPROPERTY.

| Method | What it does |
|---|---|
| `static FAudience All()` | Every player, those who join later too. |

## Chunks

`namespace Chunks`

An endless world, for simulated code. A Purr Chunk Viewer component (PurrChunkViewer.h) on a player's Actor keeps the chunks around it loaded, and each player is sent the chunks near them alone:

```cpp
ON(EarlySpawned)   void Begin() { Chunks::SetSize(1600); }
ON(ChunkLoading)   void Fill(const FChunkLoading& E) { Chunks::Attach(Match::Spawn<AIsland>(E.Chunk.Center()), E.Chunk); }
ON(ChunkUnloading) void Empty(const FChunkUnloading& E); // Destroys the Actors it attached to it
```

| Method | What it does |
|---|---|
| `void SetSize(float Centimeters)` | How big a chunk is, a side, in centimeters. Say it as the match begins: the chunks there already are stay where they were. |
| `float Size()` | 1600 until it's set. |
| `void SetLinger(int32 Ticks)` | How many ticks a chunk nobody is near is kept. |
| `int32 Linger()` | 60 until it's set. |
| `FIntVector ChunkAt(const FVector& Location)` | Which chunk a place is in, loaded or not. |
| `void Attach(const ASimulatedActor* Actor, const FMatchChunk& Chunk)` | Only the players near the chunk are shown the Actor, from now on. Attach it to the next as it goes from one to another. |

## FMatchChunk

`struct FMatchChunk`

One chunk of an endless world, as it was when it was handed over (Chunks). Keep it in a UPROPERTY of the Actors it has in it, to know which to destroy as it goes.

| Property | What it is |
|---|---|
| `FIntVector At` | Which one it is: its least corner is at At \* Size. |
| `int32 Dimension` | Which of the worlds apart it's in. |
| `FVisibilityGroup Group` | The players near it. Chunks::Attach shows them an Actor. |
| `FAudience Audience` | The same players, as they were then. |
| `float Size` | A side of it, in centimeters. |

| Method | What it does |
|---|---|
| `FString Key() const` | Its name in what is kept of it, "chunk:3,-1,0:0" for the one At 3, -1, 0 of dimension 0. |

## FChunkLoading

`struct FChunkLoading : FMatchEvent`

ON(ChunkLoading): a player came near a chunk there wasn't. Fill it, the same from one time to the next.

| Property | What it is |
|---|---|
| `FMatchChunk Chunk` | The chunk to fill. |

## FChunkUnloading

`struct FChunkUnloading : FMatchEvent`

ON(ChunkUnloading): nobody has been near a chunk for Chunks::Linger ticks, and it goes the next tick. Destroy the Actors in it.

| Property | What it is |
|---|---|
| `FMatchChunk Chunk` | The chunk that goes. |
