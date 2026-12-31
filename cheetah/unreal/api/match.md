---
description: "API reference of Cheetah for Unreal. The match, what lives in it, and how it runs."
---

# Match, entities and settings

To learn how to use this, read [What every simulated object has](../../simulated-code/simulated-scripts/members.md), [Spawning objects](../../simulated-code/spawning.md) or [Match settings](../../multiplayer/settings.md).

## Match

`namespace Match`

The match, for simulated code.

| Method | What it does |
|---|---|
| `float DeltaTime()` | A tick's length, in seconds, by the match's time scale: what moves by it slows down and pauses with the match. |
| `float Time()` | Seconds since the match began, by its time scale: it stands still while the match is paused. |
| `int32 Tick()` | Ticks since the match began. A time scale doesn't change them. |
| `void SetTimeScale(float Scale)` | How fast the match goes, on every machine: 0 pauses it, 1 is its normal speed, and a number between slows it down. It's the match's own, sent and rolled back with it, and Unreal's Set Global Time Dilation stays this machine's. |
| `float TimeScale()` | What SetTimeScale last set, 1 until it does. |
| `float FixedDeltaTime()` | The physics step's length, in seconds, which the time scale doesn't change: a slow match has fewer steps. |
| `float FixedTime()` | Seconds the physics has gone through. |
| `float UnscaledDeltaTime()` | A tick's length, in seconds, whatever the time scale: for a menu's timer in a paused match. |
| `float UnscaledTime()` | Seconds since the match began, whatever the time scale was. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `float TimeSinceLevelLoad()` | Seconds of Match::Time() since simulated code last opened a level, or since the match began. |
{% endversion %}

| Method | What it does |
|---|---|
| `float Dt()` | The tick's own length, as UnscaledDeltaTime. |
| `float T()` | The ticks' own seconds, as UnscaledTime. |
| `void Finish()` | Ends the match for everyone, at this tick's end. Each machine's session says that it finished. |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `T& Result()` | What the match comes to: the one value of your USTRUCT that derives from FMatchResult. Simulated code sets it in any tick, Match::Result&lt;FRaceResult>().Winner = OwnerId;, and this machine's own code reads it, still after the match, for a winner screen. |
{% endversion %}

| Method | What it does |
|---|---|
| `FMatchTask Wait(float Seconds)` | co_await Match::Wait(1.5f): goes on that many seconds of the match later, and a tick later at the soonest. |
| `FMatchTask NextTick()` | co_await Match::NextTick(): goes on in the next tick. |

{% version range=">=0.42.0" %}
| Method | What it does |
|---|---|
| `FMatchTask WaitUntil(TFunctionRef<bool()> Ready)` | co_await Match::WaitUntil(\[this\] { return bReady; }): goes on once it says yes, asked at once and then each tick, and a tick later at the soonest. |
| `FMatchTask WaitWhile(TFunctionRef<bool()> Busy)` | co_await Match::WaitWhile(\[this\] { return bBusy; }): goes on once it says no, asked right away and then each tick, and a tick later at the soonest. |
{% endversion %}

