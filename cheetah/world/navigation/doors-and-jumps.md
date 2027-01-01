---
description: Block a path with a door, let agents cross a gap or climb a ladder, and make them walk around each other.
---

# Doors, jumps and other characters

{% version range=">0.58.0" %}
Agents use your engine's own obstacles and links. Put them in your scene as you would for its own agents.

{% tabs %}
{% tab title="Unity" %}
| To add | Use |
| --- | --- |
| A door or a crate that blocks the way | A **NavMesh Obstacle** with **Carve** ticked. Turn it off when the door opens: `blocks.enabled = !open;` |
| A gap, a ladder or a drop to cross | A **NavMesh Link**. To close it, write `link.activated = false;` |
| Agents that walk around each other | They do it by themselves. The one with the lower `avoidancePriority` goes first |

## Jump over a gap in your own way

An agent crosses a link by itself. To animate a leap instead, untick **Auto Traverse Off Mesh Link** on it. While `agent.isOnOffMeshLink` is true, move it to `agent.currentOffMeshLinkData.endPos`. Then call `agent.CompleteOffMeshLink()`.
{% endtab %}
{% tab title="Godot" %}
| To add | Use |
| --- | --- |
| A door or a crate that blocks the way | A **NavigationObstacle3D** with **Affect Navigation Mesh** ticked. Turn it off when the door opens: `block.affect_navigation_mesh = not open` |
| A gap, a ladder or a drop to cross | A **NavigationLink3D**. To close it, write `$Bridge.enabled = false` |
| Agents that walk around each other | Tick **Avoidance Enabled** on each. Set `agent.velocity` to the speed you want, and move the character in `#@on(agent.velocity_computed)` |

## Jump over a gap

A path goes over the link, and your code makes the jump. Start it in `#@on(agent.link_reached)`. The other side is at `details.link_exit_position`.
{% endtab %}
{% tab title="Godot C#" %}
| To add | Use |
| --- | --- |
| A door or a crate that blocks the way | A **NavigationObstacle3D** with **Affect Navigation Mesh** ticked. Turn it off when the door opens: `Block.AffectNavigationMesh = !Open;` |
| A gap, a ladder or a drop to cross | A **NavigationLink3D**. To close it, write `Bridge.Enabled = false;` |
| Agents that walk around each other | Tick **Avoidance Enabled** on each. Set `agent.Velocity` to the speed you want, and move the character in `[On<Events.VelocityComputed>]` |

## Jump over a gap

A path goes over the link, and your code makes the jump. Start it in `[On<Events.LinkReached>]`. The other side is at `e.LinkExitPosition`.
{% endtab %}
{% tab title="Three.js" %}
| To add | Use |
| --- | --- |
| A door or a crate that blocks the way | A `PurrNavMeshObstacle` with `carving: true`. Turn it off when the door opens: `obstacle.enabled = !this.open;` |
| A gap, a ladder or a drop to cross | A `PurrNavMeshLink` with a `startPoint` and an `endPoint`. To close it, write `link.activated = false;` |
| Agents that walk around each other | They do it by themselves. The one with the lower `avoidancePriority` goes first |

## Jump over a gap in your own way

An agent crosses a link by itself. To animate a leap instead, give the agent `autoTraverseOffMeshLink: false`. While `agent.isOnOffMeshLink` is true, move it to `agent.currentOffMeshLinkData.endPos`. Then call `agent.completeOffMeshLink()`.
{% endtab %}
{% tab title="Unreal" %}
| To add | Use |
| --- | --- |
| A door or a crate that blocks the way | A box component with **Dynamic Obstacle** ticked and the area **NavArea_Null**. Turn it off when the door opens: `Box->bDynamicObstacle = !bOpen;` |
| A drop | A **Nav Link Proxy** with a simple link. Characters walk off the edge |
| A gap or a way up | A **Nav Link Proxy** with **Smart Link Is Relevant** ticked. To close it, write `Gate->SetSmartLinkEnabled(false);` |
| Characters that walk around each other | Tick **Use RVOAvoidance** on the Purr Character Movement of each |

For doors, also set **Runtime Generation** on the level's RecastNavMesh to **Dynamic Modifiers Only**.

## Jump over a gap

The character gets `ON(SmartLinkReached)` when it reaches the link. Make it jump to `Link.Destination` there, with `Movement->Launch`.
{% endtab %}
{% endtabs %}

## Good to know

* **When a door shuts or a link closes,** agents find another path by themselves. If there is none, they go as near as they can and wait.
* **Give each agent a place of its own.** Many agents sent to the same spot push each other and never settle.
{% endversion %}

{% version range="<=0.58.0" %}
Cheetah 0.58.0 and older can't do this. Agents walk through each other, and paths don't use links or obstacles.
{% endversion %}

## Next

* [Navigation](../navigation.md): make an enemy find its way.
* [Walkable ground made in code](ground-in-code.md): a raft, a maze or a level you generate.
