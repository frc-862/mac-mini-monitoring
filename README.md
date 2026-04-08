# FRC Team 862 - Mac Mini Monitoring

Real-time monitoring for the Mac Mini M4 running PhotonVision on the robot. Tracks vision pipeline health (latency, FPS, target detection) and machine thermal behavior (temperature, power draw, CPU utilization, thermal throttle pressure) via Netdata.

## Background

The Mac Mini's internal fan connector was damaged when 12V robot power was incorrectly connected to the machine. An external fan was attached as a temporary fix. This monitoring setup supports the decision on whether/how to replace the fan by correlating thermal behavior with vision pipeline performance.

## What Gets Monitored

**PhotonVision pipeline** (from NetworkTables 4, updated every second):
- Pipeline latency per camera (ms)
- FPS per camera (derived from NT4 heartbeat)
- Has-target status for all cameras
- NT4 connection status
- PhotonVision process memory (RSS)

**Apple Silicon hardware** (via macmon + powermetrics):
- CPU and GPU temperatures
- CPU, GPU, ANE, and total system power draw (W)
- Thermal throttle pressure (0=Nominal, 1=Moderate, 2=Heavy, 3=Critical)
- Per-cluster and per-core CPU frequency and utilization
- GPU frequency and utilization
- System memory pressure

## Repo Layout

```
├── README.md
├── CLAUDE.md                                # AI assistant context
├── findings.md                              # Technical findings and Netdata quirks
├── setup-guide.md                           # Step-by-step setup for a new machine
├── dashboard-guide.md                       # Non-technical guide to reading the dashboard
├── netdata-plugins/
│   ├── netdata-macmon.plugin                # Apple Silicon monitoring plugin
│   ├── netdata-photonvision.plugin          # PhotonVision NT4 monitoring plugin
│   └── netdata.conf                         # Netdata plugin enable/disable config
└── health.d/
    ├── photonvision.conf                    # Latency and FPS health alerts
    └── macmon.conf                          # Memory pressure health alert
```

## Quick Start (New Machine)

See `setup-guide.md` for the full walkthrough. Summary:

1. Install Netdata, macmon, and robotpy-ntcore via Homebrew/pip
2. Add a sudoers rule for powermetrics
3. Copy plugin files and health configs to the Netdata config directory
4. Symlink plugins into the Netdata Cellar directory and `chmod +x`
5. Merge `netdata.conf` plugin entries
6. Restart Netdata (twice - see Quirks below)

## Deploying Updates

After editing a plugin locally:

```bash
scp netdata-plugins/netdata-macmon.plugin lightning@<ip>:/opt/homebrew/etc/netdata/custom-plugins.d/
scp netdata-plugins/netdata-photonvision.plugin lightning@<ip>:/opt/homebrew/etc/netdata/custom-plugins.d/
ssh lightning@<ip> 'chmod +x /opt/homebrew/etc/netdata/custom-plugins.d/*.plugin && brew services restart netdata'
```

Note: `scp` strips the execute bit - always `chmod +x` after copying.

## Dashboard Access

`http://<mac-mini-ip>:19999`

The IP can change frequently in the FRC robot network context. Check your router or run `ipconfig getifaddr en0` on the machine.

See `dashboard-guide.md` for a non-technical walkthrough of each chart.

## Key Quirks

- **macmon needs 2 restarts** after a fresh Netdata start. If `apple_silicon.*` charts don't appear, run `brew services restart netdata` a second time.
- **Thermal throttle vs. frequency scaling**: CPU frequency variation at idle is normal power-saving behavior, not thermal throttling. Use `apple_silicon.thermal_pressure` (must be > 0) as the authoritative throttle indicator.
- **Fan RPM is not available**: `powermetrics -s smc` exits with code 64 on Mac Mini M4. No fan data is accessible via any public macOS API on this hardware.

See `findings.md` for the full list of Netdata 2.9.0 quirks and technical details.

## Health Alert Thresholds

Tuned to observed baselines on this machine.

| Alert | Warn | Crit | Observed baseline |
|-------|------|------|-------------------|
| Left cam latency | >25ms | >50ms | ~9ms |
| Right cam latency | >25ms | >50ms | ~9ms |
| Arducam latency | >10ms | >25ms | ~0.5ms |
| Cameras FPS | <30 | <15 | ~49 FPS |
| Memory pressure | <20% free | <10% free | ~90% free |

## Software Stack

| Software | Version | Install |
|----------|---------|---------|
| Netdata | 2.9.0 | `brew install netdata` |
| macmon | 0.6.1 | `brew install vladkens/tap/macmon` |
| robotpy-ntcore | latest | `pip3 install robotpy-ntcore` |
| powermetrics | built-in | requires sudoers rule |
