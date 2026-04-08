# Mac Mini PhotonVision Monitoring - Setup Guide

This guide sets up Netdata monitoring on a Mac Mini M4 running PhotonVision.
After completing setup you will have real-time charts for:
- CPU/GPU temperatures and power
- Per-core CPU utilization (E and P cores separately)
- Thermal throttle pressure
- System memory pressure
- PhotonVision pipeline latency, FPS, and hasTarget per camera
- PhotonVision process memory (RSS)

## Prerequisites

- Mac Mini M4 with macOS
- PhotonVision running (NT4 server on port 5810)
- SSH access
- Homebrew installed

## Step 1: Install Netdata

```bash
brew install netdata
brew services start netdata
```

Verify it's running at `http://<mac-ip>:19999`.

## Step 2: Install macmon

macmon provides Apple Silicon temperature, power, and CPU/GPU metrics without sudo.

```bash
brew install macmon
```

Verify: `macmon pipe -i 1000 -n 1` should output a JSON line.

## Step 3: Install pyntcore (NT4 client library)

```bash
pip3 install robotpy-ntcore
```

Verify: `python3 -c "import ntcore; print('OK')"` should print OK.

## Step 4: Allow sudo powermetrics without password

The macmon plugin uses `sudo powermetrics` for thermal pressure and per-core data.
Add a sudoers entry so Netdata can run it without a password prompt:

```bash
sudo visudo -f /etc/sudoers.d/netdata-powermetrics
```

Add this line (replace `lightning` with the username Netdata runs as):
```
lightning ALL=(ALL) NOPASSWD: /usr/bin/powermetrics
```

## Step 5: Create the custom plugins directory

```bash
mkdir -p /opt/homebrew/etc/netdata/custom-plugins.d
```

## Step 6: Install the plugins

Copy `netdata-macmon.plugin` and `netdata-photonvision.plugin` from this repo
into the custom plugins directory:

```bash
cp netdata-plugins/netdata-macmon.plugin /opt/homebrew/etc/netdata/custom-plugins.d/
cp netdata-plugins/netdata-photonvision.plugin /opt/homebrew/etc/netdata/custom-plugins.d/
chmod +x /opt/homebrew/etc/netdata/custom-plugins.d/netdata-macmon.plugin
chmod +x /opt/homebrew/etc/netdata/custom-plugins.d/netdata-photonvision.plugin
```

Create symlinks in the Netdata Cellar directory (adjust version as needed):

```bash
NETDATA_VERSION=$(brew info netdata --json | python3 -c "import sys,json; print(json.load(sys.stdin)[0]['installed'][0]['version'])")
PLUGINS_DIR="/opt/homebrew/Cellar/netdata/${NETDATA_VERSION}/libexec/netdata/plugins.d"

ln -sf /opt/homebrew/etc/netdata/custom-plugins.d/netdata-macmon.plugin \
    "${PLUGINS_DIR}/netdata-macmon.plugin"
ln -sf /opt/homebrew/etc/netdata/custom-plugins.d/netdata-photonvision.plugin \
    "${PLUGINS_DIR}/netdata-photonvision.plugin"
```

## Step 7: Configure netdata.conf

