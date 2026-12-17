# Physics in Multiplayer

Networking physics is a tricky thing. Things need to align, collisions should be possible from all players and misalignment or lag are bound to happen with high ping.

There are essentially 3 main ways you can get physics to work with PurrNet. Which one is best, entirely depends on your use case and experience as a developer!

<table><thead><tr><th width="123">Method</th><th>Network Rigidbody</th><th>Input Sync</th><th>PurrDiction (CSP)</th></tr></thead><tbody><tr><td><a data-footnote-ref href="#user-content-fn-1">Workflow</a></td><td>Plug n play</td><td>Very easy</td><td>Hard</td></tr><tr><td><a data-footnote-ref href="#user-content-fn-2">Responsive</a></td><td>✅</td><td>❌</td><td>✅</td></tr><tr><td><a data-footnote-ref href="#user-content-fn-3">Competitive</a></td><td>❌</td><td>✅</td><td>✅</td></tr><tr><td>Simulation <a data-footnote-ref href="#user-content-fn-4">quality</a></td><td><a data-footnote-ref href="#user-content-fn-5">2.5/5</a></td><td><a data-footnote-ref href="#user-content-fn-6">5/5</a></td><td><a data-footnote-ref href="#user-content-fn-7">5/5</a></td></tr><tr><td><a data-footnote-ref href="#user-content-fn-8">Visual quality</a></td><td><a data-footnote-ref href="#user-content-fn-9">4/5</a></td><td><a data-footnote-ref href="#user-content-fn-10">5/5</a></td><td><a data-footnote-ref href="#user-content-fn-11">4.5/5</a></td></tr></tbody></table>

As you can see from the matrix above, there isn't one solution that has everything. And of course there are more depth to the answers, which you can read below.

### [Network Rigidbody](../plug-n-play-components/network-rigidbody.md)

The [NetworkRigidbody](../plug-n-play-components/network-rigidbody.md) component is entirely plug-n-play. It'll do it's very best to try and synchronize physics forces over the network, so locally everything should feel responsive to all players. The issue is mis-alignments. Given the unpredictive nature of non-deterministic physics together with players with ping and varying input, the results are not highly precise.&#x20;

This means that it's a great option for games where high precision doesn't matter, as it'll feel good locally, and especially interactions with world objects will be responsive. However, if precision in your physics matter a lot, it'll not be the right option for you.

### [Input Sync](../systems-and-modules/network-modules/sync-types/syncinput.md)

[SyncInput](../systems-and-modules/network-modules/sync-types/syncinput.md) sends player input to the server, which runs a shared physics simulation. Check the input range and game rules on the server before applying forces. Clients see the result after the server responds, so latency affects how quickly movement appears.

This is generally the best option if you have a heavy controller type, like a rolling ball or a character slipping on ice for example. Because it gives you an easy way to mitigate the input lag using polish such as animations that can be played locally to give the illusion of instant input, whilst the actual simulation is ran on the server.

### [PurrDiction](../client-side-prediction/) (Client Side Prediction)

PurrDiction simulates input immediately on the client and reconciles the result with the server’s state. This keeps controls responsive under latency. Differences between the prediction and the server simulation can lead to visible corrections.

For competitive play, validate input on the server and let the server determine gameplay outcomes. When combining predicted and regular networked objects, decide which simulation controls each interaction.

[^1]: How easy it is to work with

[^2]: Whether it has input lag

[^3]: Can be used for competitive fairness

[^4]: How consistent will the results match across all screens for gameplay

[^5]: You should utilize this component for easy smooth visual physics, and not rely on this for gameplay precision. The other techniques are superior on that front.

[^6]: It will never desync as the simulation is always located on a single machine (the server)

[^7]: The simulation will correct itself to be solid for gameplay and stay responsive regardless of ping.

[^8]: How smooth things will be visually and feel for the client

[^9]: This will depend on what you're doing and ping. It has adaptive features which should allow a lot of control over which cases are corrected harshly and which aren't.

[^10]: Regardless of ping, it'll visually align. but become more sensitive on the responsive front.

[^11]: For the most part, visuals are handled smoothly even corrections. But can stutter during harsher corrections & mis-alignments. Higher ping = harsher corrections
