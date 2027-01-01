---
description: Write each state as a class with its own fields and its own enter, tick and exit.
---

# A class for each state

When a state has fields that no other state needs, give each state its own class. For simpler objects, [use an enum](../state-machines.md).

{% tabs %}
{% tab title="Godot / Unreal" %}
{% hint style="info" %}
This page is for Unity, Godot C# and Three.js. In your engine, [use an enum](../state-machines.md), and keep the fields on the object.
{% endhint %}
{% endtab %}
{% endtabs %}

## Write the states

{% tabs %}
{% tab title="Unity" %}
The base class is your own, so add what your game needs:

{% code title="WolfState.cs" %}
```csharp
public abstract class WolfState
{
    public virtual void Enter(Wolf wolf) { }
    public virtual void Tick(Wolf wolf) { }
    public virtual void Exit(Wolf wolf) { }
}

public class WanderState : WolfState
{
    public override void Tick(Wolf wolf)
    {
        if (wolf.seesPrey) wolf.ChangeState(new HuntState());
    }
}

public class HuntState : WolfState
{
    public float time;

    public override void Enter(Wolf wolf)
    {
        wolf.speed = 6;
        wolf.Howl();
    }

    public override void Tick(Wolf wolf)
    {
        time += Match.deltaTime;
        if (time > 3) wolf.ChangeState(new WanderState());
    }

    public override void Exit(Wolf wolf) => wolf.speed = 0;
}
```
{% endcode %}

## Run the current state

{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    public bool seesPrey;
    public float speed;
    public AudioSource howl;
    WolfState state;

    [On<Events.EarlySpawned>]
    void Begin() => ChangeState(new WanderState());

    [Simulate]
    void Think() => state.Tick(this);

    public void ChangeState(WolfState next)
    {
        state?.Exit(this);
        state = next;
        state.Enter(this);
    }

    [ViewCall]
    public void Howl() => howl.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Godot C#" %}
The base class is your own, so add what your game needs:

{% code title="WolfState.cs" %}
```csharp
public abstract class WolfState
{
    public virtual void Enter(Wolf wolf) { }
    public virtual void Tick(Wolf wolf) { }
    public virtual void Exit(Wolf wolf) { }
}

public class WanderState : WolfState
{
    public override void Tick(Wolf wolf)
    {
        if (wolf.SeesPrey) wolf.ChangeState(new HuntState());
    }
}

public class HuntState : WolfState
{
    public float Time;

    public override void Enter(Wolf wolf)
    {
        wolf.Speed = 6;
        wolf.Howl();
    }

    public override void Tick(Wolf wolf)
    {
        Time += Match.DeltaTime;
        if (Time > 3) wolf.ChangeState(new WanderState());
    }

    public override void Exit(Wolf wolf) => wolf.Speed = 0;
}
```
{% endcode %}

## Run the current state

{% code title="Wolf.cs" %}
```csharp
public partial class Wolf : SimulatedIdentity
{
    public bool SeesPrey;
    public float Speed;
    [Export] public AudioStreamPlayer3D HowlSound;
    WolfState state;

    [On<Events.EarlySpawned>]
    void Begin() => ChangeState(new WanderState());

    [Simulate]
    void Think() => state.Tick(this);

    public void ChangeState(WolfState next)
    {
        state?.Exit(this);
        state = next;
        state.Enter(this);
    }

    [ViewCall]
    public void Howl() => HowlSound.Play();
}
```
{% endcode %}
{% endtab %}
{% tab title="Three.js" %}
The base class is your own, so add what your game needs:

{% code title="wolf-state.ts" %}
```ts
import { Match } from "@purrnet/cheetah";
import type { Wolf } from "./wolf.js";

export abstract class WolfState {
    enter(wolf: Wolf): void {}
    tick(wolf: Wolf): void {}
    exit(wolf: Wolf): void {}
}

export class WanderState extends WolfState {
    override tick(wolf: Wolf): void {
        if (wolf.seesPrey) wolf.changeState(new HuntState());
    }
}

export class HuntState extends WolfState {
    time = 0;

    override enter(wolf: Wolf): void {
        wolf.speed = 6;
        wolf.howl();
    }

    override tick(wolf: Wolf): void {
        this.time += Match.deltaTime;
        if (this.time > 3) wolf.changeState(new WanderState());
    }

    override exit(wolf: Wolf): void {
        wolf.speed = 0;
    }
}
```
{% endcode %}

## Run the current state

{% code title="wolf.ts" %}
```ts
import {
    Events, on, Simulated, simulate, viewCall,
} from "@purrnet/cheetah";
import { howling } from "./sounds.js";
import { WanderState, type WolfState } from "./wolf-state.js";

export class Wolf extends Simulated {
    seesPrey = false;
    speed = 0;
    state: WolfState | null = null;

    @on(Events.EarlySpawned) begin(): void {
        this.changeState(new WanderState());
    }

    @simulate think(): void {
        this.state?.tick(this);
    }

    changeState(next: WolfState): void {
        this.state?.exit(this);
        this.state = next;
        this.state.enter(this);
    }

    @viewCall howl(): void {
        howling.play();
    }
}
```
{% endcode %}

To ask which state is on, use `instanceof`: `this.state instanceof HuntState`. Your page can do that too.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Unity / Godot C# / Three.js" %}
## Good to know

* **Return right after you change the state.** The old state doesn't exist any more, so using its fields after the change gives an error.
* **To keep a state's fields between visits,** create all states once in a list, and keep the number of the current one. The state's methods can change that number, but not the list.
* **State classes can't have type parameters,** such as `State<T>`.
{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Three.js" %}
## Use one machine many times

You can also write the machine as a small class, and give an object as many as it needs:

{% code title="bear.ts" %}
```ts
import {
    Match, Simulated, simulate, type f32, type i32,
} from "@purrnet/cheetah";

export class Machine {
    state: i32 = 0;
    private since = 0;

    change(next: i32) {
        if (this.state === next) return;
        this.state = next;
        this.since = Match.time;
    }

    seconds(): f32 {
        return Match.time - this.since;
    }
}

export enum Bite { Ready, Rest }

export class Bear extends Simulated {
    bite = new Machine();
    bites: i32 = 0;

    @simulate think() {
        if (this.bite.state === Bite.Rest) {
            if (this.bite.seconds() > 2) this.bite.change(Bite.Ready);
            return;
        }
        this.bites++;
        this.bite.change(Bite.Rest);
    }
}
```
{% endcode %}

Write `this.bite` wherever you use it. Copying it to a variable gives an error (PTS0002).
{% endtab %}
{% tab title="Unity" %}
## Coming from PurrDiction

In PurrDiction, each state is a `PredictedStateNode` component. In Cheetah, it is an ordinary class, or a value of an enum:

| PurrDiction | Cheetah |
|---|---|
| `Enter()`, `Exit()` | Methods that your `ChangeState` calls |
| `StateSimulate(...)` | A method that your `[Simulate]` method calls |
| `ViewEnter(false)`, `ViewExit(false)` | A `[ViewCall]` method that you call as you enter or leave |
| `ViewEnter(true)`, `ViewExit(true)` | `[OnChanged(nameof(state)), Local, Verified]` on an enum field |
| `StateUpdateView(...)` | A `[View]` method that checks the state |
| `machine.SetState(node)` | `ChangeState(new HuntState())` |
| The state's own data struct | Fields of the state's class |
{% endtab %}
{% endtabs %}

## Next

* [State machines](../state-machines.md): the short version, with an enum.
* [Behavior trees](../behavior-trees.md): AI that chooses between actions by priority.
