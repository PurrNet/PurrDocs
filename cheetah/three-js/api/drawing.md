---
description: "API reference of Cheetah for the web. What shows a match with your engine: a model for each entity, moved to where the match has it."
---

# Drawing packages

To learn how to use this, read [Installation](../../three-js/installation.md).

## @purrnet/three

### ModelFactory

`type ModelFactory = (entity: Entity) => Object3D`

Makes the model for one entity. Runs once, when the entity first shows.

### Simulation

`class Simulation extends ModelSimulation<Object3D>`

Runs the game and shows its entities with Three.js models.

| Property | What it is |
|---|---|
| `scene: Object3D` | Where the game's models go. |

| Method | What it does |
|---|---|
| `instances<D extends EntityDefinition>(def: DefinedEntity<D>, geometry: BufferGeometry, material: Material \| Material[]): InstancedMesh`<br>`instances<V>(component: Component<V>, geometry: BufferGeometry, material: Material \| Material[]): InstancedMesh` | Shows every entity of `component` with one geometry and material, all in one draw call: for hundreds or thousands that look the same, where `models` makes a Mesh of each. The match places them, and instance `i` is `sim.entities(component)[i]`: color it by that number (`setColorAt`), and a ray's hit names it (`hit.instanceId`). There's no model of each, so a [`@view`](attributes.md#view) that takes one is refused, and `modelOf` gives none. If an entity matches two calls of this or of `models`, the first one shows it. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `instances<T extends Simulated>(type: abstract new (...args: never[]) => T, geometry: BufferGeometry, material: Material \| Material[]): InstancedMesh` | Shows every entity of `component` with one geometry and material, all in one draw call: for hundreds or thousands that look the same, where `models` makes a Mesh of each. The match places them, and instance `i` is `sim.entities(component)[i]`: color it by that number (`setColorAt`), and a ray's hit names it (`hit.instanceId`). There's no model of each, so a [`@view`](attributes.md#view) that takes one is refused, and `modelOf` gives none. If an entity matches two calls of this or of `models`, the first one shows it. |
{% endversion %}

| Method | What it does |
|---|---|
| `frame(): void` | Runs a frame: reads the page's devices, runs the ticks that are due and updates the models. The camera the scene was last drawn with (`renderer.render(scene, camera)`) is what `devices.camera` asks in an input's sample, unless the page named one (`Simulation.load(game, { scene, camera })`, `sim.camera(camera)`). |

{% version range="<0.59.0" %}
| Method | What it does |
|---|---|
| `instances<T extends Simulated>(type: abstract new () => T, geometry: BufferGeometry, material: Material \| Material[]): InstancedMesh` | Shows every entity of `component` with one geometry and material, all in one draw call: for hundreds or thousands that look the same, where `models` makes a Mesh of each. The match places them, and instance `i` is `sim.entities(component)[i]`: color it by that number (`setColorAt`), and a ray's hit names it (`hit.instanceId`). There's no model of each, so a [`@view`](attributes.md#view) that takes one is refused, and `modelOf` gives none. If an entity matches two calls of this or of `models`, the first one shows it. |
{% endversion %}

### ThreeLoadOptions

`interface ThreeLoadOptions extends LoadOptions`

Options for [`Simulation.load`](session.md#simulation), with the scene for the game's models.

It has everything [`LoadOptions`](session.md#loadoptions) has, and:

| Property | What it is |
|---|---|
| `scene: Object3D` | Where the game's models go: the scene or any object in it. |

## @purrnet/r3f

### Entities

`Entities<E extends Kind>({ of, children }: EntitiesProps<E>): ReactNode`

Shows each entity of a class with what its function returns, in a group the match moves every frame. The function runs when an entity comes, and again when the component around it renders.

### EntitiesProps

`interface EntitiesProps<E>`

What `<Entities>` takes.

| Property | What it is |
|---|---|
| `of: E` | The simulated class, [`defineEntity`](attributes.md#defineentity) or component whose entities to show. |
| `children: (entity: Shows<E>) => ReactNode` | What shows one of them. Its place is the entity's: (0, 0, 0) is where the match has it. |

### Shows

```ts
type Shows<E> = E extends abstract new (...args: never[]) => infer T ? T : E extends DefinedEntity<infer D> ? EntityInstance<D> : Entity
```

What `<Entities of={...}>` hands its function: the class's object, or the entity.

### Simulation

`type Simulation = ReactNode`

Runs the game while it's mounted, a frame of it before each of the canvas's. A page has one. An error, in loading or from the running game, is thrown to the nearest error boundary.

### SimulationProps

`interface SimulationProps extends LoadOptions`

What `<Simulation>` takes: the game, and [`Simulation.load`](session.md#simulation)'s options, which are read once, as it loads.

It has everything [`LoadOptions`](session.md#loadoptions) has, and:

| Property | What it is |
|---|---|
| `game: Game` | The game to run: `import { game } from "./game/game.js"`. Another one closes the match and loads that. |
| `children?: ReactNode` | What shows the match. They render once it has loaded. |
| `fallback?: ReactNode` | What to show while it loads. |

### useMatch

`useMatch<T>(read: (sim: Simulation) => T): T | undefined`

What `read` returns of the match, or undefined until it has loaded. It's read after every frame, and the component renders again only when it's another value: return a number, a string, or an array of them or of entities. Works outside `<Canvas>` too, as for a HUD.

### useSimulation

`useSimulation(): Simulation | null`

The running simulation, or null until it has loaded. For its commands and `sim.modelOf`, in events and `useFrame`. Works outside `<Canvas>` too.

## @purrnet/babylon

### BabylonLoadOptions

`interface BabylonLoadOptions extends LoadOptions`

Options for [`Simulation.load`](session.md#simulation), with the scene the game's models are in.

It has everything [`LoadOptions`](session.md#loadoptions) has, and:

| Property | What it is |
|---|---|
| `scene: Scene` | The scene that shows the match, with `useRightHandedSystem` set. The match closes when it's disposed. |

### ModelFactory

`type ModelFactory = (entity: Entity) => TransformNode`

Makes the model for one entity. Runs once, when the entity first shows.

### Simulation

`class Simulation extends ModelSimulation<TransformNode>`

Runs the game and shows its entities with Babylon.js meshes. A model is disposed with its entity.

| Property | What it is |
|---|---|
| `scene: Scene` | The scene that shows the match. |

| Method | What it does |
|---|---|
| `instances<D extends EntityDefinition>(def: DefinedEntity<D>, mesh: Mesh): Mesh`<br>`instances<V>(component: Component<V>, mesh: Mesh): Mesh` | Shows every entity of `component` with one mesh, all in one draw call: for hundreds or thousands that look the same, where `models` has a mesh of each. They're Babylon.js's thin instances, which the match places: instance `i` is `sim.entities(component)[i]`, for a color (`thinInstanceSetAttributeAt`) and for a pick (`pick.thinInstanceIndex`). There's no model of each, so a [`@view`](attributes.md#view) that takes one is refused, and `modelOf` gives none. If an entity matches two calls of this or of `models`, the first one shows it. The mesh is disposed as the match closes. |

{% version range=">=0.59.0" %}
| Method | What it does |
|---|---|
| `instances<T extends Simulated>(type: abstract new (...args: never[]) => T, mesh: Mesh): Mesh` | Shows every entity of `component` with one mesh, all in one draw call: for hundreds or thousands that look the same, where `models` has a mesh of each. They're Babylon.js's thin instances, which the match places: instance `i` is `sim.entities(component)[i]`, for a color (`thinInstanceSetAttributeAt`) and for a pick (`pick.thinInstanceIndex`). There's no model of each, so a [`@view`](attributes.md#view) that takes one is refused, and `modelOf` gives none. If an entity matches two calls of this or of `models`, the first one shows it. The mesh is disposed as the match closes. |
{% endversion %}

| Method | What it does |
|---|---|
| `frame(): void` | Runs a frame. Call it before `scene.render()`. Once the scene has been disposed it does nothing. |

{% version range="<0.59.0" %}
| Method | What it does |
|---|---|
| `instances<T extends Simulated>(type: abstract new () => T, mesh: Mesh): Mesh` | Shows every entity of `component` with one mesh, all in one draw call: for hundreds or thousands that look the same, where `models` has a mesh of each. They're Babylon.js's thin instances, which the match places: instance `i` is `sim.entities(component)[i]`, for a color (`thinInstanceSetAttributeAt`) and for a pick (`pick.thinInstanceIndex`). There's no model of each, so a [`@view`](attributes.md#view) that takes one is refused, and `modelOf` gives none. If an entity matches two calls of this or of `models`, the first one shows it. The mesh is disposed as the match closes. |
{% endversion %}

## @purrnet/phaser

### Model

`type Model = Phaser.GameObjects.GameObject & Phaser.GameObjects.Components.Transform`

What can show an entity: a game object with a place, like a Sprite, a Container, a Rectangle or a Text.

### ModelFactory

`type ModelFactory = (entity: Entity) => Model`

Makes the model for one entity. Runs once, when the entity first shows.

### PhaserLoadOptions

`interface PhaserLoadOptions extends LoadOptions`

Options for [`Simulation.load`](session.md#simulation), with the scene the game's models are in.

It has everything [`LoadOptions`](session.md#loadoptions) has, and:

| Property | What it is |
|---|---|
| `scene: Phaser.Scene` | The scene that shows the match: `this`, in its `create()`. The match closes when the scene shuts down. |
| `pixelsPerUnit?: number` | How many of the scene's pixels one unit of the match is. Default: 100. Leave it out with `purr({ pixels: true })`, where the match counts in pixels itself. |

### Simulation

`class Simulation extends ModelSimulation<Model>`

Runs the game and shows its entities with Phaser's game objects. The match has y up and counts in units, and Phaser has y down and counts in pixels: places are turned over and multiplied here, so a sprite stays upright and is drawn in pixels. With `purr({ pixels: true })` the match counts as Phaser does, and they go as they are. Phaser frees nothing by itself, so a model is destroyed with its entity.

| Property | What it is |
|---|---|
| `scene: Phaser.Scene` | The scene that shows the match. |
| `pixelsPerUnit: number` | How many of the scene's pixels one unit of the match is. |

| Method | What it does |
|---|---|
| `frame(): void` | Runs a frame. Call it from the scene's `update()`. Once the scene has shut down it does nothing. |

## @purrnet/pixi

### ModelFactory

`type ModelFactory = (entity: Entity) => Container`

Makes the model for one entity. Runs once, when the entity first shows.

### PixiLoadOptions

`interface PixiLoadOptions extends LoadOptions`

Options for [`Simulation.load`](session.md#simulation), with the scene for the game's models.

It has everything [`LoadOptions`](session.md#loadoptions) has, and:

| Property | What it is |
|---|---|
| `scene: Container` | Where the game's models go. Move, turn and scale it (evenly) to look elsewhere: it's the game's camera. |
| `pixelsPerUnit?: number` | How many of the scene's pixels one unit of the match is. Default: 100. Leave it out with `purr({ pixels: true })`, where the match counts in pixels itself. |

### Simulation

`class Simulation extends ModelSimulation<Container>`

Runs the game and shows its entities with PixiJS. The match has y up and counts in units, and PixiJS has y down and counts in pixels: places are turned over and multiplied here, so a sprite stays upright and is drawn in pixels. With `purr({ pixels: true })` the match counts as PixiJS does, and they go as they are.

| Property | What it is |
|---|---|
| `scene: Container` | Where the game's models go. |
| `pixelsPerUnit: number` | How many of the scene's pixels one unit of the match is. |

## @purrnet/pixi3d

{% version range=">=0.57.0" %}
### ModelFactory

`type ModelFactory = (entity: Entity) => Container3D`

Makes the model for one entity. Runs once, when the entity first shows.
{% endversion %}

{% version range=">=0.57.0" %}
### Pixi3DLoadOptions

`interface Pixi3DLoadOptions extends LoadOptions`

Options for [`Simulation.load`](session.md#simulation), with the view the game's models are in.

It has everything [`LoadOptions`](session.md#loadoptions) has, and:

| Property | What it is |
|---|---|
| `view: View3D` | The view that shows the match. Its models go in `view.root`, and the match closes when it's destroyed. |
{% endversion %}

{% version range=">=0.57.0" %}
### Simulation

`class Simulation extends ModelSimulation<Container3D>`

Runs the game and shows its entities with PixiJS 3D. A model is destroyed with its entity.

| Property | What it is |
|---|---|
| `view: View3D` | The view that shows the match. |

| Method | What it does |
|---|---|
| `frame(): void` | Runs a frame. Call it from the app's ticker, before the app draws. Once the view has been destroyed it does nothing. |
{% endversion %}
