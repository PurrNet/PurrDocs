---
description: "API reference of Cheetah for Unreal. The nodes Blueprints have for the match."
---

# Blueprint nodes

To learn how to use this, read [Blueprints](../../unreal/blueprints.md).

## UPurrInputNodes

`class UPurrInputNodes : UBlueprintFunctionLibrary`

The devices of the player whose Actor this is.

| Method | What it does |
|---|---|
| `static void SetInput(const UObject* WorldContextObject, const int32& Input)` | What this machine's player does, from now until the next call. Wire a structure made in the editor, or a C++ struct that derives from FMatchInput, in Event Tick or where it's known. The match reads it from its Simulated Tick node, which is listed with the struct's name. |
| `static bool MatchIsKeyDown(FKey Key)` | Whether the player holds a key or a button. |
| `static bool MatchWasKeyJustPressed(FKey Key)` | Whether the player pressed a key or a button this tick. |
| `static bool MatchWasKeyJustReleased(FKey Key)` | Whether the player let go of a key or a button this tick. |
| `static float MatchInputAxis(FKey Key)` | Gamepad Left Thumbstick X-Axis, Mouse X and the rest. |
| `static FVector2D MatchInputAxis2D(FKey Key)` | Gamepad Left Thumbstick 2D-Axis, Gamepad Right Thumbstick 2D-Axis, Mouse XY 2D-Axis. |
| `static bool MatchActionTriggered(const UInputAction* Action)` | Whether an Enhanced Input action is Triggered, by the player's own mappings. |
| `static bool MatchActionStarted(const UInputAction* Action)` | Whether an Enhanced Input action became Triggered this tick. |
| `static bool MatchActionCompleted(const UInputAction* Action)` | Whether an Enhanced Input action stopped being Triggered this tick. |
| `static float MatchActionAxis(const UInputAction* Action)` | An Axis1D action's value. |
| `static FVector2D MatchActionAxis2D(const UInputAction* Action)` | An Axis2D action's value. |
| `static FVector MatchActionAxis3D(const UInputAction* Action)` | An Axis3D action's value. |
| `static FPlayerCamera MatchGetPlayerCamera(FPlayerID Player)` | What a player sees, as their machine said with its input. Break it for the Location, Rotation, FOV and the rest. |
| `static void MatchGetPlayerViewPoint(FVector& Location, FRotator& Rotation)` | Where the camera of the player whose Actor this is is, and the way it looks. |
| `static FRotator MatchGetControlRotation()` | The Player Controller's: the way the player whose Actor this is aims, whatever the camera does. |
| `static bool MatchDeprojectMousePositionToWorld(FVector& WorldLocation, FVector& WorldDirection)` | Where the player's pointer is in the world: a place at the camera, and the way from there. False with no pointer over the game. |
| `static bool MatchDeprojectScreenPositionToWorld(float ScreenX, float ScreenY, FVector& WorldLocation, FVector& WorldDirection)` | Where a pixel of the player's screen is in the world: a place at the camera, and the way from there. |
| `static bool MatchProjectWorldLocationToScreen(FVector WorldLocation, FVector2D& ScreenLocation)` | The pixel a place is seen at. False behind the camera. |
| `static bool MatchGetHitResultUnderCursor(FHitResult& HitResult, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision under the player's pointer that blocks Channel. |
| `static bool MatchGetHitResultAtScreenPosition(FVector2D ScreenPosition, FHitResult& HitResult, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision at a pixel of the player's screen that blocks Channel. |
| `static bool MatchGetMousePosition(float& LocationX, float& LocationY)` | Where the player's pointer is on their screen, in pixels. False with no pointer over the game. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `static void MatchGetInputTouchState(ETouchIndex::Type FingerIndex, float& LocationX, float& LocationY, bool& bIsCurrentlyPressed)` | Where a finger is on the player's screen, or last was, and whether it's down. |
| `static bool MatchGetHitResultUnderFinger(ETouchIndex::Type FingerIndex, FHitResult& HitResult, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision under a finger that's down, that blocks Channel. |
{% endversion %}

| Method | What it does |
|---|---|
| `static void MatchGetViewportSize(int32& SizeX, int32& SizeY)` | How big the player's screen is, in pixels. |

## UPurrMatchNodes

`class UPurrMatchNodes : UBlueprintFunctionLibrary`

The match, as nodes for graphs that begin at a simulated event.

| Method | What it does |
|---|---|
| `static float MatchDeltaTime()` | A tick's length, in seconds, by the match's time scale: what moves by it slows down and pauses with the match. |
| `static float MatchTime()` | Seconds since the match began, by its time scale: it stands still while the match is paused. |
| `static int32 MatchTick()` | Ticks since the match began. A time scale doesn't change them. |
| `static void MatchSetTimeScale(float Scale = 1)` | How fast the match goes, on every machine: 0 pauses it, 1 is its normal speed, and a number between slows it down. Set Global Time Dilation stays this machine's. |
| `static float MatchTimeScale()` | What Match Set Time Scale last set, 1 until it does. |
| `static float MatchFixedDeltaTime()` | The physics step's length, in seconds, which the time scale doesn't change. |
| `static float MatchFixedTime()` | Seconds the physics has gone through. |
| `static float MatchUnscaledDeltaTime()` | A tick's length, in seconds, whatever the time scale: for a menu's timer in a paused match. |
| `static float MatchUnscaledTime()` | Seconds since the match began, whatever the time scale was. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `static float MatchTimeSinceLevelLoad()` | Seconds of Match Time since simulated code last opened a level, or since the match began. |
{% endversion %}

| Method | What it does |
|---|---|
| `static void MatchFinish()` | Ends the match for everyone, at this tick's end. |
| `static int32 MatchRandomInteger(int32 Min, int32 Max)` | A whole number from Min to Max, both included, the same on every machine. |
| `static float MatchRandomFloat(float Min = 0, float Max = 1)` | The same on every machine. |
| `static bool MatchRewind(FMatchRewind& Past)` | The match's collision as the player who owns this Actor saw it, so a shot is fair to who fired it. Wire Past to the Past of a trace or an overlap (its arrow opens it). False where that's further back than Max Rewind (Project Settings > Plugins > PurrNet Cheetah). What can be shot has Rewind ticked on its Purr Body. |

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `static bool MatchLineTrace(FVector Start, FVector End, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision from Start to End that blocks Channel. Break Hit for where, and whose it is. It passes by Ignore, and by each Actor of an array wired to Actors To Ignore (its arrow opens it). |
| `static bool MatchSphereTrace(FVector Start, FVector End, float Radius, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision that a ball going from Start to End meets, by what blocks Channel. |
| `static bool MatchBoxTrace(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision that a box going from Start to End, turned by Orientation, meets, by what blocks Channel. Half Size is half its size. |
| `static bool MatchCapsuleTrace(FVector Start, FVector End, float Radius, float HalfHeight, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision that an upright capsule going from Start to End meets, by what blocks Channel. Half Height is with its round ends. |
{% endversion %}

{% version range=">=0.51.0" %}
| Method | What it does |
|---|---|
| `static bool MatchActorSweep(AActor* Actor, FVector Start, FVector End, FHitResult& Hit)` | What an Actor's own collision would stop at, moved from Start to End as it is turned. Nothing moves. Each of its shapes meets what it collides with. What it overlaps or touches at Start is passed by. |
| `static bool MatchActorSweepMulti(AActor* Actor, FVector Start, FVector End, TArray<FHitResult>& Hits)` | Everything it would stop at on the way, nearest first: what two of its shapes meet is there twice. |
{% endversion %}

{% version range=">=0.37.0" %}
| Method | What it does |
|---|---|
| `static bool MatchLineTraceMulti(FVector Start, FVector End, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel from Start to End, nearest first, up to the first that blocks it, which is last. Return Value is whether something blocked it. |
| `static bool MatchSphereTraceMulti(FVector Start, FVector End, float Radius, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel on the way of a ball going from Start to End, nearest first, up to the first that blocks it, which is last. |
| `static bool MatchBoxTraceMulti(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel on the way of a box going from Start to End, turned by Orientation, nearest first, up to the first that blocks it, which is last. Half Size is half its size. |
| `static bool MatchCapsuleTraceMulti(FVector Start, FVector End, float Radius, float HalfHeight, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel on the way of an upright capsule going from Start to End, nearest first, up to the first that blocks it, which is last. Half Height is with its round ends. |
| `static bool MatchLineTraceForObjects(FVector Start, FVector End, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object from Start to End, whatever it answers to a channel. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchSphereTraceForObjects(FVector Start, FVector End, float Radius, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object that a ball going from Start to End meets, whatever it answers to a channel. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchBoxTraceForObjects(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object that a box going from Start to End, turned by Orientation, meets, whatever it answers to a channel. Half Size is half its size. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchCapsuleTraceForObjects(FVector Start, FVector End, float Radius, float HalfHeight, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object that an upright capsule going from Start to End meets, whatever it answers to a channel. Half Height is with its round ends. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchLineTraceMultiForObjects(FVector Start, FVector End, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object from Start to End, nearest first. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchSphereTraceMultiForObjects(FVector Start, FVector End, float Radius, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object that a ball going from Start to End meets, nearest first. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchBoxTraceMultiForObjects(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object that a box going from Start to End, turned by Orientation, meets, nearest first. Half Size is half its size. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchCapsuleTraceMultiForObjects(FVector Start, FVector End, float Radius, float HalfHeight, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object that an upright capsule going from Start to End meets, nearest first. Half Height is with its round ends. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchSphereOverlapActors(FVector Location, float Radius, TSubclassOf<ASimulatedActor> Class, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<ASimulatedActor*>& Found, FMatchRewind Past)` | The match's Actors of a class whose collision a ball there meets, one that only overlaps too, and whether there's any. |
| `static bool MatchBoxOverlapActors(FVector Location, FVector Extent, TSubclassOf<ASimulatedActor> Class, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<ASimulatedActor*>& Found, FMatchRewind Past)` | The match's Actors of a class whose collision a box along the world's axes meets, one that only overlaps too, and whether there's any. Extent is half its size. |
| `static bool MatchCapsuleOverlapActors(FVector Location, float Radius, float HalfHeight, TSubclassOf<ASimulatedActor> Class, AActor* Ignore, const TArray<AActor*>& ActorsToIgnore, TArray<ASimulatedActor*>& Found, FMatchRewind Past)` | The match's Actors of a class whose collision an upright capsule meets, one that only overlaps too, and whether there's any. Half Height is with its round ends. |
{% endversion %}

| Method | What it does |
|---|---|
| `static ASimulatedActor* MatchSpawn(TSubclassOf<ASimulatedActor> Class, FVector Location, FRotator Rotation)` | Puts an Actor in the match, at this tick's end. The nodes right after it can use it as any other Actor. |
| `static void MatchSend(const int32& Event)` | Says an event to every Actor that hears it. Wire a Make node of a structure made in the editor, or of a USTRUCT that derives from FMatchEvent. |
| `static void MatchSendTo(ASimulatedActor* Target, const int32& Event)` | Says an event to one Actor alone. |
| `static TArray<ASimulatedActor*> MatchFindAll(TSubclassOf<ASimulatedActor> Class)` | Every Actor of a class, for a For Each Loop. |
| `static void MatchKeep(ASimulatedActor* Actor)` | Keeps an Actor in the match when Open Level opens another level, this Blueprint's own with nothing wired to it. |
| `static FAudience AudienceAll()` | Every player, those who join later too. |
| `static FAudience AudienceNone()` | Nobody. |
| `static FAudience AudienceOnly(FPlayerID Player)` | One player. |
| `static FAudience AudienceFrom(const TArray<FPlayerID>& Players)` | These players. |
| `static void AudienceAdd(UPARAM(ref) FAudience& Audience, FPlayerID Player)` | Adds a player to an audience kept in a variable. What it was given to before keeps the audience it had. |
| `static void AudienceRemove(UPARAM(ref) FAudience& Audience, FPlayerID Player)` | Takes a player out of an audience kept in a variable. What it was given to before keeps the audience it had. |
| `static bool AudienceContains(FAudience Audience, FPlayerID Player)` | Whether a player is in an audience. |
| `static void MatchSetVisibility(ASimulatedActor* Actor, FAudience Audience)` | Which players are shown an Actor of the match. The others are never sent it: on their machines it isn't there. |
| `static void MatchSetVisibilityGroup(ASimulatedActor* Actor, FVisibilityGroup Group)` | Shows an Actor of the match to a group's audience, which Match Set Group Audience changes for all in the group. |
| `static void MatchSetComponentVisibility(ASimulatedActor* Actor, TSubclassOf<USimulatedComponent> ComponentClass, FAudience Audience)` | Which players are shown one simulated component of an Actor, where they see the Actor: its hand of cards. On the others' machines Try Get Component gives nothing for it. |
| `static void MatchSetComponentVisibilityGroup(ASimulatedActor* Actor, TSubclassOf<USimulatedComponent> ComponentClass, FVisibilityGroup Group)` | Which players are shown one simulated component of an Actor, by a group's audience, which Match Set Group Audience changes for all in it. |
| `static void MatchResetComponentVisibility(ASimulatedActor* Actor, TSubclassOf<USimulatedComponent> ComponentClass)` | Whoever is shown the Actor is shown the component again. |
| `static FVisibilityGroup MatchCreateVisibilityGroup(FAudience Audience)` | One audience for many Actors, a team's or a floor's. Keep it in a variable. |
| `static void MatchSetGroupAudience(FVisibilityGroup Group, FAudience Audience)` | Who a group is, from now on: all in it are shown to them alone. |
| `static void MatchDestroyVisibilityGroup(FVisibilityGroup Group)` | No one is shown what is still in it, so give those Actors another first. |
| `static void MatchSetChunkSize(float Centimeters = 1600)` | How big a chunk is, a side, in centimeters: 1600 until it's set. Set it as the match begins: the chunks there already are stay where they were. |
| `static float MatchChunkSize()` | How big a chunk is, a side, in centimeters. |
| `static void MatchSetChunkLinger(int32 Ticks = 60)` | How many ticks a chunk nobody is near is kept: 60 until it's set. |
| `static int32 MatchChunkLinger()` | How many ticks a chunk nobody is near is kept. |
| `static FIntVector MatchChunkAt(FVector Location)` | Which chunk a place is in, loaded or not. |
| `static void MatchAttachToChunk(ASimulatedActor* Actor, const FMatchChunk& Chunk)` | Only the players near the chunk are shown the Actor, from now on: one Match Event Chunk Loading spawns, or one that came into it. |
| `static FVector MatchChunkCenter(const FMatchChunk& Chunk)` | The middle of a chunk in the world. |
| `static FString MatchChunkKey(const FMatchChunk& Chunk)` | Its name in what is kept of it, "chunk:3,-1,0:0" for the one At 3, -1, 0 of dimension 0. |
| `static bool MatchMeshAddBox(UPARAM(ref) FMatchMesh& Mesh, FVector Center, FVector Size)` | Adds a box to a mesh kept in a variable. False, and nothing is added, for a size below 0. |
| `static bool MatchMeshAddGrid(UPARAM(ref) FMatchMesh& Mesh, FVector Center, FVector2D Size, FIntPoint Cells, const TArray<float>& Heights)` | Adds flat ground cut into Cells each way, or a hill where Heights has one for each corner, (X + 1) \* (Y + 1) of them, a row along X, then the next along Y. |
| `static bool MatchMeshAddSphere(UPARAM(ref) FMatchMesh& Mesh, FVector Center, float Radius = 50, int32 Segments = 16, int32 Rings = 8)` | Adds a ball to a mesh kept in a variable, of Segments around (3 or more) and Rings from top to bottom (2 or more). False, and nothing is added, for a number out of range. |
| `static bool MatchMeshAddCylinder(UPARAM(ref) FMatchMesh& Mesh, FVector Center, float Radius = 50, float Height = 100, int32 Segments = 16)` | Upright, along Z. |
| `static void MatchMeshAppend(UPARAM(ref) FMatchMesh& Mesh, const FMatchMesh& Other)` | Adds all of another mesh. |
| `static void MatchMeshTransform(UPARAM(ref) FMatchMesh& Mesh, FVector Offset, FRotator Rotation, FVector Scale = FVector(1, 1, 1))` | Every vertex scaled, then turned, then moved. |
| `static int32 MatchMeshWeld(UPARAM(ref) FMatchMesh& Mesh, float Tolerance = 0.1f)` | Vertices nearer than Tolerance, with the same normal and UV, made one. Gives how many went. |
| `static void MatchMeshFlipWinding(UPARAM(ref) FMatchMesh& Mesh)` | Each triangle and normal turned over. |
| `static void MatchMeshRecalculateNormals(UPARAM(ref) FMatchMesh& Mesh)` | Gives each vertex the normal of the triangles it's a corner of. |
| `static bool MatchMeshRecalculateTangents(UPARAM(ref) FMatchMesh& Mesh)` | From its UVs and Normals: false, and nothing changed, without both. |
| `static void MatchMeshClear(UPARAM(ref) FMatchMesh& Mesh)` | Empties the mesh. |
| `static int32 MatchMeshTriangleCount(const FMatchMesh& Mesh)` | How many triangles the mesh has. |
| `static bool MatchMeshIsValid(const FMatchMesh& Mesh)` | Whether every index is a vertex's, every point a number, and every list is one a vertex or empty. |
| `static FBox MatchMeshGetBounds(const FMatchMesh& Mesh)` | The smallest box around it. |
| `static TArray<int32> MatchMeshGetTriangles(const FMatchMesh& Mesh)` | Its triangles in the order Unreal draws them, for Create Mesh Section's Triangles in Event Tick or an event of this machine's. |

{% version range=">=0.57.0" %}
| Method | What it does |
|---|---|
| `static EPathStatus MatchNavigationFindPath(FVector From, FVector To, TArray<FVector>& Corners, FName Agent = NAME_None, int32 AreaMask = -1)` | The points to walk to in turn over the ground the level's Nav Mesh Bounds Volumes have made, the start's and the end's included. Agent is one of Project Settings > Navigation System's, None for the first. Area Mask has a bit for each area it may walk (Match Navigation Area Mask): -1 is every one. |
| `static bool MatchNavigationNearest(FVector Point, FVector& OnGround, FName Agent = NAME_None, int32 AreaMask = -1)` | The point of that ground nearest Point. False for no ground, and it's Point then. |
| `static bool MatchNavigationRaycast(FVector From, FVector To, FVector& Stop, FName Agent = NAME_None, int32 AreaMask = -1)` | Whether that ground ends on the way from From straight to To. Stop is where, or To. |
| `static int32 MatchNavigationAreaMask(TSubclassOf<UNavAreaBase> Area)` | The bit an Area Mask has for an area: Bitwise OR a few for those alone, and Bitwise NOT for all the others. |
{% endversion %}

{% version range=">0.58.0" %}
| Method | What it does |
|---|---|
| `static void MatchNavigationSetGround(ASimulatedActor* Actor, const FMatchNavMesh& Ground, float Radius = 50)` | Gives an Actor ground made in the match, in the Actor's own space, from the next tick on (Match Nav Mesh From Mesh). It goes where the Actor does and with it, and a Purr Path Following and the nodes above walk it as they do the level's. An empty one takes away what it had. Radius is of those who walk it: what blocks the ground there is passed by that far. |
| `static void MatchNavigationSetObstacle(ASimulatedActor* Actor, const FMatchNavObstacle& Obstacle)` | Blocks the ground where an Actor is, as long as it's there: a crate set down, a wall just built. Every path goes round it, and it goes where the Actor does. An Actor has one, and another takes its place. The level's NavMesh needs its Runtime Generation set to Dynamic Modifiers Only or Dynamic. |
| `static void MatchNavigationRemoveObstacle(ASimulatedActor* Actor)` | Takes away what Match Navigation Set Obstacle gave it. |
| `static void MatchNavigationSetLinks(ASimulatedActor* Actor, const TArray<FNavigationLink>& Links)` | Gives an Actor links that paths go over from the next tick on, as a Nav Link Proxy's simple ones, in the Actor's own space: a plank just laid, a rope let down. They go where the Actor does and with it. Others take the place of those it was given, and an empty list takes them away. |
{% endversion %}

| Method | What it does |
|---|---|
| `static FMatchNavMesh MatchNavMeshFromMesh(const FMatchMesh& Mesh)` | What the match's AI walks over: the mesh's triangles that face up. |
| `static EPathStatus MatchNavMeshFindPath(const FMatchNavMesh& Nav, FVector From, FVector To, TArray<FVector>& Corners, int32 AreaMask = -1)` | The points to walk to in turn, the start's and the end's included, each on the ground. Area Mask has a bit for each area it may walk: -1 is every one. |
| `static int32 MatchNavMeshNearest(const FMatchNavMesh& Nav, FVector Point, FVector& OnSurface, int32 AreaMask = -1)` | The point of the ground nearest Point, and the triangle it's on: -1 for no ground. |
| `static bool MatchNavMeshRaycast(const FMatchNavMesh& Nav, FVector From, FVector To, FVector& Stop, int32 AreaMask = -1)` | Whether the ground ends on the way from From straight to To. Stop is where, or To. |
| `static int32 MatchNavMeshTriangleCount(const FMatchNavMesh& Nav)` | How many triangles the ground to walk on has. |
| `static void RestartStateMachine(FName Machine)` | Enters this Actor's state again at its State Machine node's next run, though it hasn't changed: Exit, then Enter. Machine is the node's Machine Name, None for the Blueprint's only one. |
| `static int32 TicksInState(FName Machine)` | Ticks since this Actor's machine entered its state: 0 in the tick it did. Machine is the node's Machine Name, None for the Blueprint's only one. |

{% version range="[0.58.0]" %}
| Method | What it does |
|---|---|
| `static void MatchNavigationSetGround(ASimulatedActor* Actor, const FMatchNavMesh& Ground)` | Gives an Actor ground made in the match, in the Actor's own space, from the next tick on (Match Nav Mesh From Mesh). It goes where the Actor does and with it, and a Purr Path Following and the nodes above walk it as they do the level's. An empty one takes away what it had. |
{% endversion %}

{% version range="<0.37.0" %}
| Method | What it does |
|---|---|
| `static bool MatchLineTrace(FVector Start, FVector End, AActor* Ignore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision from Start to End that blocks Channel. Break Hit for where, and whose it is. |
| `static bool MatchSphereTrace(FVector Start, FVector End, float Radius, AActor* Ignore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision that a ball going from Start to End meets, by what blocks Channel. |
| `static bool MatchBoxTrace(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, AActor* Ignore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision that a box going from Start to End, turned by Orientation, meets, by what blocks Channel. Half Size is half its size. |
| `static bool MatchCapsuleTrace(FVector Start, FVector End, float Radius, float HalfHeight, AActor* Ignore, FHitResult& Hit, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | The first of the match's collision that an upright capsule going from Start to End meets, by what blocks Channel. Half Height is with its round ends. |
| `static bool MatchLineTraceMulti(FVector Start, FVector End, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel from Start to End, nearest first, up to the first that blocks it, which is last. Return Value is whether something blocked it. |
| `static bool MatchSphereTraceMulti(FVector Start, FVector End, float Radius, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel on the way of a ball going from Start to End, nearest first, up to the first that blocks it, which is last. |
| `static bool MatchBoxTraceMulti(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel on the way of a box going from Start to End, turned by Orientation, nearest first, up to the first that blocks it, which is last. Half Size is half its size. |
| `static bool MatchCapsuleTraceMulti(FVector Start, FVector End, float Radius, float HalfHeight, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past, TEnumAsByte<ECollisionChannel> Channel = ECC_Visibility)` | What overlaps Channel on the way of an upright capsule going from Start to End, nearest first, up to the first that blocks it, which is last. Half Height is with its round ends. |
| `static bool MatchLineTraceForObjects(FVector Start, FVector End, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object from Start to End, whatever it answers to a channel. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchSphereTraceForObjects(FVector Start, FVector End, float Radius, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object that a ball going from Start to End meets, whatever it answers to a channel. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchBoxTraceForObjects(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object that a box going from Start to End, turned by Orientation, meets, whatever it answers to a channel. Half Size is half its size. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchCapsuleTraceForObjects(FVector Start, FVector End, float Radius, float HalfHeight, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, FHitResult& Hit, FMatchRewind Past)` | The first of these kinds of object that an upright capsule going from Start to End meets, whatever it answers to a channel. Half Height is with its round ends. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchLineTraceMultiForObjects(FVector Start, FVector End, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object from Start to End, nearest first. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchSphereTraceMultiForObjects(FVector Start, FVector End, float Radius, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object that a ball going from Start to End meets, nearest first. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchBoxTraceMultiForObjects(FVector Start, FVector End, FVector HalfSize, FRotator Orientation, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object that a box going from Start to End, turned by Orientation, meets, nearest first. Half Size is half its size. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchCapsuleTraceMultiForObjects(FVector Start, FVector End, float Radius, float HalfHeight, const TArray<TEnumAsByte<EObjectTypeQuery>>& ObjectTypes, AActor* Ignore, TArray<FHitResult>& Hits, FMatchRewind Past)` | Each of these kinds of object that an upright capsule going from Start to End meets, nearest first. Half Height is with its round ends. Wire a Make Array to Object Types and choose them there. |
| `static bool MatchSphereOverlapActors(FVector Location, float Radius, TSubclassOf<ASimulatedActor> Class, AActor* Ignore, TArray<ASimulatedActor*>& Found, FMatchRewind Past)` | The match's Actors of a class whose collision a ball there meets, one that only overlaps too, and whether there's any. |
| `static bool MatchBoxOverlapActors(FVector Location, FVector Extent, TSubclassOf<ASimulatedActor> Class, AActor* Ignore, TArray<ASimulatedActor*>& Found, FMatchRewind Past)` | The match's Actors of a class whose collision a box along the world's axes meets, one that only overlaps too, and whether there's any. Extent is half its size. |
| `static bool MatchCapsuleOverlapActors(FVector Location, float Radius, float HalfHeight, TSubclassOf<ASimulatedActor> Class, AActor* Ignore, TArray<ASimulatedActor*>& Found, FMatchRewind Past)` | The match's Actors of a class whose collision an upright capsule meets, one that only overlaps too, and whether there's any. Half Height is with its round ends. |
{% endversion %}

{% version range=">0.58.0" %}
## UPurrPacketNodes

`class UPurrPacketNodes : UBlueprintFunctionLibrary`

Packets between the players' machines, outside the match, as nodes.

| Method | What it does |
|---|---|
| `static bool SendPacket(const UObject* WorldContextObject, const int32& Packet)` | Sends a packet from this machine to every other player's, outside the match: for a voice chat, a cursor, typing. Wire a structure made in the editor, or a C++ struct that derives from FMatchPacket. Their On Packet event for that structure gets it. It may be lost, and nothing in the match may hang on it. At most 512 bytes, and 60 a second of each type. False where it wasn't sent, and the Output Log says why. |
| `static bool SendPacketToPlayer(const UObject* WorldContextObject, const int32& Packet, FPlayerID Player)` | Sends a packet to one player's machine alone, as Send Packet does to everyone else's. |
| `static bool SendPacketToPlayers(const UObject* WorldContextObject, const int32& Packet, const TArray<FPlayerID>& Players)` | Sends a packet to these players' machines, as Send Packet does to everyone else's: a team's voice chat. An empty array is nobody. |
{% endversion %}

{% version range=">=0.53.0" %}
## UPurrJoinMatch

`class UPurrJoinMatch : UPurrSessionNode`

Join Match and Connect To Match: nodes that go on once this machine is in the match, or isn't.

| Event | When it happens |
|---|---|
| `FPurrSessionNodeDone OnJoined` | This machine is in the match. |
| `FPurrSessionNodeDone OnFailed` | It isn't: Message has why, in words to show the player. |
{% endversion %}

{% version range=">=0.53.0" %}
## UPurrOpenMatch

`class UPurrOpenMatch : UPurrSessionNode`

Open Match: a node that goes on once others can join, or can't.

| Event | When it happens |
|---|---|
| `FPurrSessionNodeDone OnOpened` | Others can join the match, with Room. |
| `FPurrSessionNodeDone OnFailed` | They can't: Message has why, in words to show the player. |
{% endversion %}
