---
description: "API reference of Cheetah for Unreal. Pause a match, go back in time, and log."
---

# Testing and debugging

To learn how to use this, read [Test your game](../../testing/README.md) or [Record, replay and go back in time](../../testing/time-travel.md).

{% version range=">=0.59.0" %}
## FPurrTelemetry

`struct FPurrTelemetry`

Anonymous usage counts, as Unity's package sends them (docs/pages/telemetry.md says what, and how to turn it off): one as the project is opened in the editor, and one as this machine opens a room or is in a match with others.

| Method | What it does |
|---|---|
| `static FString TransportOf(int32 Consensus, bool bServer, int32 Players, const FString& Room)` | What carries a match, or nothing for one with no room and nobody else in it, which isn't counted. |
| `static bool MaySend(bool bWindow, const FString& Ci)` | Whether a process may send at all, whatever the project says. |
| `static bool IsOn()` | Whether this one does: that, and Project Settings > Plugins > PurrNet Cheetah > Privacy > Send Telemetry. |
| `static FString ProjectOf(const FGuid& Id)` | The project's id: a hash of the one Unreal gave it (Project Settings > Description > Project ID), "" for none. |
{% endversion %}

## FPurrTravel

`struct FPurrTravel`

Where time travel has the match: the ticks it keeps, and the one that shows.
