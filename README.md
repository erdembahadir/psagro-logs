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
S1_mv, S2_mv, ... S16_mv
```
`timestamp` is ISO local time (seconds). `pumpN` is 0/1. S13–S16 are spare channels.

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

## v2 soil sensor mapping

Plants are arranged in a 3-row x 4-column grid; the column is the box (Kutu).
The permanent ID is the **position** `P<row><col>`. The CSV columns stay `S1_mv..S16_mv`
(ADS1115 channel order). The physical mapping was found on 2026-12-15 by removing each
sensor in turn and watching `/soil_mv`.

| CSV column | ID | Row | Col (box) | Treatment |
|---|---|---|---|---|
| S1_mv | P11 | 1 | 1 | T2 |
| S2_mv | P12 | 1 | 2 | T3 |
| S7_mv | P13 | 1 | 3 | T1 |
| S11_mv | P14 | 1 | 4 | T1 |
| S3_mv | P21 | 2 | 1 | T3 |
| S4_mv | P22 | 2 | 2 | T1 |
| S8_mv | P23 | 2 | 3 | T3 |
| S10_mv | P24 | 2 | 4 | T1 |
| S5_mv | P31 | 3 | 1 | T1 |
| S6_mv | P32 | 3 | 2 | T2 |
| S12_mv | P33 | 3 | 3 | T2 |
| S9_mv | P34 | 3 | 4 | T1 |
| S13_mv .. S16_mv | spare | – | – | – |

**Treatments may change between experiments** (the IDs/positions never do). The assignment
above is valid **since 2026-12-15**; any later change is recorded in the workspace file
`psagro_control/config/soil_sensors.yaml` (`treatment` fields and `treatment_assignment_since`).
