# Input Handling

Input handling in PurrDiction centers around the generic `PredictedIdentity<INPUT, STATE>` base class. Implement `GetFinalInput(ref INPUT input)` to gather input for the next simulation tick, and optionally `UpdateInput(ref INPUT input)` to cache edge‑triggered inputs (e.g., key down) from Unity’s frame loop.

To refer to predicted objects in input or state, see [Predicted Object References](predicted-object-references.md).

***

**Key Concepts**

- `INPUT` must be a struct implementing `IPredictedData`.
- Implement `protected virtual void GetFinalInput(ref INPUT input)` to populate inputs deterministically each tick.
- Use `protected virtual void UpdateInput(ref INPUT input)` inside Unity’s frame loop to accumulate one‑shot inputs.
- Use `protected virtual void SanitizeInput(ref INPUT input)` to clamp or normalize values for determinism.

***

**Basic Example**

```csharp
public struct SimpleWASDInput : IPredictedData {
    public NormalizedFloat horizontal;
    public NormalizedFloat vertical;
    public bool jump;
    public bool dash;
    public void Dispose() {}
}

public class SimpleCC : PredictedIdentity<SimpleWASDInput, SimpleCCState>
{
    protected override void GetFinalInput(ref SimpleWASDInput input)
    {
        input.horizontal = Input.GetAxisRaw("Horizontal");
        input.vertical   = Input.GetAxisRaw("Vertical");
        input.dash       = Input.GetKey(KeyCode.LeftShift);
    }

    protected override void UpdateInput(ref SimpleWASDInput input)
    {
        // Edge-triggered input is cached here and consumed once per tick
        input.jump |= Input.GetKeyDown(KeyCode.Space);
    }

    protected override void SanitizeInput(ref SimpleWASDInput input)
    {
        var move = Vector2.ClampMagnitude(new Vector2(input.horizontal, input.vertical), 1f);
        input.horizontal = move.x;
        input.vertical   = move.y;
    }
}
```

***

**Reading Input From Another Component**

Your input handler doesn't need to be a `PredictedIdentity`. Only the predicted script that consumes the input does. `GetFinalInput` and `UpdateInput` can read from any component: your own `InputHandler`, Unity's `PlayerInput`, or anything else.

This works because PurrDiction only calls them on the peer that controls the identity: the owner, or the server for objects without an owner. `GetFinalInput` runs once for each new tick. The result is sanitized, saved in the input history, and sent to the server. Rollbacks replay the saved input and never call `GetFinalInput` again, so your input component is never rolled back.

```csharp
public class PlayerInputHandler : MonoBehaviour
{
    public Vector2 Move => new Vector2(Input.GetAxisRaw("Horizontal"), Input.GetAxisRaw("Vertical"));
    public bool Dash => Input.GetKey(KeyCode.LeftShift);
    public bool JumpPressedThisFrame => Input.GetKeyDown(KeyCode.Space);
}

public class PlayerMovement : PredictedIdentity<SimpleWASDInput, SimpleCCState>
{
    [SerializeField] private PlayerInputHandler _input;

    protected override void GetFinalInput(ref SimpleWASDInput input)
    {
        var move = _input.Move;
        input.horizontal = move.x;
        input.vertical   = move.y;
        input.dash       = _input.Dash;
    }

    protected override void UpdateInput(ref SimpleWASDInput input)
    {
        input.jump |= _input.JumpPressedThisFrame;
    }

    protected override void Simulate(SimpleWASDInput input, ref SimpleCCState state, float delta)
    {
        // Use `input` here, never `_input`.
    }
}
```

- Copy everything the simulation needs into `INPUT`. Don't read the input component in `Simulate`. Replays, the server, and other clients simulate this identity too, and there the component has stale values or no values at all.
- Read one-shot inputs (key down, `WasPressedThisFrame`) in `UpdateInput`, which runs every frame. Reading them in `GetFinalInput` misses presses that happen on frames without a tick.
- Keep anything that must roll back in `STATE`, not in the input component. That includes cooldowns, ammo, and charge timers.
- Don't make the input handler a `PredictedIdentity` just to hold input. Each identity with input uploads its own input every tick.