Edit `/opt/homebrew/etc/netdata/netdata.conf` (create if it doesn't exist):

```bash
cat > /opt/homebrew/etc/netdata/netdata.conf << 'EOF'
# netdata configuration

[plugins]
    cups = no
    ioping = no
    netdata-macmon = yes
    netdata-photonvision = yes
EOF
```

The explicit `= yes` entries are critical - without them, Netdata 2.9.0 may keep
the plugins in a disabled/backoff state after any crash.

## Step 8: Install health alerts

```bash
mkdir -p /opt/homebrew/etc/netdata/health.d
cp health.d/photonvision.conf /opt/homebrew/etc/netdata/health.d/
cp health.d/macmon.conf /opt/homebrew/etc/netdata/health.d/
```

Adjust the latency thresholds in `photonvision.conf` to match your camera baselines.
The defaults assume left/right cameras at ~9ms and arducam at ~0.5ms.

## Step 9: Restart Netdata

```bash
brew services restart netdata
```

Wait 15-20 seconds, then check `http://<mac-ip>:19999`.

If the `apple_silicon` section does not appear, run a second restart:

```bash
brew services restart netdata
```

This is a known Netdata 2.9.0 behavior - the macmon plugin sometimes needs two
restarts to clear an internal backoff state on first setup.

## Step 10: Verify

Check all expected charts are present:

```bash
curl -s http://localhost:19999/api/v1/charts | python3 -c "
import sys, json
d = json.load(sys.stdin)
for k in sorted(d['charts']):
    if 'silicon' in k or 'photon' in k:
        print(k)
"
```

Expected output:
```
apple_silicon.ecpu
apple_silicon.ecpu_cores_util
apple_silicon.gpu_freq
apple_silicon.gpu_util
apple_silicon.memory_pressure
apple_silicon.pcpu
apple_silicon.pcpu_cores_util
apple_silicon.power
apple_silicon.temperatures
apple_silicon.thermal_pressure
photonvision.cameras_fps
photonvision.cameras_target
photonvision.process_memory
photonvision.status
photonvision.<cam>_latency   (one per camera)
```

Check alerts are registered:

```bash
curl -s "http://localhost:19999/api/v1/alarms?all" | python3 -c "
import sys, json
d = json.load(sys.stdin)
for k, v in d.get('alarms', {}).items():
    if any(x in k for x in ['photon', 'memory', 'fps']):
        print(k, ':', v.get('status'))
"
```

All should show `CLEAR` (or `UNINITIALIZED` for the first minute, which resolves automatically).

## Adapting for Different Camera Names

The photonvision plugin dynamically discovers cameras from NT4 - no configuration needed.
Camera dimension labels are assigned by `cam_label()` in the plugin:
- Names containing `left` -> "left cam"
- Names containing `right` -> "right cam"
- Names containing `arducam` or `ov2311` -> "arducam"
- Anything else -> derived from the NT4 topic name

To add a label for a new camera type, edit the `cam_label()` function in
`netdata-photonvision.plugin`.

## Adapting for Different Apple Silicon Chips

The macmon plugin auto-detects core topology (E vs P cores, how many of each) from
powermetrics output at runtime. No configuration change is needed for different M-series chips.

If using a chip other than M4, verify the P-core max frequency is correct in the macmon
plugin (currently unused since throttle charts were removed, but kept as a constant):
```python
PCPU_MAX_MHZ = 4464   # Apple M4
```

## Troubleshooting

**Plugin not starting / no apple_silicon section:**
1. Check `cat /opt/homebrew/var/log/netdata/daemon.log | grep macmon | tail -20`
2. Ensure `netdata-macmon = yes` is in `netdata.conf [plugins]`
3. Run `brew services restart netdata` a second time

**PhotonVision charts missing:**
1. Confirm PhotonVision is running: `lsof -i :5810 -sTCP:LISTEN`
2. Check plugin is executable: `ls -la /opt/homebrew/etc/netdata/custom-plugins.d/`
3. Check logs: `grep photon /opt/homebrew/var/log/netdata/daemon.log | tail -20`

**cannot popen error in logs:**
The symlink in the Cellar directory is missing or broken. Re-run Step 6.

**Partial data indicator on combined charts:**
This happens if charts were previously defined with fewer dimensions. Fix by temporarily
renaming the chart ID (e.g., `photonvision.cameras_target2`), restarting, then renaming back.

**scp removes execute bit:**
Always `chmod +x` after copying plugin files via scp.

## File Locations Reference

| File | Path |
|------|------|
| Custom plugins dir | `/opt/homebrew/etc/netdata/custom-plugins.d/` |
| Symlinks dir | `/opt/homebrew/Cellar/netdata/<version>/libexec/netdata/plugins.d/` |
| netdata.conf | `/opt/homebrew/etc/netdata/netdata.conf` |
| Health alerts | `/opt/homebrew/etc/netdata/health.d/` |
| Netdata logs | `/opt/homebrew/var/log/netdata/` |
| Netdata dashboard | `http://<mac-ip>:19999` |
