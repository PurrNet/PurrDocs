---
icon: megaphone
description: Send your own struct to the server or to every player with a broadcast, without a networked object.
---

# Broadcasts

A broadcast sends a struct to every script that listens for it. It needs no networked object, and the scripts don't have to know each other. Use one for chat, announcements or data that several systems react to. In most cases an [RPC](remote-procedure-call-rpc/README.md) is less code.

{% embed url="https://youtu.be/bwIiKxbK-HE" %}

## Send and receive a broadcast

Players send to the server, and the server sends to everyone. Here a player's chat message reaches all players:

```csharp
using PurrNet;
using PurrNet.Packing;
using UnityEngine;

public class Chat : MonoBehaviour
{
    [SerializeField] private NetworkManager manager;

    private struct ChatMessage : IPackedAuto
    {
        public PlayerID sender;
        public string text;
    }

    private void OnEnable() => manager.Subscribe<ChatMessage>(OnMessage);
    private void OnDisable() => manager.Unsubscribe<ChatMessage>(OnMessage);

    public void Say(string text)
    {
        manager.SendToServer(new ChatMessage { text = text });
    }

    private void OnMessage(PlayerID player, ChatMessage message,
        bool asServer)
    {
        if (asServer)
        {
            // On the server: pass it on
            message.sender = player;
            manager.SendToAll(message);
        }
        else
        {
            // On every player's machine
            Debug.Log($"{message.sender}: {message.text}");
        }
    }
}
```

`IPackedAuto` tells Lion to prepare the struct for sending. You can [write it yourself](bitpacker-serialization/networking-custom-classes-structs-and-types.md) too.

## Choose who gets it

| Method | Who can call it | Who gets it |
|---|---|---|
| `SendToServer(data)` | Players | The server |
| `SendToAll(data)` | The server | Every player |
| `Send(player, data)` | The server | One player, or a list of players |
| `SendToScene(sceneId, data)` | The server | Every player in that scene |

All of them take a channel as their last parameter, for example `Channel.Unreliable`.

## Good to know

* **You can subscribe before you connect.** The subscription stays for the next connection too.
* **To listen on one side only,** pass `true` for the server or `false` for players: `Subscribe<ChatMessage>(OnMessage, true)`.
* **Check what players send you.** On the server, `player` is who really sent it. Don't trust an ID inside the data.
* **Late joiners don't get earlier broadcasts.**

## Next

* [Static RPC](remote-procedure-call-rpc/static-rpc.md): the same without subscribing, for one method.
* [Instance Handler](instance-handler.md): find the NetworkManager from any script.
* [Broadcast chat system](../community-guides/broadcast-chat-system.md): a chat with a UI, step by step.
