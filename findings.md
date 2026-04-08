# Mac Mini M4 PhotonVision Monitoring - Session Findings

## Hardware

- **Machine**: Mac Mini M4 (Mac16,10)
- **CPU**: Apple M4 - 6 Efficiency cores (E0-E5) + 4 Performance cores (P0-P3)
- **RAM**: 16 GB unified memory (shared CPU/GPU)
- **E-core max frequency**: 2892 MHz
- **P-core max frequency**: 4464 MHz
- **Fan**: External fan attached due to damaged internal fan connector (12V robot power incident)

## Software Stack

- **macOS**: 26.4 (kernel 25.4.0)
- **Netdata**: 2.9.0 via Homebrew
- **PhotonVision**: dev build v2025.3.1-63-g843c887d (Java, ~848 MB RSS)
- **macmon**: 0.6.1 (via Homebrew) - Apple Silicon metrics
- **Python**: 3.9 (Apple CommandLineTools)
- **pyntcore** (robotpy-ntcore): installed via pip3 - NT4 client library

## Monitoring Architecture

Two custom Netdata external plugins, both in `/opt/homebrew/etc/netdata/custom-plugins.d/`,
symlinked into the Netdata Cellar plugins directory.

### netdata-macmon.plugin

Data sources:
- **macmon pipe** (`macmon pipe -i 1000`): 1s interval JSON stream for temps, power, cluster freq/util
- **powermetrics** (`sudo powermetrics -n 1 -i 500 -s thermal,cpu_power`): every 10s, background thread
  - Thermal pressure level
  - Per-core frequency and active residency (E0-E5, P0-P3)
  - Memory pressure (`kern.memorystatus_level` sysctl)

Charts produced:
- `apple_silicon.temperatures` - CPU avg + GPU avg (Celsius)
- `apple_silicon.power` - CPU, GPU, ANE, RAM, System Total (Watts)
- `apple_silicon.thermal_pressure` - 0=Nominal, 1=Moderate, 2=Heavy, 3=Critical
- `apple_silicon.memory_pressure` - percent free (0-100, higher = more free)
- `apple_silicon.ecpu` - E-core cluster frequency (MHz, 1s)
- `apple_silicon.ecpu_cores_util` - E0-E5 + E-avg utilization % (10s, from powermetrics)
- `apple_silicon.pcpu` - P-core cluster frequency (MHz, 1s)
- `apple_silicon.pcpu_cores_util` - P0-P3 + P-avg utilization % (10s, from powermetrics)
- `apple_silicon.gpu_freq` - GPU frequency (MHz)
- `apple_silicon.gpu_util` - GPU utilization (%)

### netdata-photonvision.plugin

Data source: NetworkTables 4 (NT4) on localhost:5810, using `robotpy-ntcore` (pyntcore).

Key implementation details:
- `ntcore.MultiSubscriber(inst, ["/photonvision"])` is REQUIRED - without it, `getSubTables()`
  always returns empty even when topics exist
- 5-second discovery window after NT4 connection before emitting camera charts - ensures all
  cameras are known before charts are defined, preventing Netdata "partial data" indicator
