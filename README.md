# sensors

A Yoke Plugin that reads the host's hardware sensors from sysfs — hwmon chips, the thermal zones and their
cooling devices, and IIO channels: temperatures, fans, voltages, currents, power, humidity, pressure and
light — and says when a threshold has held or the kernel raises an alarm.

| | |
| --- | --- |
| questions | `sensors.snapshot` (the latest reading, with its sequence, where the sensors come from and what is followed), `sensors.history` `{stream?, series?, seconds?, points?}` (every sensor's recent history), or as before `{"id": "<sensor>", "n": <count>}` |
| commands | none: the sensors are read, never driven |
| streams | `sensors.readings`: every sensor, whole, at every reading, while it flows |
| occurrences | `sensors.threshold.high` (50), `sensors.threshold.critical` (70), `sensors.threshold.cleared` (10), `sensors.alarm` (60 raised, 10 cleared), `sensors.trip` (80 critical, 60 hot, 30 another trip point, 10 on the way down) |

Every payload is JSON and states `schema`; `sensors.snapshot` takes `{}`. Every occurrence carries its
facts as JSON in its detail — `line`, and the sensor, the value, the threshold, the attribute or the trip
point — which is what an interface client receives.

**The sensors are read at an interval the application sets**, and every reading carries its stream's
`sequence`: the count of readings since the unit started, whether or not the stream flowed. The snapshot
states it. **An interface that attaches late** subscribes to `sensors.readings`, then asks
`sensors.snapshot`, and drops what the stream brings at or below the sequence it was answered with.

**A threshold is the sensor's own limit** — an hwmon chip's `max` and `crit`, a thermal zone's `hot` and
`critical` trip points — or the one the application sets. A reading at or above it is `high` or
`critical`, and is back to `normal` only once it has fallen below it by the hysteresis; the occurrence is
reported once the level has held for `--for-seconds`, and cleared once, when it is normal again.

**What the kernel signals is not read again to be found**: an hwmon alarm attribute is waited on with
`poll` and reported as `sensors.alarm` when its driver notifies it, and a thermal zone crossing a trip
point is `sensors.trip`, from the kernel's thermal events. An alarm whose driver does not notify is not
seen; the snapshot says how many attributes are waited on, and whether the thermal events are followed.

## The recent history

**Each sensor keeps its recent history in memory, and never on disk**: every reading for the last 15
minutes, then one point a minute holding the mean, the minimum and the maximum, back to
`--history-seconds` (21600, six hours; 0 keeps none). The Plugin reads every `--interval-ms` whether or
not anyone watches, for its thresholds, so a history costs it memory alone — about 12 KiB a sensor at the
defaults, less than the 900 values it kept before. Nothing is written anywhere, and a history starts
again with the unit. A sensor that goes takes its history with it.

`sensors.history` takes the pool's request, each field optional: `stream` (`sensors.readings`, the one
stream with a history), `series` (sensors' ids; all when absent), `seconds` (the span back from now; all
that is kept when absent) and `points` (at most how many points a series, 2 to 10,000). It answers

    {"schema": 1, "stream": "sensors.readings", "sequence": 10800, "since_ms": …, "step_ms": 2000,
     "series": [{"name": "k10temp/temp1", "unit": "°C", "points": [{"at_ms": …, "value": 52.0}, …]}, …]}

oldest first, one series a sensor, named by its id, in the order of the ids. A point that stands for one
reading holds `at_ms` and `value`; one that stands for several — a minute of the older readings, or points
folded together — holds their mean as `value`, and `min` and `max`. Where fewer points are asked than are
kept, the span is cut into that many equal lengths of time and each is folded into one point; one answer
holds at most 10,000 points across its series, folded the same way where more are kept. A reading that
could not be read gives no point. `since_ms` is the oldest moment any sensor keeps; `step_ms` is
`--interval-ms`.

**An interface that opens a chart** subscribes to `sensors.readings`, then asks `sensors.history`, and drops
what the stream brings at or below the `sequence` the history was answered with.

**Asked as before**, `{"id": "<sensor>", "n": <count>}` still answers the last `n` points of one sensor
(at most 900) as `{schema, id, unit, points}`, now with `sequence`; points older than 15 minutes are a
minute each, with `min` and `max`. The two forms are not mixed in one payload. `{id, n}` is taken until
the Plugin's next major.

A history the application keeps none of is failed as `unsupported`, either way; a stream other than
`sensors.readings`, or a sensor with no history, as `not_found`; a payload it cannot read, as `invalid`.

## Arguments and grants

The application sets among the unit's arguments `--interval-ms` (2000), `--for-seconds` (10),
`--hysteresis-celsius` (2), `--high-celsius` and `--critical-celsius` (for every temperature that states no
limit of its own), `--high <id>=<value>` and `--critical <id>=<value>` for one sensor, over its own, and
`--history-seconds` (21600; at most 604800).

The sensors are read by their fixed places under `/sys`. A host with few or none — a container, a virtual
machine — runs as well: its snapshot lists what there is, and says so where there is nothing. A
battery's and a supply's hwmon readings are left to what reads the supply.

Nothing is granted by declaring it: an operator grants `query.*.answer`, `stream.sensors.readings.publish`
and each `event.*.report`.

Take it into an application with `yoke-compose add plugin https://github.com/yoke-project/yoke-plugin-sensors@<tag>`.
Build it with `yoke-compose build`, and try it from `try/`.

Licensed under the Apache License 2.0.
