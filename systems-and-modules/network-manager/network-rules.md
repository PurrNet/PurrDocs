# Network Rules

Network Rules control who can spawn and despawn objects, assign or transfer ownership, and perform other network actions.

{% embed url="https://youtu.be/oa5Y46ruuGk" %}

## Choose a starting preset

* `ServerStrict` keeps control on the server. Use it when the server decides gameplay outcomes.
* `ServerOwner` allows owners to perform selected actions on their objects. Review the permissions for each action.
* `Unsafe` gives clients broad permissions for rapid prototyping with trusted players.

You can also create a custom rule set. Review spawn and despawn permissions, default ownership, ownership changes and synchronization settings in the Inspector.

## Validate gameplay requests

PurrNet checks whether the sender has permission to perform a configured network action. Your server code checks the game rules.

For example, a player who owns a weapon can request a shot through a [ServerRpc](../remote-procedure-call-rpc/README.md). On the server, check that the sender controls the weapon, the cooldown has elapsed and the weapon has ammunition. Only then consume ammunition and apply the shot.

For client-initiated spawns, [register a server validator](../network-identity/spawning-and-despawning/client-spawning-validation.md) to reject invalid requests.

## Include Instantiated Scene Objects

When Unity processes a scene, PurrNet automatically records the root GameObjects in `PurrSceneInfo`. At runtime, PurrNet follows that order to collect `NetworkIdentity` components on those roots and their children. You don’t need to run a separate baking step.

Leave **Include Instantiated Scene Objects** off if your scene uses only the saved roots. If your game creates additional roots during setup and you want them treated as scene objects, enable this option in the spawn rules. Create the objects before PurrNet collects scene identities, for example before starting the `NetworkManager` for your initial scene.

PurrNet appends the extra roots after the recorded roots. **Create the same hierarchy in the same order on the server and every client.** If the order differs, the same identity can refer to different objects. For objects that appear later during gameplay, use [network spawning](../network-identity/spawning-and-despawning/).
