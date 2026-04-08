# Robot Mac Mini - PhotonVision Monitoring

## Purpose

FRC Team 862. This Mac Mini M4 runs PhotonVision for AprilTag detection on the robot.
The internal fan connector was damaged when 12V robot power was wired to the bottom of
the machine. This project monitors the machine's thermal behavior and PhotonVision pipeline
performance to support the decision on fan replacement.

## Mac Mini Connection

- **SSH**: `lightning@<ip>` (passwordless sudo)
- **Netdata dashboard**: `http://<ip>:19999`
- **IP**: Changes frequently (FRC robot network context). Check router or run `ipconfig getifaddr en0` on the machine.
- **PhotonVision UI**: `http://<ip>:5800`
- **NT4 port**: 5810 (PhotonVision NT4 server)

## Repo Layout

```
├── CLAUDE.md                                # this file
├── findings.md                              # session findings, quirks, and learnings
├── setup-guide.md                           # step-by-step setup for a new machine
├── netdata-plugins/
│   ├── netdata-macmon.plugin                # Apple Silicon monitoring (macmon + powermetrics)
│   ├── netdata-photonvision.plugin          # PhotonVision NT4 monitoring
│   └── netdata.conf                         # netdata [plugins] config
└── health.d/
    ├── photonvision.conf                    # latency and FPS health alerts
    └── macmon.conf                          # memory pressure health alert
```

## Deployed File Locations (on the Mac Mini)

| Repo file | Deployed path |
|-----------|--------------|
| `netdata-plugins/netdata-macmon.plugin` | `/opt/homebrew/etc/netdata/custom-plugins.d/netdata-macmon.plugin` |
| `netdata-plugins/netdata-photonvision.plugin` | `/opt/homebrew/etc/netdata/custom-plugins.d/netdata-photonvision.plugin` |
| `netdata-plugins/netdata.conf` | `/opt/homebrew/etc/netdata/netdata.conf` |
| `health.d/photonvision.conf` | `/opt/homebrew/etc/netdata/health.d/photonvision.conf` |
| `health.d/macmon.conf` | `/opt/homebrew/etc/netdata/health.d/macmon.conf` |

Plugins are also symlinked into:
`/opt/homebrew/Cellar/netdata/<version>/libexec/netdata/plugins.d/`

## Software Stack

- **Netdata**: 2.9.0 via Homebrew
- **macmon**: 0.6.1 via Homebrew (Apple Silicon metrics, sudoless)
- **pyntcore**: installed via `pip3 install robotpy-ntcore` (NT4 client)
- **powermetrics**: `/usr/bin/powermetrics` (Apple built-in, needs sudo)
- **Sudoers rule**: `/etc/sudoers.d/netdata-powermetrics`
  `lightning ALL=(root) NOPASSWD: /usr/bin/powermetrics`

## Deploying Changes

After editing a plugin file, copy to the Mac Mini and restart:

```bash
scp netdata-plugins/netdata-macmon.plugin lightning@<ip>:/opt/homebrew/etc/netdata/custom-plugins.d/
scp netdata-plugins/netdata-photonvision.plugin lightning@<ip>:/opt/homebrew/etc/netdata/custom-plugins.d/
ssh lightning@<ip> 'chmod +x /opt/homebrew/etc/netdata/custom-plugins.d/*.plugin && /opt/homebrew/bin/brew services restart netdata'
```

**scp removes the execute bit** - always `chmod +x` after copying.

## Netdata 2.9.0 Quirks (important)

1. **Plugin backoff/disabled state**: Plugins that crash repeatedly get permanently disabled.
   Fix: ensure `netdata-macmon = yes` and `netdata-photonvision = yes` are in `netdata.conf [plugins]`.

2. **macmon needs 2 restarts**: After a fresh Netdata start, `netdata-macmon` is often in
   backoff. Run `brew services restart netdata` a second time if `apple_silicon.*` charts don't appear.

3. **CHART format**: All multi-word strings in CHART lines must be single-quoted or they
   shift subsequent fields, causing wrong section/family names in the dashboard.

4. **Health template glob doesn't work**: `template: on: photonvision.*_latency` is not
   supported. Use individual `alarm:` entries per chart.

5. **Top-level section names can't be capitalized**: The nav section label comes from the
   chart type prefix (`apple_silicon`, `photonvision`) and Netdata renders it as-is.

## Charts Reference

### apple_silicon (macmon plugin)

| Chart | Family | Update rate | Notes |
|-------|--------|-------------|-------|
| `apple_silicon.temperatures` | Temperature | 1s | CPU avg + GPU avg (°C) |
| `apple_silicon.power` | Power | 1s | CPU, GPU, ANE, RAM, System Total (W) |
| `apple_silicon.thermal_pressure` | Thermal Pressure | 10s | 0=Nominal 1=Moderate 2=Heavy 3=Critical |
| `apple_silicon.memory_pressure` | Memory Pressure | 10s | kern.memorystatus_level (0-100, higher=more free) |
| `apple_silicon.ecpu` | Efficiency Cores | 1s | E-cluster frequency (MHz) |
| `apple_silicon.ecpu_cores_util` | Efficiency Cores | 10s | E0-E5 + E-avg utilization (%) |
| `apple_silicon.pcpu` | Performance Cores | 1s | P-cluster frequency (MHz) |
| `apple_silicon.pcpu_cores_util` | Performance Cores | 10s | P0-P3 + P-avg utilization (%) |
| `apple_silicon.gpu_freq` | GPU | 1s | GPU frequency (MHz) |
| `apple_silicon.gpu_util` | GPU | 1s | GPU utilization (%) |

### photonvision (photonvision plugin)

| Chart | Family | Notes |
|-------|--------|-------|
| `photonvision.status` | Connection Status | NT4 connected (0/1) |
| `photonvision.<cam>_latency` | Pipeline Latency | Per camera, ms |
| `photonvision.cameras_target` | Target Detection | All cameras on one chart (0/1) |
| `photonvision.cameras_fps` | Pipeline FPS | All cameras, derived from NT4 heartbeat delta |
| `photonvision.process_memory` | Process Memory | PhotonVision Java RSS (MiB) |

## Thermal Throttling

`apple_silicon.thermal_pressure` is the authoritative throttling signal.
- `0 = Nominal`: no throttling
- `1 = Moderate`: beginning to throttle
- `2 = Heavy`: significant throttling
- `3 = Critical`: severe throttling

CPU frequency variation at idle is NOT throttling - it is normal power-saving.
Fan RPM is NOT accessible on Apple Silicon Mac Mini via any public API.

## PhotonVision NT4

- NT4 server: `localhost:5810`
- `ntcore.MultiSubscriber(inst, ["/photonvision"])` REQUIRED for topic discovery
- 5-second discovery window after connect before emitting charts (prevents partial data)
- Process found via `lsof -i :5810 -sTCP:LISTEN -t` (robust to jar renames/moves)
- Cameras discovered dynamically; subtables starting with `.` are filtered (skips `.timesync`)

## Health Alert Thresholds

Tuned to observed baselines on this machine. Adjust if baselines differ on another machine.

| Alert | Warn | Crit | Baseline |
|-------|------|------|----------|
| leftcam latency | >25ms | >50ms | ~9ms |
| rightcam latency | >25ms | >50ms | ~9ms |
| arducam latency | >10ms | >25ms | ~0.5ms |
| cameras FPS | <30 | <15 | ~49 FPS |
| memory pressure | <20% free | <10% free | ~90% free |
