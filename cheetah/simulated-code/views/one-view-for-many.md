---
description: Update the screen for many simulated objects from one place, such as a minimap or name tags.
---

# Show many objects with one view

A [view method](../views.md#update-the-ui-every-frame) belongs to one object. For a minimap or name tags, you can write one view for all of them.

{% tabs %}
{% tab title="Unity" %}
Make the view `static`, and take what you want to show as parameters:

```csharp
public static class KnightViews
{
    [View]
    static void ShowSpeed(Knight knight, PurrRigidbody body) =>
        knight.label.text = body.linearVelocity.magnitude.ToString("0");
}
```

It runs every frame, once for each knight that has a body.
{% endtab %}
{% tab title="Godot" %}
On a `SimulatedSystem`, make `_process` static, and take what you want to show as parameters:

{% code title="knight_views.gd" %}
```gdscript
class_name KnightViews
extends SimulatedSystem


static func _process(_delta: float, knight: Knight) -> void:
	(knight.get_node("Label") as Label3D).text = str(knight.hp)
```
{% endcode %}

It runs every frame, once for each knight. Add another parameter, such as `hp: Health`, to get only the knights that have that component.
{% endtab %}
{% tab title="Godot C#" %}
Make the view `static`, and take the object as a parameter:

{% code title="KnightViews.cs" %}
```csharp
public static class KnightViews
{
    [View]
    static void ShowHealth(Knight knight) =>
        knight.Label.Text = knight.Hp.ToString();
}
```
{% endcode %}

It runs every frame, once for each knight.
{% endtab %}
{% tab title="Three.js" %}
Make the view `static`, and take what you want to show as parameters:

{% code title="knight_views.ts" %}
```ts
import { Physics3D, Simulated, view } from "@purrnet/cheetah";
import { Knight } from "./knight.js";
import { minimap } from "./ui.js";

export class KnightViews extends Simulated {
    @view static show(knight: Knight, body: Physics3D.Body) {
        minimap.draw(knight.position, body.velocity);
    }
}
```
{% endcode %}

It runs every frame, once for each knight that has a body. `minimap` is your page's own code.
{% endtab %}
{% tab title="Unreal" %}
Loop over them in any `Tick`, such as your HUD's:

```cpp
for (TActorIterator<AKnight> It(GetWorld()); It; ++It)
{
	Minimap->Show(It->GetActorLocation(), It->Hp);
}
```

It finds each knight on this player's screen.

For thousands of them, `UPurrMatch::CopyTo` reads one field of all of them in one call. In a Blueprint, use **Copy Match Field**.
{% endtab %}
{% endtabs %}

Like any view, it can't change the match.

{% tabs %}
{% tab title="Unity" %}
## Update thousands of objects

Write `[View, Native]` on a static view to run it as native code on several threads. It can read the match and change `[Local]` fields:

```csharp
public struct FighterRow : IRow
{
    public Fighter fighter;
}

public class Fighter : SimulatedIdentity
{
    [Local] public float flash;

    [View, Native]
    static void Fade(Query<FighterRow> fighters)
    {
        foreach (ref var f in fighters.Parallel())
            f.fighter.flash = Mathf.Max(0, f.fighter.flash - 0.1f);
    }
}
```

`FighterRow` says what each object must have. See [Many objects](../many-objects.md).
{% endtab %}
{% tab title="Godot" %}
## Listen to a signal of all of them

Name the signal by its class. This function runs for every knight that takes damage:

{% code title="knight_effects.gd" %}
```gdscript
class_name KnightEffects
extends SimulatedSystem


#@on(Knight.hit) @local
static func show_damage(damage: int, knight: Knight) -> void:
	print(knight.name, " took ", damage, " damage")
```
{% endcode %}

It gets the signal's values first, then the node that emitted it.
{% endtab %}
{% tab title="Godot C#" %}
## Update thousands of objects

Write `[View, Native]` on a static view to run it as native code on several threads. It can read the match and change `[Local]` fields:

{% code title="Fighter.cs" %}
```csharp
public struct FighterRow : IRow
{
    public Fighter Fighter;
}

public partial class Fighter : SimulatedIdentity
{
    [Local] public float Flash;

    [View, Native]
    static void Fade(Query<FighterRow> fighters)
    {
        foreach (ref var f in fighters.Parallel())
            f.Fighter.Flash = Mathf.Max(0, f.Fighter.Flash - 0.1f);
    }
}
```
{% endcode %}

`FighterRow` says what each node must have. See [Many objects](../many-objects.md).
{% endtab %}
{% tab title="Three.js" %}
## Draw thousands that look the same

For hundreds or thousands of crates or bullets, draw them all in one call. Give the page one geometry and one material for all of them:

```ts
const box = new BoxGeometry(), wood = new MeshStandardMaterial();
const crates = sim.instances(Crate, box, wood);
```

The match places each one. `crates` is an `InstancedMesh` of Three.js, so you can color each crate. `brown` and `yellow` are Three.js colors:

```ts
sim.entities(Crate).forEach((crate, i) => {
    crates.setColorAt(i, crate.open ? brown : yellow);
});
if (crates.instanceColor) crates.instanceColor.needsUpdate = true;
```

* **Do this every frame,** after `sim.frame()`. The numbers change when a crate is destroyed.
* **They have no model each,** so a `@view` can't take the model as a parameter.
* **With Babylon.js,** pass one mesh: `sim.instances(Crate, mesh)`.
{% endtab %}
{% endtabs %}

## Next

* [Showing the match on screen](../views.md): the view of one object.
* [Many objects](../many-objects.md): simulate thousands of objects.
* [Hide information from players](../../multiplayer/hiding-state.md): keep secrets off other machines.
