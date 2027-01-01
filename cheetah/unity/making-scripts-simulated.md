---
description: Turn the MonoBehaviours you already have into simulated scripts with Make Simulated.
---

# Convert scripts you already have

**Make Simulated** turns your `MonoBehaviour`s into [simulated scripts](../simulated-code/simulated-scripts.md), so you don't start over. Convert your player's script first, then the others one by one.

## Convert a script

1. In the Project window, right-click the script and choose **PurrNet Cheetah > Make Simulated**.
2. A window shows every change. Nothing is written yet.
3. Press **Apply**.
4. If the window lists something under **For you to fix**, fix it. Each item says what to write instead.

For example, this script:

{% code title="Player.cs" %}
```csharp
public class Player : MonoBehaviour
{
    public float speed = 5;
    public int coins;
    public Animator animator;

    void Update()
    {
        var x = Input.GetAxisRaw("Horizontal") * speed;
        transform.localPosition += Vector3.right * x * Time.deltaTime;
    }

    void OnTriggerEnter(Collider other)
    {
        coins++;
        animator.SetTrigger("Happy");
    }
}
```
{% endcode %}

becomes this one:

{% code title="Player.cs" %}
```csharp
public partial class Player : SimulatedIdentity
{
    public float speed = 5;
    public int coins;
    public Animator animator;

    [Simulate]
    void OnTick()
    {
        var x = Input.GetAxisRaw("Horizontal") * speed;
        transform.localPosition += Vector3.right * x * Match.deltaTime;
    }

    [On<Events.Touched>]
    void OnTriggerEnter(Collider other)
    {
        coins++;
        View(() => animator.SetTrigger("Happy"));
    }
}
```
{% endcode %}

The code is the same, but now it runs in the match. The animation is only something to show, so it is inside [`View`](../simulated-code/views.md).

## Convert your physics objects

If an object has a `Rigidbody` or a joint, convert that too: right-click the object in the Hierarchy and choose **PurrNet Cheetah > Make Bodies Simulated**. See [Bodies and colliders](../world/physics/bodies-and-colliders.md).

## Check your buttons

A button can't change the match directly, so the method it calls becomes a [command](../simulated-code/commands.md):

```csharp
[Command]
public void BuyPotion([Sender] PlayerID sender = default)
{
    if (coins < 10) return;
    coins -= 10;
    potions++;
}
```

**Any player can send this command.** If only the owner should, change it to `[Command, WithOwnership]`. The window lists these methods under **Check who runs these now**.

## Good to know

* **Your prefabs and scenes keep working,** with the values you set in the Inspector.
* **You can convert a whole folder.** Scripts for the camera or the UI stay as they are, because they only show the match.
* **Convert scripts together when they change each other,** such as a coin and the player who collects it.
* **Everything stays on your computer.** Your code isn't sent anywhere.

## Next

* [Spawning](../simulated-code/spawning.md): give each player an object of their own.
* [Player input](../world/input/README.md): see whose keys your script reads.
* [More about Make Simulated](making-scripts-simulated/details.md): every change it makes, and how to run it from a terminal.
