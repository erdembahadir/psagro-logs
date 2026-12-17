# psagro-logs

Sensor and irrigation logs of the P-SAGRO smart-agriculture testbed (ITU SAILAB).
Pushed nightly (23:55) by `~/scripts/push_logs.sh` on the Raspberry Pi.

## v1/ — legacy data (until 2026-12-15)

Recorded with the original sensor set: 12 HW-103 resistive soil-moisture sensors
(raw ADC counts, 4 boxes x 3 sensors), the second Arduino with the soil/NPK sensors,
and the old Irrigation Scheduler GUI logger.

| Folder | Content |
|---|---|
| `v1/log/` | `climate_YYYY-MM-DD.csv` — climate + soil/NPK/resistive columns (30-min rows) |
| `v1/sensor_log/` | the old NPK-board `sensor_logger.py` (no data files were kept here) |
| `v1/gui_sensor_logs/` | old GUI logs `YYYY-MM-DD.csv` (Jun–Sep 2026): temperature, humidity, flow, `soil_Kutu{1-4}_{A,B,C}` raw ADC counts |

## v2/ — from 2026-12-15

Soil moisture now comes from the ADS1115 soil board (4x ADS1115, 16 channels S1–S16),
logged as **uncalibrated millivolts** (no calibration or box mapping applied yet).
Logging is done by the headless ROS 2 node `psagro_logger` (runs with the system service,
independent of the GUI). Every write is flushed and fsynced.

Pump timing changed with the same firmware update: the removed soil scan used to delay
every `Pn_ON` by about 2.4 s, so the real pump on-time was about T - 2.4 s. Pump on-time is now
deterministic (= scheduled duration), and the scheduled durations were reduced to
**14/20/17/14 s** (pumps 1-4) to keep the delivered water about the same as before.
Irrigation data before and after this change is therefore not directly comparable by scheduled duration.

### `v2/sensors/sensors_YYYY-MM-DD.csv`

Logging interval: one row every **30 min** (1800 s) until 2026-12-15, every **20 min** (1200 s)
from 2026-12-15 (evening), and every **10 s** while any pump is on. The first row is written at logger start.
Empty cell = sensor error (`CLIMATE,ERR`), NaN / unavailable ADC, or data older than 10 s.

```
timestamp, temperature, humidity,
flow1_pulses, flow1_lpm, flow2_pulses, flow2_lpm,
pump1, pump2, pump3, pump4,
P11_mv, P12_mv, P13_mv, P14_mv,  P21_mv ... P24_mv,  P31_mv ... P34_mv,
S13_mv, S14_mv, S15_mv, S16_mv
```
`timestamp` is ISO local time (seconds). `pumpN` is 0/1.

**Soil columns are named by plant position** (`<name>_mv`, values are uncalibrated mV), ordered by
row then column (P11..P14, P21..P24, P31..P34), followed by the spare channels by sensor id
(S13_mv..S16_mv). The column <-> ADS1115 channel mapping comes from
`psagro_control/config/soil_sensors.yaml` when `psagro_logger` starts (e.g. P13_mv holds channel S7).

**Header changes never mix in one file.** If the mapping changes so that the header differs,
the logger writes the rest of that day to `sensors_YYYY-MM-DD_HHMM.csv` (new header). A day can
therefore have several files; read all `sensors_<day>*.csv` files, each with its own header.

**The 2026-12-15 file was converted** from the first v2 header (`S1_mv..S16_mv` in ADS1115
channel order) to the position-based header on 2026-12-15 evening: only the column names/order
changed (S1->P11, S2->P12, S7->P13, S11->P14, S3->P21, S4->P22, S8->P23, S10->P24, S5->P31,
S6->P32, S12->P33, S9->P34, S13..S16 unchanged); every value is identical (verified).

### `v2/mapping_history.csv`

Which column held which sensor, since when. Written by `psagro_logger` at startup; the whole
current mapping is appended (one row per column, all with the same `effective_from`) whenever it
differs from the last entry. The first block is the initial mapping (2026-12-15).

```
effective_from, column, sensor, row, col, treatment, spare
```
`sensor` is the ADS1115 channel id (S1..S16), `row`/`col`/`treatment` are empty for spare columns,
`spare` is 0/1. Use it together with the sensors files to know the treatment of a column at a
given time (the treatment changes with the experiment, the position never does).

### `v2/web/web_commands_YYYY-MM-DD.csv`

Audit log of the web dashboard's manual pump control (written by `web_dashboard`; flush + fsync).

```
time, client_ip, pump, action, result, detail
```
- `action`: `on` | `off` | `auto_off` (server switched the pump off after `web_max_on_s`, `client_ip` = `server`) | `login`
- `result`: `ok` | `noop` (already on) | `rejected` (scheduled run active / pump board silent) |
  `rate_limited` | `bad_request` | `unauthorized` | `bad_pin` | `forbidden_origin`
- Web runs appear in the irrigation log with `source=web`.

**Web-control switch (local authority).** Only the Pi GUI (Manuel tab, "Web kontrolü: Açık / Kapalı") decides whether the
web may switch pumps **on**. The GUI publishes `std_msgs/Bool` on `/web_control_enabled` (reliable, transient-local,
depth 1) at startup, on every change and every 5 s; the choice is stored in `~/.psagro_ui.json` (`"web_control"`,
default `false`, so web control starts disabled after deployment). The dashboard treats the switch as
`enabled` / `disabled` / `unknown` (no message yet, or none for 15 s = GUI down; `unknown` behaves like `disabled`).
It is exposed as `web_control` in `/api/state` and `/events`. While not `enabled`: "on" is refused with HTTP 423, "off"
is still accepted, and any pump the web switched on is switched off immediately.

