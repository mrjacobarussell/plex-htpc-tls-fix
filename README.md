# Plex HTPC (Linux snap) — "certificate verify failed" playback fix

## Symptom

Plex HTPC (`snap install plex-htpc`) on Linux fails **every** playback attempt with:

```
ffmpeg: tls: error:0A000086:SSL routines::certificate verify failed
stream: Failed to open https://<host>.<hash>.plex.direct:32400/...
```

The app otherwise works fine — you can log in and browse your library, playback just never starts. Error shown in the UI is a generic "An unexpected playback problem occurred."

## Root cause

This is **not** a stale-package problem in the way it first looks. Plex's `plex.direct` dynamic-DNS certificates are issued by Let's Encrypt from a newly-generated certificate chain:

- Intermediate: `Let's Encrypt YR2`
- Root: **`ISRG Root YR`** (generated 2025-09-03)

As of this writing, `ISRG Root YR` is **not yet included in any standard trust store** — not Mozilla's bundle, not Ubuntu's `ca-certificates` package, nothing. Confirmed by testing against a fully up-to-date Ubuntu system:

```bash
curl -sv https://<your-server-ip-dashed>.<hash>.plex.direct:32400/identity
# SSL certificate OpenSSL verify result: unable to get local issuer certificate (20)
```

This fails identically on the live system CA store, not just inside the snap.

On top of that, Plex HTPC's own code **hardcodes** its TLS CA file path to the snap's bundled `resources/cacert.pem` via an internal mpv property set — it ignores `SSL_CERT_FILE`/`SSL_CERT_DIR` environment variables, and overrides anything set in a user `mpv.conf` a few hundred milliseconds after it loads. So even fixing your system trust store alone does **not** fix the app — you have to patch the bundle the app actually reads.

