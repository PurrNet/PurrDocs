# Web Transport

The web transport connects players over WebSockets, so it works in Unity WebGL builds. Browsers can't open UDP connections, so they can't join a server that uses only the UDP transport. To let desktop and browser players into the same game, run both behind the [Composite Transport](composite-transport.md).

### Parameters

* Server Port - The port which the server will start on, and clients connect to
* Max Connections - The max amount of client connections allowed
* Address - This is the IP of the server. Default is the local host
* Query - Used to specify custom URL query
* Path - Used to specify custom URL path
* Enable SSL - Whether to utilize SSL
* Cert Path - Path of the SSL Certificate
* Cert Password - The password of the SSL
* Ssl Protocols - The protocol for the SSL

<figure><img src="../../.gitbook/assets/WebTransportComponent.png" alt=""><figcaption><p>Example of web transport component</p></figcaption></figure>
