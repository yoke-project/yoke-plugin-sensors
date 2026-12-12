# The watch

| | |
| --- | --- |
| **Feature** | this Plugin against what Yoke last published |
| **Planning item** | yoke-project/yoke-plugin-sensors#1 |

## yoke-plugin-sensors:the-watch.01 — built and taken by the newest release of Yoke, the Plugin runs under its Core and answers its snapshot

| Field | Value |
| --- | --- |
| **Cites** | specs/95.40 |
| **Level** | L3 |
| **Method** | check |
| **Not applicable in** | — |
| **Label** | blocking |
| **Precondition** | the newest published programs of Yoke; a host with sensors or without |
| **Action** | build the Plugin, take it into `try/`, run it, grant `sensors.snapshot` and ask it |
| **Expected** | the instance comes up; the question is answered with a sequence and the sources the sensors come from, none counting as an answer too |

## yoke-plugin-sensors:the-watch.02 — the Plugin answers its sensors' recent history in the pool's form, kept by default

| Field | Value |
| --- | --- |
| **Cites** | specs/95.40 |
| **Level** | L3 |
| **Method** | check |
| **Not applicable in** | — |
| **Label** | blocking |
| **Precondition** | the instance of `.01`, running, its unit with its arguments by default; sensors or none |
| **Action** | grant `sensors.history`, restart the unit, let it read for a few seconds, and ask the history with no payload |
| **Expected** | the answer states `stream` `sensors.readings`, a sequence above zero, `step_ms` 2000 — the unit's interval — and a list of series, one a sensor, empty where the host shows none |