Reference: Let's Encrypt's own certificate page (https://letsencrypt.org/certs/) lists `ISRG Root YR` under **"New Roots (Not Yet in Trust Stores)"**.

## The fix

### 1. Add the new root to your system (harmless, fixes other apps too)

```bash
curl -s https://letsencrypt.org/certs/gen-y/root-yr.pem -o /tmp/root-yr.pem
sudo cp /tmp/root-yr.pem /usr/local/share/ca-certificates/isrg-root-yr.crt
sudo update-ca-certificates
```

Verify:

```bash
openssl x509 -in /tmp/root-yr.pem -noout -subject -dates
# subject=C = US, O = ISRG, CN = Root YR
```

### 2. Patch the Plex HTPC snap's bundled cert file

The snap ships as a read-only squashfs mount, and the app ignores the system trust store, so you need to rebuild the package with a patched bundle.

```bash
# Find the installed snap's revision and backing file
snap list plex-htpc
# e.g. plex-htpc  1.71.1  73  latest/stable  plexinc**

sudo mkdir -p /tmp/plex-htpc-repack
cd /tmp/plex-htpc-repack
sudo unsquashfs -d extracted /var/lib/snapd/snaps/plex-htpc_73.snap   # use your revision number

# Replace the stale bundle with your current system one, then add the new root
sudo cp /etc/ssl/certs/ca-certificates.crt extracted/resources/cacert.pem
sudo bash -c 'cat /tmp/root-yr.pem >> extracted/resources/cacert.pem'

# Repack
sudo mksquashfs extracted plex-htpc-patched.snap -comp xz -no-fragments -no-progress

# Install locally (bypasses signature check since we modified the package)
sudo snap install plex-htpc-patched.snap --dangerous
```

This installs as a new local revision (e.g. `x1`) alongside/instead of the official one. `snap list plex-htpc` will show it with no publisher listed, confirming it's the locally-patched build.

### 3. Verify the actual fix before relying on it

```bash
echo | openssl s_client -connect <your-server-ip-dashed>.<hash>.plex.direct:32400 \
  -servername <your-server-ip-dashed>.<hash>.plex.direct \
  -CAfile extracted/resources/cacert.pem 2>&1 | grep "Verify return code"
# Verify return code: 0 (ok)
```

Then relaunch Plex HTPC and try playback.

## Caveats

- **This is a local workaround, not a redistribution.** This repo contains no Plex binaries, no decompiled code, and no copies of the snap package — only the shell commands to patch the certificate bundle on your own already-installed copy. You need your own legitimate `snap install plex-htpc` first.
- If `snap refresh` ever pulls a new official revision, it will overwrite this patch and the bug may return until Plex ships their own fix with a caught-up CA bundle (which should happen naturally as `ISRG Root YR` propagates into standard distro `ca-certificates` packages over time).
- Check `snap list plex-htpc` after any snap refresh — if the revision number changed, re-run step 2.

## Tested on

- Ubuntu Server 24.04 LTS, Plex HTPC 1.71.1 (snap rev 73), Intel UHD 630 iGPU.

## Changing output resolution (4K / 2K / 1080p / 720p)

Resolution is set via `xrandr` on the `HDMI-1` output and saved by adding the line to `~/.xinitrc` **before** the `exec plex-htpc` line, so it's reapplied on every X session start (reboot, crash-restart, etc).

Live change (takes effect immediately, doesn't survive reboot on its own):

```bash
DISPLAY=:0 xrandr --output HDMI-1 --mode <MODE>
```

Where `<MODE>` is one of:

| Resolution | Mode string   | Notes |
|---|---|---|
| 4K / UHD   | `3840x2160` | Needs real HDMI 2.0 bandwidth (18Gbps) end-to-end — see caveat below |
| 2K / QHD   | `2560x1440` | Good middle ground if 4K60 isn't achievable |
| 1080p      | `1920x1080` | Safe default, 60Hz everywhere |
| 720p       | `1280x720`  | Test resolution / fallback |

To persist across reboot, edit `~/.xinitrc`:

```sh
#!/bin/sh
xset s off
xset -dpms
xset s noblank
xrandr --output HDMI-1 --mode 1920x1080    # <- change this line
unclutter -idle 0.5 -root &
openbox-session &
sleep 2
exec /snap/bin/plex-htpc --no-sandbox
```

**Caveat — DisplayPort-only mini-PCs (e.g. Dell OptiPlex Micro with no native HDMI port):** if you're going DP → HDMI through an adapter/cable to reach the TV, the adapter chip itself is a common hidden bottleneck. A cheap "active DP to HDMI" adapter rated only for HDMI 1.4 bandwidth will cap out at **4K@30Hz** even though the GPU and TV both support 4K60 — this looks identical to a GPU or TV limitation but isn't. Confirm via:

```bash
DISPLAY=:0 xrandr --verbose | grep -A2 '3840x2160'
# look at the reported Hz values per mode — if 4K only lists 30/25/24/29.97/23.98 and never 50/59.94/60, that's the HDMI 1.4 ceiling
```

If you need real 4K@60Hz, buy a converter explicitly spec'd **DP 1.2 → HDMI 2.0, 18Gbps, 4K@60Hz** — not just "4K supported" (that phrase alone usually means 4K30).

## Live TV idle timeout (auto-stop after N hours of no input)

Plex HTPC has **no built-in setting** for this — checked `~/snap/plex-htpc/common/plex.ini` end to end; the only idle-adjacent keys are `ScreensaverType` (cosmetic only, doesn't pause/stop playback) and the Plex Pass "sleep-timer" feature flag (manual, per-session, user-set in the player UI — not automatic). Live TV will stream indefinitely with no input otherwise.

This fix bolts on an external idle check via `xprintidle` (X11 input idle time — keyboard/mouse/remote) + cron, since cron itself has no idea what "idle" means.

### 1. Install dependencies

```bash
sudo apt-get update
sudo apt-get install -y xprintidle cron
```

### 2. Idle-check script (`~/idle-kill-plex.sh`)

```sh
#!/bin/sh
export DISPLAY=:0
export XAUTHORITY=/home/<user>/.Xauthority

IDLE_MS=$(xprintidle 2>/dev/null)
THRESHOLD_MS=12600000   # <- change this value, see table below

if [ -n "$IDLE_MS" ] && [ "$IDLE_MS" -gt "$THRESHOLD_MS" ]; then
    if pgrep -f plex-htpc > /dev/null; then
        pkill -f plex-htpc
        echo "$(date): killed plex-htpc, idle for ${IDLE_MS}ms" >> /home/<user>/idle-kill-plex.log
    fi
fi
```

`chmod +x ~/idle-kill-plex.sh`

`THRESHOLD_MS` examples (idle time in milliseconds):

| Desired timeout | `THRESHOLD_MS` value |
|---|---|
| 2 hours   | `7200000`  |
| 3.5 hours | `12600000` |
| 4 hours   | `14400000` |

(Formula: hours × 3600 × 1000.)

### 3. Schedule it via cron (checks every 10 min)

```bash
(crontab -l 2>/dev/null; echo '*/10 * * * * /bin/sh /home/<user>/idle-kill-plex.sh') | crontab -
```

### What actually happens when it kills plex-htpc

`~/.xinitrc`'s last line is `exec plex-htpc` — the app *is* the X session's client process, not a child of it. So `pkill -f plex-htpc` doesn't just close the app:

1. `xinit`'s watched client dies → `xinit` tears down the X server
2. `startx` (called via `exec` from `~/.bash_profile` on autologin) exits
3. `getty@tty1.service` (configured with `Restart=always` + autologin) spawns a fresh login
4. The whole autologin → `startx` → `.xinitrc` chain runs again → plex-htpc launches fresh

Net effect: a few seconds of blank screen, then it lands back on the Plex HTPC home/startup screen. It is not a soft "pause," it's a full session bounce — by design, since nothing softer is exposed by the app.

**Known limitation:** `xprintidle` only tracks X11 input (keyboard/mouse/remote-as-input-event). It has no idea whether a show is actually playing, paused on a menu, or just sitting on Live TV — it kills purely on "no button presses for N hours," which can cut off a long movie with no remote interaction. Size `THRESHOLD_MS` accordingly (3.5–4hrs covers most movies).

## TODO

- **Consolidate the full build into one script.** Right now this repo documents the TLS patch, resolution/xinitrc setup, and idle-timeout setup as separate manual command blocks. Combine the whole HTPC build (base X11/kiosk packages, Plex HTPC snap install + TLS patch, autologin config, `.xinitrc`, audio sink setup, idle-timeout cron) into a single idempotent shell script that can be fetched and run directly, e.g.:
  ```bash
  curl -sL https://raw.githubusercontent.com/mrjacobarussell/plex-htpc-tls-fix/main/install.sh | bash
  ```
  Should be safe to re-run (idempotent) since a full OS reinstall + rebuild is a realistic recovery path for this box, and doing all these steps by hand each time is slow and error-prone (confirmed 2026-11-28, i5-8500T CPU swap + OS reinstall).
