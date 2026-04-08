# PhotonVision Monitoring Dashboard Guide

This guide explains what you're looking at in the Netdata dashboard and how to
interpret the charts in the context of the FRC robot's vision system.

## Getting to the Dashboard

Open a browser and go to `http://<mac-mini-ip>:19999`

The left sidebar lists all the monitoring sections. The two sections relevant to
the robot vision system are **apple_silicon** and **photonvision**.

---

## photonvision section

This section shows what PhotonVision is doing - the software that processes camera
images to detect AprilTags on the field.

### Connection Status

Shows whether the monitoring tool is successfully connected to PhotonVision's
data feed (NetworkTables). **1 = connected, 0 = not connected.** If this is 0,
none of the other PhotonVision charts will have current data.

### Pipeline Latency (one chart per camera)

How long PhotonVision takes to process each camera frame - from when the image
is captured to when results are available. **Lower is better.**

- **left cam / right cam**: Baseline is around 9ms. If this climbs above 25ms
  something is wrong - thermal stress, CPU overload, or a USB issue.
- **arducam**: Baseline is around 0.5ms. If this climbs above 10ms, investigate.

High latency means the robot is acting on stale vision data, which can cause
aiming errors or missed game pieces.

### Has Target

Shows whether each camera currently sees an AprilTag. **1 = tag detected, 0 = no tag.**
All three cameras are on the same chart so you can see at a glance which cameras
are tracking targets. During a match this will flicker as the robot moves.

### Pipeline FPS

How many frames per second each camera is processing. **Baseline is ~49 FPS.**
If FPS drops below 30, the vision pipeline is struggling - this is an early
warning sign of thermal stress, often appearing before latency spikes.

A camera dropping to 0 FPS means that camera's pipeline has completely stalled.

### Process Memory (RSS)

How much RAM the PhotonVision software is using. **Baseline is around 848 MB.**
PhotonVision is a Java application, so memory usage can grow over time due to
garbage collection behavior. If this keeps climbing toward 16,000 MB (the machine's
total RAM) that could indicate a memory leak - consider restarting PhotonVision.

---

## apple_silicon section

This section shows the health of the Mac Mini M4 itself.

### Temperature

Two temperature readings from inside the chip:
- **CPU avg**: The average temperature across the CPU cores. At idle with the fan
  on, expect 50-60°C. Under heavy load without a fan, this can exceed 100°C.
- **GPU avg**: The GPU temperature. Often shows 0 when the GPU is idle (this is
  normal - the sensor only reports when the GPU is active).

**What to watch for:** CPU temperature climbing steadily during vision processing
indicates the machine is heating up. Combined with rising thermal pressure (see below),
this confirms thermal stress.

### Power Consumption

How much electrical power each subsystem is drawing:
- **CPU**: The main processor. Rises significantly under load.
- **GPU**: The graphics processor. Usually low since PhotonVision is CPU-bound.
- **ANE**: The Apple Neural Engine (AI accelerator). Low unless ML features are active.
- **RAM**: Memory power draw.
- **System Total**: Everything combined including the board, storage, etc.

Power is useful context when comparing fan-on vs fan-off tests - the same workload
should draw similar power, so if power drops under load without the fan, the CPU is
throttling itself.

### Thermal Pressure

**This is the most important indicator of thermal throttling.**

The Mac's firmware continuously monitors temperature and reports a pressure level:

| Value | Label | Meaning |
|-------|-------|---------|
| 0 | Nominal | Running normally, no throttling |
| 1 | Moderate | Mildly thermally constrained, some throttling |
| 2 | Heavy | Significantly throttled |
| 3 | Critical | Severely throttled to protect hardware |

When this is 0, the machine is not being thermally limited regardless of temperature
or CPU frequency. When this rises above 0, the firmware is actively slowing down the
CPU to reduce heat.

**During the fan comparison test:** Watch for this chart to stay at 0 with the fan
on but rise above 0 without the fan under the same workload. That is the clearest
evidence that the fan makes a meaningful difference.

### Memory Pressure

How much of the system's 16 GB RAM is freely available. **Higher is better.**
The value is a percentage of free memory (0-100).

- **90%+**: Plenty of headroom, no concern.
- **Below 20%**: System is under memory pressure - may start compressing memory,
  which causes latency spikes across all processes.
- **Below 10%**: Critical - the system may start killing background processes.

Currently this stays around 90% during normal operation. It is included to rule
out memory pressure as a cause of latency spikes (so you can be confident that
latency changes are thermal, not memory-related).

### Efficiency Core Frequency and Utilization

The Mac M4 has two types of CPU cores:
- **Efficiency cores (E0-E5)**: 6 cores optimized for low-power background work.
  Max frequency: 2892 MHz.
- **Performance cores (P0-P3)**: 4 cores optimized for demanding tasks.
  Max frequency: 4464 MHz.

**Frequency chart**: Shows the current clock speed of the E-core cluster.
At idle the frequency is low (power saving). Under load it climbs toward the maximum.

**Utilization chart**: Shows what percentage of each core is being used, plus an
average. This tells you how the workload is distributed across cores and whether
any single core is a bottleneck.

### Performance Core Frequency and Utilization

Same as above but for the 4 high-performance cores. PhotonVision's image processing
runs primarily on P-cores, so watch these during vision pipeline testing.

**What to watch for:** Under sustained load without a fan, if P-core frequency
starts dropping while utilization stays high, the chip is being forced to run slower
to manage heat. This shows up as rising thermal pressure at the same time.

### GPU Frequency and Utilization

The integrated GPU. PhotonVision does not use the GPU for image processing
(it is CPU-based), so these charts will typically show low values. If GPU utilization
spikes unexpectedly, something else on the machine is using the GPU.

---

## Reading Charts Together

The power of this dashboard is correlating charts across the two sections.
Here are the key combinations to watch:

**Normal operation (fan on, light load):**
- Thermal pressure: 0
- CPU temp: 50-60°C
- Pipeline latency: 9ms for left/right, 0.5ms for arducam
- FPS: ~49 per camera

**Thermal stress starting (fan off, moderate load):**
- CPU temp rising toward 80-90°C
- Thermal pressure still 0 (not yet throttling)
- Pipeline latency and FPS still normal

**Active thermal throttling (fan off, heavy load):**
- CPU temp: 95°C+
- Thermal pressure: rises to 1 or 2
- P-core frequency: drops even though utilization stays high
- Pipeline latency: begins to increase
- FPS: may start dropping

**Pipeline degradation (clear sign fan matters):**
- Thermal pressure > 0
- FPS dropping below 40
- Latency climbing above 25ms
- These all happening simultaneously under the same workload that ran fine with the fan

---

## Health Alerts

The dashboard has alerts configured to fire when things go out of range.
The bell icon in the top right shows the alert count. All alerts are
configured as "silent" (no notifications sent) but they appear in the UI.

| Alert | Fires when |
|-------|-----------|
| leftcam / rightcam latency high | Warning >25ms, Critical >50ms |
| arducam latency high | Warning >10ms, Critical >25ms |
| cameras FPS low | Warning <30 FPS, Critical <15 FPS |
| memory pressure low | Warning <20% free, Critical <10% free |