***

**Extrapolation and Repeat**

- Remote players can use extrapolated input if the latest input is missing.
- Control behavior via fields on `PredictedIdentity<INPUT, STATE>`:
  - Extrapolate Input: enables extrapolation for remote input.
  - Repeat Input Factor: caps how long a prior input can be reused (see below).
- Override `ModifyExtrapolatedInput(ref INPUT input)` to disable non‑continuous inputs during extrapolation (e.g., `jump = false`).

**Repeat Input Factor**

When a peer simulates an identity it doesn't own and has no input for that tick, it reuses the nearest known input. Repeat Input Factor sets how far away that input may be:

```
maxTicks = ceil(repeatInputFactor * 10 / (tickDelta * 60))
```

That works out to about `repeatInputFactor / 6` seconds at any tick rate. Past that, the identity simulates with default input instead.

| Repeat Input Factor | Reuse window | At 60 Hz |
| --- | --- | --- |
| 0.8 (default) | ~133 ms | 8 ticks |
| 3 | ~0.5 s | 30 ticks |
| 6 | ~1 s | 60 ticks |
| 60 | ~10 s | 600 ticks |

This mostly matters on clients for other players' objects under `FullPrediction`. There, a remote player's newest known input is about a round trip old, so the client fills the gap up to the present by repeating it:

- **Too low for your ping:** the window ends before the present, and the remote player gets default input for the rest of the gap. They seem to stop or coast until verified state corrects them.
- **Too high:** a released key or changed direction keeps being applied for the whole window. The remote player overshoots, then snaps back when the real input arrives. A value like 60 keeps a stale input alive for about 10 seconds, far longer than any network gap.

Keep it near the default. Raise it only enough to cover your expected round trip (for example, about 1.5 for 250 ms). If remote players still overshoot at high ping, don't predict them. Use [`PredictedIfOwned`](prediction-policies.md) so remote copies follow verified server state without guessing their input.

The owner always uses its own recorded input, so this setting never affects the local player. On the server, missing client input is governed by the Prediction Manager's **Extrapolate Missing Inputs** setting: when it's on, the server repeats the client's last input until a new one arrives. When it's off, the server uses default input.

***

**Missing Input vs Released Input**

When there is no input to use for a tick, `Simulate` gets the default `INPUT`. This happens, for example, to remote players past the repeat window, and on the server when **Extrapolate Missing Inputs** is off. In a default struct a `bool` is `false`, so a held key looks released even though the player never let go.

Make the field nullable to tell the two apart. `null` means no input arrived, `false` means the key is up. Keep the last known value in `STATE`, so it rolls back with everything else:

```csharp
public struct SlideInput : IPredictedData
{
    public bool? slide;
    public void Dispose() {}
}

public struct SlideState : IPredictedData<SlideState>
{
    public bool sliding;
    public void Dispose() {}
}

public class PlayerSlide : PredictedIdentity<SlideInput, SlideState>
{
    protected override void GetFinalInput(ref SlideInput input)
    {
        // Always set it, so null only ever means "missing"
        input.slide = Input.GetKey(KeyCode.LeftControl);
    }

    protected override void Simulate(SlideInput input, ref SlideState state, float delta)
    {
        if (input.slide.HasValue)
            state.sliding = input.slide.Value;

        // Use state.sliding from here on
    }
}
```

- The held value stays on until new input or verified state arrives. If the player released the key in the meantime, the remote copy slides too far and is then corrected. Where stopping is the safer guess, treat `null` as released instead.
- Keep one-shot inputs like jump as a plain `bool`. For those, missing input should mean "not pressed".

***

**Sending the Camera as Input**

If the simulation depends on where the camera looks, such as a player that always faces the camera's forward, send the camera's rotation as input. The camera itself doesn't need to be predicted. It can stay a normal `MonoBehaviour` that exists only on the local machine, and it can switch between third person and a fixed view without the simulation knowing.

This example goes on an object with a [`PredictedTransform`](built-in-components/predicted-transform.md), which stores the rotation and rolls it back:

