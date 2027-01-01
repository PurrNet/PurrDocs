---
description: Change the colors, restyle a screen or add your own screen to the PurrLobby menus.
icon: palette
---

# Customizing the UI

Every screen is a prefab, and all of them take their colors from one asset. Copy what you change to your own folder, as an [update](README.md#keep-your-changes-when-you-update) overwrites the files of the package.

## Change the colors

1. Copy the palette `Assets/PurrLobby/UIKit/Prefabs/HeroUI` to your own folder and change its colors.
2. Assign your copy to **Color Palette** on the `ViewStack` of your **LobbyManager**, and of your **SessionManager** if you use the pause menu.

The palette also has the roundness of buttons and panels. You see every change while the game runs, so press play and try some out.

## Restyle a screen

1. Copy its prefab from `Assets/PurrLobby/Prefabs/Views` to your own folder and change it. Keep the component on its root, as it does the work.
2. Create a collection with **Create → PurrNet → PurrLobby → UI → View Collection**, and add your folder to **Folders**.
3. On the `ViewStack` of your **LobbyManager**, put your collection **first** in **Prefab Collections**.

PurrLobby opens the first screen of a type it finds, so yours replaces the one from the package. The pause menu is in `Assets/PurrLobby/Runtime/Game` and belongs to the `ViewStack` of the **SessionManager**. The rows of the player list and the chat are in `Prefabs/Elements`.

## Add your own screen

Write a class that inherits from `MonoView`, and add its prefab to your collection:

```csharp
using PurrNet.Lobby;
using PurrNet.Lobby.UI;
using UnityEngine;

public class SettingsView : MonoView
{
    public override void OnPushed()
    {
        // The screen opened
    }

    private void Update()
    {
        if (isTopMost && BackInput.WasBackPressed()
                      && BackInput.TryConsume())
            PopMe();
    }
}
```

For a page that slides in, like the lobby browser, inherit from `SlidePageView` and assign its **Slide Content**.

## Open and close screens

The `ViewStack` keeps the open screens in order, and only the top one reacts to clicks. From a screen, `parentStack` is the stack it's on:

```csharp
public void OpenSettings()
{
    parentStack.Push<SettingsView>();
}

public void Close()
{
    PopMe();
}
```

`parentStack.ReplaceOrPush<LobbyView>(this)` opens a screen in place of this one.

## Change a color from code

```csharp
public void UseTeamColor(Color color)
{
    _palette.SetColor(ColorType.Accent, color);
    _palette.SetContrast(ColorType.Accent, Color.white);
}
```

The colors are `Black`, `White`, `Muted`, `Background`, `Surface`, `Accent`, `Success`, `Warning` and `Danger`. The contrast is the color of text on top of one, and the first three have none to set.

## Back and Escape

Use `BackInput` for your own screens, as `SettingsView` above does. `TryConsume` makes sure that one press closes one screen. For a screen without code, add a `PopWindowWithBackButton` component to it.

## Good to know

* **PurrLobby 1.x** uses the PurrUI package: write `using PurrNet.UI;` instead of `using PurrNet.Lobby.UI;`.
* **`No window prefab of type … found`** means that the screen isn't in a collection of that `ViewStack`.
* **The cursor.** In a screen of your game scene, call `CursorScope.PushUnlocked()` when it opens and `CursorScope.PopRestore()` when it closes, to free the cursor in between.

## Next

* [In the game scene](in-game.md): the pause menu and ending the match.
* [How it works](how-it-works.md): when PurrLobby opens which screen.
