---
description: Pause, leave, end the match, reconnect, and find out which lobby player is which, in a game started by PurrLobby.
icon: gamepad
---

# In the game scene

When your game scene loads, PurrLobby adds a `GameSession` to it, which brings everyone back to the menu at the end. The pause menu and ending the match need the **SessionManager** prefab from `Assets/PurrLobby/Prefabs/Setup` in the scene.

## Pause menu

With the **SessionManager** in the scene, Escape opens and closes the pause menu and frees the cursor. Stop your player's input while it's open:

```csharp
using PurrNet.Lobby;
using UnityEngine;

public class PauseInput : MonoBehaviour
{
    [SerializeField] private MonoBehaviour _playerInput;

    private void OnEnable()
    {
        PauseMenuView.onOpened += Pause;
        PauseMenuView.onClosed += Resume;
    }

    private void OnDisable()
    {
        PauseMenuView.onOpened -= Pause;
        PauseMenuView.onClosed -= Resume;
    }

    private void Pause() => _playerInput.enabled = false;
    private void Resume() => _playerInput.enabled = true;
}
```

Without code, use **On Pause Opened** and **On Pause Closed** on the `PushPauseMenu` component of the prefab.

## End the match

Call `EndGame` on the server, and every player returns to the menu:

```csharp
[SerializeField] private GameOverBroadcaster _gameOver;

public void OnMatchWon()
{
    if (_gameOver.isServer)
        _gameOver.EndGame();
}
```

The `GameOverBroadcaster` is on the **SessionManager** prefab.

## Leave the game

```csharp
GameSession.instance.LeaveToMenu();
```

The button in the pause menu does the same. When the host leaves, the match ends for everyone.

## Know who is who

On the server, `TryGetLobbyPlayer` finds the lobby player behind a connection, for example to show their name. It's known shortly after they join, so wait for `onLobbyPlayerBound`:

```csharp
private void Start()
{
    if (GameSession.instance)
        GameSession.instance.onLobbyPlayerBound += SetName;
}

private void SetName(PlayerID player, IPlayer lobbyPlayer)
{
    Debug.Log($"{player} is {lobbyPlayer.displayName}");
}
```

## Show that you're reconnecting

A client that loses the connection tries to reconnect for 15 seconds, then returns to the menu:

```csharp
private void Start()
{
    if (GameSession.instance)
        GameSession.instance.onReconnectingChanged += _spinner.SetActive;
}
```

## Settings

PurrLobby creates the `GameSession` for you. To change its settings, add the component to your game scene yourself:

| Setting | What it does |
| --- | --- |
| Reconnect Timeout | How many seconds a client tries to reconnect. Default 15. |
| Reconnect Interval | The seconds between two tries. Default 2. |
| Menu Scene | The scene to return to. Empty uses the one the game was started from. |
| Orchestrator | The asset with your backend. Empty uses the one of the menu. |

Fill in the last two if you also press play in this scene directly. Otherwise they log an error there.

## Good to know

* **Why a player left** is in `GameOrchestrator.active.lastExitReason`: `LeftByChoice`, `GameOver` or `ConnectionLost`. The main menu already shows a message for the last two. In the game, `onExiting` tells you.
* **No session without the menu.** `GameSession.instance` is null when you press play in the game scene directly.
* **Keep playing without the host.** Set `GameSession.hostMigration` to your own `GameSession.IHostMigration` to connect a package like [Host Migration](../../systems-and-modules/host-migration/README.md). The match then goes on when the host leaves.
* **Your own menus and Escape.** The pause menu only opens when no other PurrLobby screen is open. See [Back and Escape](customizing-the-ui.md#back-and-escape).

## Next

* [Matchmaking queues](matchmaking.md#know-the-teams): put players on the team they were matched in.
* [Voice in the lobby](voice-in-the-lobby.md): talk before the match starts.