```csharp
public struct LookInput : IPredictedData
{
    public Quaternion? cameraRotation;
    public void Dispose() {}
}

public struct LookState : IPredictedData<LookState>
{
    public void Dispose() {}
}

public class PlayerLook : PredictedIdentity<LookInput, LookState>
{
    protected override void GetFinalInput(ref LookInput input)
    {
        var cam = Camera.main;
        if (cam)
            input.cameraRotation = cam.transform.rotation;
    }

    protected override void SanitizeInput(ref LookInput input)
    {
        if (!input.cameraRotation.HasValue)
            return;

        // Ignore anything that isn't a valid rotation (zero, NaN)
        var rotation = input.cameraRotation.Value;
        if (!(Mathf.Abs(Quaternion.Dot(rotation, rotation) - 1f) < 0.01f))
            input.cameraRotation = null;
    }

    protected override void Simulate(LookInput input, ref LookState state, float delta)
    {
        // No input for this tick: keep facing the same way
        if (!input.cameraRotation.HasValue)
            return;

        var forward = input.cameraRotation.Value * Vector3.forward;
        forward.y = 0f;

        if (forward.sqrMagnitude > 0.0001f)
            transform.rotation = Quaternion.LookRotation(forward);
    }
}
```

- The field is nullable for the same reason as above. A plain `Quaternion` defaults to all zeros, which isn't a valid rotation.
- Send the rotation itself, not the mouse movement. Repeating a rotation keeps the player facing the same way, while repeating mouse movement keeps turning them.
- Never read the camera in `Simulate`. The server and other clients don't have this player's camera.
- To follow the player smoothly, move the camera after the player's visuals are updated, for example from the player's [`LateUpdateView`](views-and-interpolation.md).
- If the player has a `Rigidbody`, set its `rotation` in `Simulate` instead of `transform.rotation`.
- A `Quaternion` is 16 bytes. If you only need the horizontal direction, send the yaw as a `float?` instead.

***

**Redundancy and Bandwidth**

Input travels over unreliable channels; redundancy replaces reliable delivery:

- Each upload carries a short window of recent ticks (sized from the adaptive input margin, clamped between 4 and 32 ticks), so a lost packet is repaired by the next one.
- Within a packet, a tick whose serialized input matches the previous tick costs a single repeat bit; held or idle inputs are nearly free.
- Server frames echo only the newest input per identity, written as a delta against the input block the client last acknowledged, with the same repeat‑bit shortcut when it is unchanged, so input cost in server frames does not grow with ping.
- The client resends its current window every 20 ms until a newer one replaces it; the server discards resends that contain no new ticks before parsing them.

Worst‑case upload cost is the redundancy window times the serialized input size times the tick rate. Keep `INPUT` structs small and stable; a field that changes every tick defeats the repeat‑bit compression.

Inputs for `DeterministicIdentity<INPUT, STATE>` are the exception: it exposes the same input API, but the server re‑sends every tick of its input until the client acknowledges, because every peer must simulate from identical inputs. See [Deterministic Identity](deterministic-identity.md).

***

**Diagnostics**

`PredictionManager` exposes read‑only counters for input traffic:

- `inputRedundancyTickCount`: the upload redundancy window in ticks at the current tick rate.

{% version range="<1.4.0" %}

- `guaranteedInputHistorySystems`: how many registered systems ride the guaranteed input transcript instead of the newest‑only path.

{% endversion %}

{% version range=">=1.4.0" %}

- `inputHistorySystems`: how many registered input‑bearing systems there are. Every authoritative input is now retained for verification, so this replaces the old `guaranteedInputHistorySystems` counter.

{% endversion %}

- `inputSendsTotal`, `inputBytesSentTotal`, `inputTicksSentTotal`: cumulative sends, payload bytes, and window ticks uploaded.

***

**Why This Pattern**

- Determinism: All input used in simulation is captured, sanitized, and stored per tick.
- One‑shot safety: Edge‑triggered inputs are gathered in `UpdateInput` and consumed once, preventing repeats.
- Flexibility: Works with any control scheme while keeping authoritative reconciliation stable.