Extra audit rows for the switch:
- `rejected`, detail `web_control_disabled` (or `web_control_disabled (pi gui not reachable)` when `unknown`): an "on" request refused with 423.
- `server, <pump>, auto_off, ok, web_control_disabled`: pump switched off because the switch went to disabled/unknown.
- `server, (blank pump), web_control, <enabled|disabled|unknown>, was=<previous>`: every state change seen by the dashboard
  (the first row after a dashboard start shows `was=start`).


### `v2/irrigation/irrigation_YYYY-MM-DD.csv`

One row per completed pump run.

```
start_time, end_time, pump, source, planned_s, actual_s,
end_reason, flow_pulses, volume_l_est
```
- `source`: `schedule` | `run_now` | `manual` | `unknown`
- `planned_s`: empty when there is no planned duration (manual)
- `end_reason`: `off_cmd` | `auto_off` | `all_off` | `shutdown` | `unknown`
- `flow_pulses`, `volume_l_est`: pumps 1-2 only (flow sensors); empty for pumps 3-4

### Camera images: `v2/camera_mapping_history.csv`, `v2/images/daily_index.csv` (from 2026-12-17)

Images are pulled from the camera PC by the ROS 2 node `camera_sync` (read-only rsync). **No images are
stored in this repository**, only the two small CSVs below. Both are written with flush + fsync.

`v2/camera_mapping_history.csv`: which USB port / plant each camera number meant, since when. The whole
mapping (one row per camera, same `effective_from`) is appended at node startup whenever it differs from
the last entry.

```
effective_from, camera, by_path, type, plant, extra_plants
```
`type` is `plant` or `overview`; `plant` is empty while unmapped; `extra_plants` is `;`-separated.

`v2/images/daily_index.csv`: one row per camera per day, appended when that day's image is finalized
(at least 2 h after local midnight, once the capture log has passed midnight). The daily image is the
successful capture closest to 12:00 local time; check `capture_time`, because on a day with few captures
it can be far from noon (2026-12-15 has evening images only: the archive starts at 20:15).

```
date, camera, plant, capture_time, file, plant_mv,
P11_mv .. P14_mv, P21_mv .. P24_mv, P31_mv .. P34_mv,
temperature, humidity, soil_dt_s, climate_dt_s, soil_source, climate_source
```
- `plant`, `plant_mv`: the plant mapped to the camera when the image was pulled, and its value (empty if unmapped).
- `file`: path relative to `~/psagro_images` on the Pi.
- `*_dt_s`: sensor reading time minus capture time, in seconds. `*_source`: `live` (2 h in-memory buffer of
  `/soil_mv` and `/climate`, nearest within 2 min) or `log_csv` (nearest row of `v2/sensors/`, within 15 min).
  Empty values = no reading close enough.
- `capture_time` comes from the file name, i.e. the camera PC's clock (NTP, Europe/Istanbul).

Layout of `~/psagro_images` on the Pi (not in git):

```
latest/camera_N.jpg               newest capture, full resolution (1920x1080)
latest/camera_N_thumb.jpg         same, 800 px wide, JPEG q80
latest/camera_N.json              capture time, source file, plant, sensor snapshot
recent/camera_N/camera_N_<YYYYMMDD_HHMMSS_ffffff>_thumb.jpg   every pulled capture, 800 px, kept 48 h
daily/YYYY-MM-DD/camera_N.jpg     closest-to-noon capture of the day, full resolution, kept forever
daily/YYYY-MM-DD/camera_N.json    its sidecar (same fields + date, finalized)
.sync/                            node state: log position, pending files, staging, lock
```
Weekly views are derived from `daily/`; nothing is stored per week.

## v2 soil sensor mapping

Plants are arranged in a 3-row x 4-column grid; the column is the box (Kutu).
The permanent ID is the **position** `P<row><col>`. The CSV columns are named after it
(`P11_mv`..`P34_mv`; spares `S13_mv..S16_mv`). The physical mapping was found on 2026-12-15 by removing each
sensor in turn and watching `/soil_mv`.

| CSV column | ADS1115 channel | Row | Col (box) | Treatment |
|---|---|---|---|---|
| P11_mv | S1 | 1 | 1 | T2 |
| P12_mv | S2 | 1 | 2 | T3 |
| P13_mv | S7 | 1 | 3 | T1 |
| P14_mv | S11 | 1 | 4 | T1 |
| P21_mv | S3 | 2 | 1 | T3 |
| P22_mv | S4 | 2 | 2 | T1 |
| P23_mv | S8 | 2 | 3 | T3 |
| P24_mv | S10 | 2 | 4 | T1 |
| P31_mv | S5 | 3 | 1 | T1 |
| P32_mv | S6 | 3 | 2 | T2 |
| P33_mv | S12 | 3 | 3 | T2 |
| P34_mv | S9 | 3 | 4 | T1 |
| S13_mv .. S16_mv | S13 .. S16 | – | – | spare |

**Treatments may change between experiments** (the IDs/positions never do). The assignment
above is valid **since 2026-12-15**; any later change is recorded in the workspace file
`psagro_control/config/soil_sensors.yaml` (`treatment` fields and `treatment_assignment_since`).
