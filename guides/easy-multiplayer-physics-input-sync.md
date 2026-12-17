# Easy Multiplayer Physics (input Sync)

Input synchronization lets the server run the physics simulation while clients send player input. For new projects, use [SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md). The example below shows the manual approach used in the video.

See [Physics in Multiplayer](physics-in-multiplayer.md) for a comparison of the available approaches.

{% embed url="https://youtu.be/Nvc8CaAEJis" %}
Guide going over implementing Input Synchronization with PurrNet
{% endembed %}

### Input Sync VS Client Side Prediction

#### Client Side Prediction

Clients simulate input immediately, then reconcile their prediction with the server’s state. The server validates the input and determines the outcome.

#### Input Sync

The server applies each player’s input and sends back the result. Players see the physics response after a network round trip. You can start a local animation immediately while waiting for the server.

### Why can't we just do physics for each client?

If the physics in your game does not interact between players, then you can do that just fine. However, if you want interactions between players, there has to be a single point of truth.

This is why various techniques has to be used in order to properly network physics interactions. They all come with their pros and cons, and in the end, it's all about you picking something suitable for your game!

### How does it work

The client sends movement and jump input. Your server should check which character the sender controls, restrict movement input to its expected range and verify that the character can jump. The server simulates the interaction and sends the resulting motion through [Network Transform](../plug-n-play-components/network-transform.md).

### Simple Example

This is essentially the example code shown from the video, with comments added to explain what is going on.

```csharp
[SerializeField] private float moveForce = 10f;
[SerializeField] private float jumpForce = 10f;
[SerializeField] private float bounceForce = 10f;
[SerializeField] private Rigidbody rigidbody;
private bool _willJump;

protected override void OnSpawned(bool asServer)
{
    base.OnSpawned(asServer);
    if (asServer)
        return;

    //All clients set it to kinematic, so only the server runs physics!
    rigidbody.isKinematic = !isServer;
    //Only the owner has it enabled, as to run Update()
    enabled = isOwner;

    //Only the owner runs OnTick to send input to the server
    if (isOwner)
        networkManager.onTick += OnTick;
}

protected override void OnDestroy()
{
    base.OnDestroy();
    
    //Unsubcribing again for cleanup
    networkManager.onTick -= OnTick;
}

private void Update()
{
    //We have to store the input to be used during the next tick
    if (Input.GetKeyDown(KeyCode.Space))
        _willJump = true;
}

private void OnTick(bool asServer)
{
    //In case of a host setup, we don't want this to run twice.
    if (asServer)
        return;

    //We generate the input struct that will be sent to the server
    var input = new InputData()
    {
        movement = new Vector2(Input.GetAxis("Horizontal"), Input.GetAxis("Vertical")),
        jump = _willJump
    };

    //Restting the jump bool back after we've now used it in a tick
    _willJump = false;
    
    //We send the input to the server
    Move(input);
}

//Server RPC with Unreliable channel to send the data more efficiently
[ServerRpc(Channel.Unreliable)]
private void Move(InputData inputData)
{
    //This is where you can also handle cheat detection on the inputData
    //You could for example normalize it, if the magnitude is above 1
    //From here the code is basically "single-player" code from the 
    //perspective of the server
    
    //We generate the movement vector from the given input.
    var movement = new Vector3(inputData.movement.x, 0, inputData.movement.y) * moveForce;
    
    rigidbody.AddForce(movement);
    
    if(inputData.jump)
        rigidbody.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
}

private void OnCollisionEnter(Collision other)
{
    //Other than the if-statement here, this is single-player code from the
    //perspective of the server
    if (!isServer)
        return;

    if (!other.gameObject.TryGetComponent(out PlayerPhysicsMovement otherPlayer))
        return;
    
    var direction = (transform.position - other.transform.position).normalized;
    rigidbody.AddForce(direction * bounceForce, ForceMode.Impulse);
}

//Struct in which we hold input data. This isn't necessary, just a clean approach
private struct InputData
{
    public Vector2 movement;
    public bool jump;
}
```
