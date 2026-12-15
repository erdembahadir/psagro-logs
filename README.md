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

One row every 1800 s (idle) or every 10 s while any pump is on; first row at logger start.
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
