---
description: "API reference of Cheetah for Unity. Pause a match, go back in time, and log."
---

# Testing and debugging

To learn how to use this, read [Test your game](../../testing/README.md) or [Record, replay and go back in time](../../testing/time-travel.md).

## Debug

`static class Debug`

Logging and assertions. They don't affect the match.

| Method | What it does |
|---|---|
| `void Log(string text)` | Logs a line. A tick that runs again after a rollback logs again, so include [`Time.tick`](match.md#time) when you log match state. |
| `void Assert(bool condition, string message = "")` | Stops the program if the condition is false, and prints the file, the line and the message. |

## PurrTimeTravel

`enum PurrTimeTravel`

Where the runner records a match, so you can pause, rewind and replay it.

| Value | What it means |
|---|---|
| `Off` | Nowhere. |
| `Editor` | In the editor's Play mode. |
| `EditorAndPlayers` | In the editor and in built games, so a tester can send you a recording with their bug report. |