| Method | What it does |
|---|---|
| `int32 RandRange(int32 Min, int32 Max)` | A whole number from Min to Max, both included, the same on every machine. |
| `float FRand()` | From 0 to 1. |
| `FVector VRand()` | A direction, of length 1. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `bool LineTrace(FHitResult& Hit, const FVector& Start, const FVector& End, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision from Start to End that blocks Channel. Where it met is in Hit's ImpactPoint, ImpactNormal, Location, Distance and Time, and GetActor() is nothing for scenery. |
| `bool SphereTrace(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision that a ball going from Start to End meets, by what blocks Channel. |
| `bool BoxTrace(FHitResult& Hit, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision that a box going from Start to End, turned by Orientation, meets, by what blocks Channel. HalfSize is half its size. |
| `bool CapsuleTrace(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision that an upright capsule going from Start to End meets, by what blocks Channel. HalfHeight is with its round ends. |
| `bool LineTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel from Start to End, nearest first, up to the first that blocks it, which is last. Says whether something blocked it: Hits may have what it only overlapped, its bBlockingHit false, when nothing did. |
| `bool SphereTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel on the way of a ball going from Start to End, nearest first, up to the first that blocks it, which is last. |
| `bool BoxTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel on the way of a box going from Start to End, turned by Orientation, nearest first, up to the first that blocks it, which is last. HalfSize is half its size. |
| `bool CapsuleTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const FActorsToIgnore& Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel on the way of an upright capsule going from Start to End, nearest first, up to the first that blocks it, which is last. HalfHeight is with its round ends. |
| `bool LineTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | The first of these kinds of object from Start to End, whatever it answers to a channel: ECC_Pawn, ECC_TO_BITFIELD(ECC_Pawn) \| ECC_TO_BITFIELD(ECC_Vehicle), or FCollisionObjectQueryParams::AllDynamicObjects. |
| `bool SphereTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | The first of these kinds of object that a ball going from Start to End meets, whatever it answers to a channel. |
| `bool BoxTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | The first of these kinds of object that a box going from Start to End, turned by Orientation, meets, whatever it answers to a channel. HalfSize is half its size. |
| `bool CapsuleTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | The first of these kinds of object that an upright capsule going from Start to End meets, whatever it answers to a channel. HalfHeight is with its round ends. |
| `bool LineTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | Each of these kinds of object from Start to End, nearest first. |
| `bool SphereTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | Each of these kinds of object that a ball going from Start to End meets, nearest first. |
| `bool BoxTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | Each of these kinds of object that a box going from Start to End, turned by Orientation, meets, nearest first. HalfSize is half its size. |
| `bool CapsuleTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const FCollisionObjectQueryParams& Objects, const FActorsToIgnore& Ignore = nullptr)` | Each of these kinds of object that an upright capsule going from Start to End meets, nearest first. HalfHeight is with its round ends. |
{% endversion %}

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `bool ActorSweep(FHitResult& Hit, const AActor* Actor, const FVector& Start, const FVector& End)` | What an Actor's own collision would stop at, moved from Start to End as it is turned, every shape of it at once: FHitResult Hit; if (Match::ActorSweep(Hit, this, GetActorLocation(), GetActorLocation() + Motion)) ... Nothing moves. Each shape meets what it collides with, by its own responses, so there's no channel to give. Hit's Location is where the Actor would be. What it overlaps or touches at Start is passed by, and so is what it only overlaps on the way. |
| `bool ActorSweepMulti(TArray<FHitResult>& Hits, const AActor* Actor, const FVector& Start, const FVector& End)` | Everything it would stop at on the way, nearest first: what two of its shapes meet is there twice. |
{% endversion %}

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `bool SphereOverlapActors(TArray<T>& Found, const FVector& Location, float Radius, const FActorsToIgnore& Ignore = nullptr)` | Fills Found with the match's Actors of its class whose collision a ball there meets, one that only overlaps too, and says whether there's any: TArray&lt;AHero\*> Near; if (Match::SphereOverlapActors(Near, At, 300, this)) ... Each is there once, in an order that is the same on every machine and isn't by how near it is. Passes by Ignore. |
| `bool BoxOverlapActors(TArray<T>& Found, const FVector& Location, const FVector& Extent, const FActorsToIgnore& Ignore = nullptr)` | Fills Found with the match's Actors of its class whose collision a box along the world's axes meets, one that only overlaps too, and says whether there's any. Extent is half its size. |
| `bool CapsuleOverlapActors(TArray<T>& Found, const FVector& Location, float Radius, float HalfHeight, const FActorsToIgnore& Ignore = nullptr)` | Fills Found with the match's Actors of its class whose collision an upright capsule meets, one that only overlaps too, and says whether there's any. HalfHeight is with its round ends. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool Rewind(FMatchRewind& Past)` | Past is the match's collision as the player who owns this Actor saw it when they gave this tick's input, so a shot is fair to who fired it: if (Match::Rewind(Past) && Past.LineTrace(Hit, From, To, this)) ... False where that's further back than Max Rewind (Project Settings > Plugins > PurrNet Cheetah), and for an Actor with no owner. |

{% version range=">=0.52.0" %}
| Method | What it does |
|---|---|
| `FCapsuleMove MoveCapsule(const FVector& Motion, float MaxStepHeight = 45, float WalkableFloorAngle = 45, const FVector& PlaneNormal = FVector::ZeroVector)` | Takes this Actor along Motion as far as its capsule can go: it slides along walls, climbs steps up to MaxStepHeight where it goes sideways, and takes ground steeper than WalkableFloorAngle for a wall. The capsule stands up however the Actor is turned. With a PlaneNormal it keeps to the upright plane that faces that way, for a side scroller: (0, 1, 0) for the XZ plane. A UPurrCharacterMovement walks by this; call it to write a movement of your own. |
{% endversion %}

| Method | What it does |
|---|---|
| `FVector FloorMotion()` | How far what this Actor's capsule stands on goes this tick, where it touches it, in cm: a lift that code moves, a disc that turns, a body the physics moves. Zero on what stands still, and in the air. Where a later method moves the lift, the next tick gives that way, so a movement that asks in each tick is one tick behind it and never left. |
| `float CapsuleHalfHeight()` | Half of how tall this Actor's capsule is, its round ends included. 0 with no capsule. |
| `bool SetCapsuleHalfHeight(float HalfHeight)` | Makes this Actor's capsule that tall. Its feet and the Actor stay where they are: the capsule's middle goes down or up. False, and nothing changes, where something over it leaves no room to grow. |
| `float GravityZ()` | The World Settings' gravity, in cm/s2: -980 as Unreal has it. |
| `T* Spawn(const FTransform& Place)` | Puts an Actor in the match, at this tick's end. The lines right after it can use it as any other Actor. |
| `T* Spawn(const TSubclassOf<T>& Class, const FTransform& Place)` | Puts an Actor of the class that Class holds in the match: a C++ one's, or a Blueprint's with the values it sets. Nothing, and nullptr, where Class is empty. |
| `TArray<T*> FindAll()` | Every Actor of a class: for (AHero\* Hero : Match::FindAll&lt;AHero>()). Or every component of one, or every UPurrWheelComponent. |
| `void Keep(const AActor* Actor)` | Keeps an Actor in the match when a level opens, at this tick's end, as Unity's DontDestroyOnLoad: Match::Keep(this). It lives on in each level after, until destroyed. |
| `void Send(const T& Event)` | Says an event to every Actor that hears it. |

{% version range="<0.52.0" %}
| Method | What it does |
|---|---|
| `FCapsuleMove MoveCapsule(const FVector& Motion, float MaxStepHeight = 45, float WalkableFloorAngle = 45)` | Takes this Actor along Motion as far as its capsule can go: it slides along walls, climbs steps up to MaxStepHeight where it goes sideways, and takes ground steeper than WalkableFloorAngle for a wall. The capsule stands up however the Actor is turned. A UPurrCharacterMovement walks by this; call it to write a movement of your own. |
{% endversion %}

{% version range="<0.37.0" %}
| Method | What it does |
|---|---|
| `bool LineTrace(FHitResult& Hit, const FVector& Start, const FVector& End, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision from Start to End that blocks Channel. Where it met is in Hit's ImpactPoint, ImpactNormal, Location, Distance and Time, and GetActor() is nothing for scenery. |
| `bool SphereTrace(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision that a ball going from Start to End meets, by what blocks Channel. |
| `bool BoxTrace(FHitResult& Hit, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision that a box going from Start to End, turned by Orientation, meets, by what blocks Channel. HalfSize is half its size. |
| `bool CapsuleTrace(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | The first of the match's collision that an upright capsule going from Start to End meets, by what blocks Channel. HalfHeight is with its round ends. |
| `bool LineTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel from Start to End, nearest first, up to the first that blocks it, which is last. Says whether something blocked it: Hits may have what it only overlapped, its bBlockingHit false, when nothing did. |
| `bool SphereTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel on the way of a ball going from Start to End, nearest first, up to the first that blocks it, which is last. |
| `bool BoxTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel on the way of a box going from Start to End, turned by Orientation, nearest first, up to the first that blocks it, which is last. HalfSize is half its size. |
| `bool CapsuleTraceMulti(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const AActor* Ignore = nullptr, ECollisionChannel Channel = ECC_Visibility)` | What overlaps Channel on the way of an upright capsule going from Start to End, nearest first, up to the first that blocks it, which is last. HalfHeight is with its round ends. |
| `bool LineTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | The first of these kinds of object from Start to End, whatever it answers to a channel: ECC_Pawn, ECC_TO_BITFIELD(ECC_Pawn) \| ECC_TO_BITFIELD(ECC_Vehicle), or FCollisionObjectQueryParams::AllDynamicObjects. |
| `bool SphereTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | The first of these kinds of object that a ball going from Start to End meets, whatever it answers to a channel. |
| `bool BoxTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | The first of these kinds of object that a box going from Start to End, turned by Orientation, meets, whatever it answers to a channel. HalfSize is half its size. |
| `bool CapsuleTraceForObjects(FHitResult& Hit, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | The first of these kinds of object that an upright capsule going from Start to End meets, whatever it answers to a channel. HalfHeight is with its round ends. |
| `bool LineTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | Each of these kinds of object from Start to End, nearest first. |
| `bool SphereTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | Each of these kinds of object that a ball going from Start to End meets, nearest first. |
| `bool BoxTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, const FVector& HalfSize, const FRotator& Orientation, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | Each of these kinds of object that a box going from Start to End, turned by Orientation, meets, nearest first. HalfSize is half its size. |
| `bool CapsuleTraceMultiForObjects(TArray<FHitResult>& Hits, const FVector& Start, const FVector& End, float Radius, float HalfHeight, const FCollisionObjectQueryParams& Objects, const AActor* Ignore = nullptr)` | Each of these kinds of object that an upright capsule going from Start to End meets, nearest first. HalfHeight is with its round ends. |
| `bool SphereOverlapActors(TArray<T>& Found, const FVector& Location, float Radius, const AActor* Ignore = nullptr)` | Fills Found with the match's Actors of its class whose collision a ball there meets, one that only overlaps too, and says whether there's any: TArray&lt;AHero\*> Near; if (Match::SphereOverlapActors(Near, At, 300, this)) ... Each is there once, in an order that is the same on every machine and isn't by how near it is. Passes by Ignore. |
| `bool BoxOverlapActors(TArray<T>& Found, const FVector& Location, const FVector& Extent, const AActor* Ignore = nullptr)` | Fills Found with the match's Actors of its class whose collision a box along the world's axes meets, one that only overlaps too, and says whether there's any. Extent is half its size. |
| `bool CapsuleOverlapActors(TArray<T>& Found, const FVector& Location, float Radius, float HalfHeight, const AActor* Ignore = nullptr)` | Fills Found with the match's Actors of its class whose collision an upright capsule meets, one that only overlaps too, and says whether there's any. HalfHeight is with its round ends. |
{% endversion %}

## ASimulatedActor

`class ASimulatedActor : AActor`

An Actor the match simulates. Its UPROPERTYs are the match's: the same on every machine, and rolled back. A member without one is this machine's alone.

| Property | What it is |
|---|---|
| `FPlayerID OwnerId` | Whose it is. FPlayerID() for nobody's. |

{% version range=">=0.37.0" %}
| Property | What it is |
|---|---|
| `float GetLifeSpan() const` | The seconds of the match's it has left, 0 where it has no end. Simulated code only. |
{% endversion %}

| Method | What it does |
|---|---|
| `bool IsOwner() const` | Whether it's this machine's player's. |
| `T* TryGetComponent() const` | Its simulated component of a class, or nothing where it has none or this machine isn't shown it (Visibility::Set&lt;UHand>): what a hand or a HUD asks before it draws one. |
| `void GiveOwnership(FPlayerID Player)` | Gives it to a player, with the simulated Actors attached to it. Simulated code only. |
| `void RemoveOwnership()` | Makes it nobody's. Simulated code only. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `void SetLifeSpan(float InLifespan)` | Destroys it in so many seconds of the match's, 0 for never. Its class's own is Initial Life Span. Simulated code only. |
| `void GetAttachedActors(TArray<T>& Found, bool bResetArray = true, bool bRecursivelyIncludeAttachedActors = false) const` | What's attached to it, of the class it's asked for: TArray&lt;AHero\*> Riders; GetAttachedActors(Riders). In simulated code and in this machine's own. |
{% endversion %}

| Method | What it does |
|---|---|
| `void SendCommand(const TGiven&... Given) const` | Sends one of this Actor's COMMAND methods to the match, which runs it on every machine: from a button, an input event, or anything else of this machine's. Hero->SendCommand&lt;&AHero::Restart>(5). One WithSender isn't given who: the match knows. Calling the method itself changes nothing in the match. |
| `void Send(const T& Event)` | Says an event to this Actor alone. Simulated code only. |
| `void SimulatedTick()` | Each tick of the match, the same on every machine: SIMULATE(). |
| `void SimulatedTickWithOwner()` | Each tick, for an Actor a player owns, whose input it reads: SIMULATE(WithOwner). |
| `void OnSpawned()` | As it comes to be in the match: ON(Spawned). |
| `void OnMatchDestroyed()` | As it leaves the match: ON(Destroyed). |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `void OnPlayerJoined(FPlayerID Player, bool bRejoined)` | A player joined the match: ON(PlayerJoined). Rejoined: they were in this match before, and what it keeps of theirs is theirs still. |
{% endversion %}

| Method | What it does |
|---|---|
| `void OnPlayerLeft(FPlayerID Player)` | A player left the match: ON(PlayerLeft). |

## USimulatedComponent

`class USimulatedComponent : UActorComponent`

A part of a simulated Actor, with UPROPERTYs of the match's and SIMULATE, ON and COMMAND methods of its own: health, an inventory, anything several Actors have. It's on the Actor's own entity, so a member that holds one is always this Actor's, and an Actor has one of a class.

| Method | What it does |
|---|---|
| `ASimulatedActor* GetOwner() const` | The Actor this is a part of. |
| `void SendCommand(const TGiven&... Given) const` | Sends one of this component's COMMAND methods to the match: Hero->Health->SendCommand&lt;&UHealth::Refill>(5) |
| `void SimulatedTick()` | Each tick of the match, the same on every machine: SIMULATE(). |
| `void SimulatedTickWithOwner()` | Each tick, where a player owns the Actor, whose input it reads: SIMULATE(WithOwner). |
| `void OnSpawned()` | As its Actor comes to be in the match: ON(Spawned). |
| `void OnMatchDestroyed()` | As its Actor leaves the match: ON(Destroyed). |

{% version range=">=0.47.0" %}
| Method | What it does |
|---|---|
| `void OnPlayerJoined(FPlayerID Player, bool bRejoined)` | A player joined the match: ON(PlayerJoined). Rejoined: they were in this match before, and what it keeps of theirs is theirs still. |
{% endversion %}

| Method | What it does |
|---|---|
| `void OnPlayerLeft(FPlayerID Player)` | A player left the match: ON(PlayerLeft). |

## FPurrEntity

`struct FPurrEntity`

An entity of the match, the same for its whole life.

## FPlayerID

`struct FPlayerID`

A player of the match. Its default is nobody.

## UPurrSettings

`class UPurrSettings : UDeveloperSettings`

Project Settings > Plugins > PurrNet Cheetah.

| Property | What it is |
|---|---|
| `int32 MaxPlayers` | The most players in a match. Network traffic grows with the square of it. Players need builds with the same value to play together. |

{% version range=">=0.48.0" %}
| Property | What it is |
|---|---|
| `int32 Timeout` | How many seconds a player can go silent before they're dropped from the match, and how long players wait for a silent host. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `EPurrLateJoiners LateJoiners` | How a player who joins a Consensus match under way gets its state. Each player's machine goes by its own. UPurrMatch::SetLateJoiners changes it for the next join. |
| `int32 LateJoinLimit` | With Late Joiners at Checked, how many seconds a joining player's machine may take to play the match from its start. If it would take longer, they take a player's copy of the match instead. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool bHostMigration` | When the host leaves, another player's machine takes the match over. It can only restore what that player could see, so leave it off in a game that hides state from players. |

{% version range=">=0.52.0" %}
| Property | What it is |
|---|---|
| `bool bPropagateOwnership` | Giving an Actor an owner, or taking it away, does the same for the simulated Actors attached to it. Turn it off to give each one its own. |
{% endversion %}

| Property | What it is |
|---|---|
| `float MaxRewind` | How far back Match::Rewind can look, for lag compensation. 0 keeps no history. |

{% version range=">=0.57.0" %}
| Property | What it is |
|---|---|
| `EPurrPrediction Prediction` | How clients keep up with the match. Rollback predicts everything, Delay nothing, and Owned what the player owns. Every machine in a match needs a build with the same. |
| `float PredictionRange` | How far from this player's Actors a client predicts. Actors farther away show their last confirmed state. 0 predicts everything. |
{% endversion %}

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `bool bEarlyInputs` | Players hear each other's inputs a little before the tick they're for, as they reach the host or the relay. Clients then guess less and other players look more up to date. Turn it off in a game where a changed client that sees an input a moment early would be unfair. |
{% endversion %}

{% version range=">=0.44.0" %}
| Property | What it is |
|---|---|
| `float CorrectionSmoothing` | How softly Actors move to their right place after a wrong prediction. 1 adapts to the player's ping, 2 takes twice as long, 0 jumps at once. Changes only what this machine shows. UPurrMatch::SetCorrectionSmoothing changes it while playing. |
{% endversion %}

{% version range=">=0.58.0" %}
| Property | What it is |
|---|---|
| `bool bSeparateThread` | Runs the simulation on its own thread, so a slow tick doesn't hold up the frame. What you see is one frame later, or more while ticks are slow. UPurrMatch::SetSeparateThread changes it while playing. |
{% endversion %}

{% version range=">=0.38.0" %}
| Property | What it is |
|---|---|
| `bool bUnrealCollision` | Keeps Unreal's own collision on simulated Actors, beside the match's. Off, many of them cost Unreal far less to move, and your own line traces, overlaps and clicks don't hit them: the match's still do. A component can turn its own back on from BeginPlay, as a ragdoll does. |
{% endversion %}

| Property | What it is |
|---|---|
| `FString ProjectKey` | The public key of the purrnet.dev project this game's matches are counted for. Empty: rooms for testing alone, which a packaged game's Consensus matches can't open. |
| `EPurrHostingMode HostingMode` | Who runs this game's matches. Consensus works without a Project Key while you play in the editor. A packaged game needs one, and its build registered with that project: Play and packaging register them with the account signed in to Tools > PurrNet > PurrNet Packages. |
| `FString Region` | Where a Consensus match runs, by the name PurrLay gives the region, such as france. Empty: the region that answers this player first. |
| `TSoftClassPtr<UMatchAuthenticator> Authenticator` | The class that checks who may join a match. None: anyone who has the game. |

{% version range=">=0.42.0" %}
| Property | What it is |
|---|---|
| `int32 StartServerFlags` | The games that start a level's match by themselves, as its server. With the client flags too, a game runs the match and plays in it. Without them it runs the match with no player of its own. A game neither names is in no match until your code calls UPurrMatch: clear them for a game whose menu opens its matches. |
| `int32 StartClientFlags` | The games that join that match by themselves. In Single Player and Consensus nobody hosts, so either flag starts it: with Consensus, whoever comes first opens your own test room and the others join it. |
{% endversion %}

{% version range=">=0.56.0" %}
| Property | What it is |
|---|---|
| `FString ServerAddress` | Where the games that Start Client Flags name join the dedicated server. 127.0.0.1 is this computer, where Play runs it as Start Server Flags name the editor. |
| `int32 ServerPort` | The port that server listens on. |
{% endversion %}

| Property | What it is |
|---|---|
| `bool bDesyncCheck` | Runs each tick of the match twice, and says in the Output Log where the two came out differently: what would desync another player's machine. For finding one, as it costs each tick twice. Shipping games never run it. |

{% version range=">0.58.0" %}
| Property | What it is |
|---|---|
| `bool bSendTelemetry` | Sends PurrNet anonymous usage data, such as Cheetah's version and how many players a match has. Never names, room codes or anything a player types. Packaged games send it too. |
{% endversion %}

{% version range=">=0.57.0" %}
## EPurrPrediction

`enum EPurrPrediction`

How players' machines keep up with the match.

| Value | What it means |
|---|---|
| `Rollback` | Little or no input delay: a client guesses the other players' inputs, and runs ticks again when a guess was wrong. |
| `Delay` | Never guesses. Input is delayed until it reaches the host in time. |
| `Owned` | Predicts the Actors this player owns and those attached to them, and shows everything else from the host's confirmed ticks. |
{% endversion %}

{% version range=">=0.52.0" %}
## FTrackedTransform

`struct FTrackedTransform`

Where something tracked in the real world is and how it's turned (a headset, a hand, a phone), as a UPROPERTY of your FMatchInput. It's sent in small steps, a tenth of a millimetre unless meta = (Precision = 0.001) says coarser, in metres from 0.0001 to 0.1. On a bad connection it stays where it was last known, and other players' follow their motion for a moment. Set it from the tracked component's relative transform, so it's relative to the play area:

```cpp
Rig.LeftHand = FTrackedTransform(LeftController->GetRelativeTransform());
```

| Property | What it is |
|---|---|
| `FVector Location` | Where it is, from the middle of the play area. |
| `FQuat Rotation` | How it's turned in the play area. |
{% endversion %}

## FMatchTask

`struct FMatchTask`

What a simulated method that waits returns: FMatchTask Reload() { co_await Match::Wait(1.5f); Ammo = 6; }. Reload(); starts one, which runs until its first wait and goes on by itself. Keep what it returns in a UPROPERTY to stop it or wait for it. It ends with its Actor.

| Method | What it does |
|---|---|
| `bool IsRunning() const` | Whether it has started and has more to do. Simulated code only. |
| `void Cancel()` | Ends it where it waits. One that is done is left as it is. Simulated code only. |

{% version range=">=0.47.0" %}
## FMatchResult

`struct FMatchResult`

What the match's result derives from: who won, the scores, how long it took. A game has one. Simulated code sets it, or changes it as the match goes on, and what the tick of Match::Finish() leaves in it is final.

```cpp
USTRUCT(BlueprintType) struct FRaceResult : public FMatchResult { GENERATED_BODY()  UPROPERTY() FPlayerID Winner; };
Match::Result<FRaceResult>().Winner = OwnerId;   // In simulated code
```

Tick, a widget and other code of this machine's read it by the same line, still after the match. It holds what means something then: players, numbers, bool, text, enums, vectors, and structs, arrays, sets and maps of those. An Actor is gone by then.
{% endversion %}