- Filters subtables starting with `.` (skips PhotonVision's internal `.timesync` table)
- PhotonVision process memory uses `lsof -i :5810 -sTCP:LISTEN -t` to find the PID - robust
  against jar renames or path changes since it identifies the process by owning the NT4 port

Charts produced (camera names are dynamic, discovered from NT4):
- `photonvision.status` - NT4 connection (0/1)
- `photonvision.{cam}_latency` - pipeline latency per camera (ms)
- `photonvision.cameras_target` - hasTarget boolean, all cameras on one chart
- `photonvision.cameras_fps` - pipeline FPS per camera (derived from heartbeat delta)
- `photonvision.process_memory` - PhotonVision Java process RSS (MiB)

Cameras on this machine:
- `leftCam` (baseline latency ~9ms, ~49 FPS)
- `rightCam` (baseline latency ~9ms, ~49 FPS)
- `Arducam_OV2311_USB_Camera` (baseline latency ~0.5ms, ~49 FPS)

## Key Findings

### Thermal Throttling on Apple Silicon

The `apple_silicon.thermal_pressure` chart is the authoritative thermal throttling indicator.
When Apple Silicon is thermally constrained, the firmware raises the pressure level and
simultaneously reduces CPU frequency. `0 = Nominal` means no throttling.

CPU frequency variation at idle is NOT throttling - it is normal power-saving behavior
(Apple Silicon continuously scales frequency to match workload demand). Distinguishing
characteristics:
- **Power-saving (normal)**: low frequency + low utilization + thermal pressure = 0
- **Thermal throttling**: dropping frequency + high utilization + thermal pressure > 0

### Data Update Rates

| Source | Update rate |
|--------|-------------|
| macmon pipe | 1 second |
| powermetrics (per-core, thermal, memory) | ~10 seconds |
| PhotonVision NT4 (latency, FPS, hasTarget) | 1 second |
| PhotonVision process memory (RSS) | 10 seconds |

### Fan RPM

NOT accessible on Apple Silicon Mac Mini M4. `powermetrics -s smc` returns exit code 64.
No fan data is available from any accessible macOS API on this hardware.

### Temperature Sensors

Only two sensors are accessible without private macOS APIs:
- `cpu_temp_avg` - average CPU die temperature
- `gpu_temp_avg` - average GPU temperature (reports 0 when GPU is idle/dormant)

### NT4 Topics Available from PhotonVision

Per camera: `latencyMillis`, `hasTarget`, `heartbeat`, `targetArea`, `targetPitch`,
`targetYaw`, `targetPixelsX`, `targetPixelsY`, `targetPose`, `targetSkew`,
`pipelineIndexState`, `driverMode`, `cameraIntrinsics`, `cameraDistortion`,
`rawBytes` (binary struct), `result_proto` (protobuf)

No explicit target count topic. Binary result structs not parsed.

## Netdata 2.9.0 Quirks

1. **Plugin backoff state**: After repeated crashes, Netdata permanently disables a plugin.
   Fix: explicitly add `netdata-macmon = yes` and `netdata-photonvision = yes` to
   `netdata.conf [plugins]` section. May require 2-3 restarts to clear.

2. **macmon needs 2 restarts**: After a fresh Netdata start, `netdata-macmon` is often in
   backoff and requires a second `brew services restart netdata` to come up.

3. **CHART format**: All multi-word strings in CHART commands must be single-quoted.
   Unquoted multi-word strings shift all subsequent fields, causing wrong section names.

4. **Partial data indicator**: If a chart is re-emitted with additional dimensions after
   initial data has been recorded, Netdata marks earlier time slots as "partial" for the
   new dimensions. This persists in stored history. Fix: define all dimensions at once,
   or rename the chart ID to start fresh.

5. **Health template glob**: `template:` with `on: photonvision.*_latency` does NOT work
   in Netdata 2.9.0. Must use individual `alarm:` entries per chart.

6. **Top-level section capitalization**: The section name in the left nav comes from the
   chart type prefix (`apple_silicon`, `photonvision`) and cannot be capitalized.
   Only the family names within sections can be controlled.

## Health Alerts

All alerts use `to: silent` (no notification sink configured).

| Alert | Chart | Warn | Crit |
|-------|-------|------|------|
| `leftcam_latency_high` | leftcam_latency | >25ms | >50ms |
| `rightcam_latency_high` | rightcam_latency | >25ms | >50ms |
| `arducam_latency_high` | arducam_ov2311_usb_camera_latency | >10ms | >25ms |
| `cameras_fps_low` | cameras_fps | <30 FPS | <15 FPS |
| `memory_pressure_low` | memory_pressure | <20% free | <10% free |
