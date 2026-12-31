---
description: "API reference of Cheetah for Unreal. What runs a match in your project, and the ready-made parts."
version: ">=0.42.0"
---

# Runner and components

## UCheetahStatisticsComponent

`class UCheetahStatisticsComponent : UActorComponent`

Shows the match's ping, bandwidth and resimulated ticks on the screen. Its values are there for a game's own UI too.

| Property | What it is |
|---|---|
| `float CheckInterval` | Seconds between updates. |
| `ECheetahPlacement Placement` | The corner of the screen. With None, nothing is drawn, and the values can still be read from code. |
| `bool bShowPing` | Round trip to the host. |
| `bool bShowUsage` | Data sent and received per second. |
| `bool bShowResimulation` | Ticks run again per second after a wrong guess, and times the world had to be sent again because it came out differently here. |
| `bool bInEditor` | Drawn in Play in the editor. |
| `bool bInBuilds` | Drawn in a packaged game. |
| `int32 FontSize` | How big the text is. |
| `FLinearColor TextColor` | The color of the text. |

| Method | What it does |
|---|---|
| `int32 GetPing() const` | Round trip to the host in milliseconds, 0 on the host. |
| `float GetUpload() const` | KB sent a second. |
| `float GetDownload() const` | KB received a second. |
| `float GetResimulated() const` | Predicted ticks run again a second, after one went otherwise than guessed. |
| `int32 GetDesyncs() const` | Times in this match the host sent the world again because it came out differently here (a desync). |

## ECheetahPlacement

`enum ECheetahPlacement`

The corner of the screen the statistics are drawn in, or None.

`None`, `TopLeft`, `TopRight`, `BottomLeft`, `BottomRight`
