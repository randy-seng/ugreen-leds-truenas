<p align="center">
  <img src="assets/icon.png" width="160" alt="">
</p>

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: light)"
            srcset="assets/title-light.svg">
    <img src="assets/title-dark.svg"
         height="48" alt="ugreen-leds-truenas">
  </picture>
</h1>

Front-panel LEDs for UGREEN DX/DXP NAS units running TrueNAS SCALE, with **no kernel module**:
power and network LEDs, plus one per drive bay, behaving the way UGOS drives them.

| LED | Behaviour |
| --- | --- |
| Power | steady |
| Network | steady with link, blinks on traffic like a switch port LED, off without link |
| Bay 1–n | steady while a SATA disk is present, blinks on disk I/O, **red while any ZFS pool is not `ONLINE`**, off when the bay is empty |

Set `UGREEN_IDLE=off` for a dark panel: the network and bay LEDs then light only to blink on
activity, and a bay still shows steady red while a pool is not `ONLINE`.

It installs as a **TrueNAS Custom App** from a single YAML paste. It survives TrueNAS updates,
because it never touches the read-only root filesystem.

The hardened non-root daemon completed [two 60-second hardware trials](#dxp4800-plus-hardware-trial)
on a UGREEN DXP4800 Plus running TrueNAS SCALE 25.10.10. See the compatibility
table below for earlier reports on other models.

## Why not the existing options

The LED controller was reverse-engineered by
[miskcoo/ugreen_leds_controller](https://github.com/miskcoo/ugreen_leds_controller), which every
other guide builds on. Its main path is an out-of-tree kernel module (`led-ugreen`). On TrueNAS
that module has to be rebuilt against the exact kernel and re-installed after **every** update,
because the root filesystem is read-only and replaced wholesale — the single most-reported
problem in [upstream issue #13](https://github.com/miskcoo/ugreen_leds_controller/issues/13).
The cron-job alternative using the upstream CLI survives updates but only shows pool health every
few minutes, with no activity blinking.

The controller is just an I2C device (address `0x3a` on the Intel SMBus). This project speaks
the same wire protocol from userspace through the stock `i2c-dev` interface, in ~300 lines of
standard-library Python, packaged as a container. Nothing depends on the kernel version.

## Install on TrueNAS SCALE

1. **Load `i2c-dev` at boot.** The TrueNAS kernel ships it but doesn't load it, and a container
   can't `modprobe` on the host. Go to **System → Advanced Settings → Init/Shutdown Scripts → Add**.
   Select *Command*, enter `/usr/sbin/modprobe i2c-dev`, choose *Pre Init*, set the timeout
   to 10 seconds, check *Enabled* and save. Use the path returned by `command -v modprobe`
   if it differs on your system.

   Load it now without rebooting, from **System → Shell**:

   ```bash
   sudo modprobe i2c-dev
   grep -l '^SMBus I801 adapter' /sys/class/i2c-dev/i2c-*/device/name
   ```

   Identify the bus before installing. For example, if the result ends in
   `i2c-3/device/name`, confirm `ls -l /dev/i2c-3` shows a character device and change
   the **entire** entry under `devices` to `- /dev/i2c-3:/dev/i2c-3:rw`. Bus 0 in the
   template is only an example. If there are zero or multiple matches, resolve which
   adapter drives the panel before continuing. For multiple matches also set
   `UGREEN_I2C_DEV` to the confirmed path.

   **Check the device group, including when upgrading from a root-based install.**
   Substitute the confirmed bus number below.

   ```bash
   stat -c 'Device %n  permissions %A  group %G  GID %g' /dev/i2c-0
   ```

   The tested DXP4800 Plus showed `crw-rw----` and group `i2c` with GID `132`.
   If your I²C group has a different number, replace `"132"` under `group_add`
   with that quoted number. Keep `user: "65534:65534"`. If the group is root or
   lacks read/write access, resolve the device permissions before installing.
   Avoid granting the container group 0 or making the device world-writable.

2. **Install the app.** **Apps → Discover Apps → Custom App → Install via YAML.** Name it
   `ugreen-leds` and paste your edited [`ugreen-leds.yml`](ugreen-leds.yml). The daemon is
   embedded in the `UGREEN_LED_SOURCE` environment variable. Python runs it directly
   in memory, so Compose needs no writable config destination or separate script file.

   Within a few seconds the power and network LEDs come on and the bay LEDs light, then flicker
   as the disks are read.

3. **Verify.**

   ```bash
   sudo docker logs ugreen-leds                                      # bus found; bay1=sda …
   sudo docker exec ugreen-leds python3 -c "import os; exec(os.environ['UGREEN_LED_SOURCE'])" status
   sudo dd if=/dev/sda of=/dev/null bs=1M count=512 iflag=direct      # bay 1 alone should blink
   ```

   If the wrong bay blinks, see *Bay mapping* below.

To change a setting later, edit the app's YAML in the UI and redeploy. Recheck
the bus and GID after OS or hardware changes. Preserve both settings and your tunables
when updating. A missing mapped node prevents startup. If discovery selects an
unmapped bus, check the mapping before changing permissions.

## Settings

All optional, set as environment variables on the service in the YAML:

| Variable | Default | Meaning |
| --- | --- | --- |
| `UGREEN_BRIGHTNESS` | `180` | 0–255. Set `64` to retain the previous dimmer setting. |
| `UGREEN_BAYS` | `ata1,ata2,ata3,ata4` | SATA ports in physical bay order (up to 8). Add ports for 6/8-bay units. |
| `UGREEN_NET_MIN_BYTES` | `1` | Bytes per sample before the network LED counts it as traffic. `65536` (~5 Mbit/s at the default poll) ignores background chatter; `1048576` blinks only for LAN-speed transfers. |
| `UGREEN_NET_IFACES` | all NICs with a device | Comma-separated interfaces for the network LED. |
| `UGREEN_COLOR_POWER` / `_NETDEV` / `_DISK` / `_FAIL` | white, white, white, red | `R,G,B` each 0–255. If a LED shows the wrong colour, try each channel alone (e.g. `0,255,0`). A channel that stays dark usually means that colour has failed in the LED itself, which happens to these RGB LEDs with age ([#5](https://github.com/pjrobot/ugreen-leds-truenas/issues/5), [Reddit](https://www.reddit.com/r/UgreenNASync/comments/1xftclu/2_years_in_and_the_green_leds_are_dying_out/)). Pick a colour that doesn't use it. |
| `UGREEN_POLL_SECONDS` | `0.1` | Activity sampling interval. |
| `UGREEN_HOLD_SECONDS` | `0.3` | Keep blinking this long after the last I/O. |
| `UGREEN_IDLE` | `on` | `off` leaves the network and bay LEDs dark when idle, so they only blink on activity. Power stays on, and a degraded pool still turns the bays steady red. |
| `UGREEN_RESCAN_SECONDS` | `30` | Disk/NIC/pool re-discovery and full LED re-sync. |
| `UGREEN_I2C_DEV` | auto | Force a `/dev/i2c-N` instead of detecting the SMBus I801 adapter. |

## Container permissions

The daemon runs as UID and GID 65534. Its supplementary I²C group gives it
read/write access to the mapped node. The service drops all Linux capabilities,
sets `no-new-privileges` and uses a read-only root filesystem. Docker limits it
to 64 MiB of memory and 32 tasks (processes and threads combined).

Python writes logs to stdout and skips bytecode caches. The controller needs read
and write access for status and commands. The mapping grants access to **every
address on that one bus**, including devices other than the LED controller at
`0x3a`. It grants no device creation permission. Keep the default adapter detection
unless you have verified an override. An override cannot grant device access.

The daemon reads disk activity from sysfs and pool state from `/proc/spl/kstat/zfs`.
When checking a new installation, compare the detected NICs, bays and pool health
with TrueNAS and confirm that traffic blinks the network LED. Missing pool files can
look like a healthy system.

### Why host networking remains

The daemon needs no sockets, but Linux scopes [network interfaces and
`/sys/class/net`](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
to the network namespace. Bridge mode exposes the container's own interfaces and
`none` leaves only loopback. Setting `UGREEN_NET_IFACES` alone cannot restore host
carrier or traffic counters. Host mode preserves discovery and rescans, but gives
the process access to host-local network services. The daemon opens no listeners.

An isolation option for future testing is `network_mode: none` with read-only
mounts of each physical NIC's carrier and RX/TX counters at a separate path.
That requires a separate network data path in the daemon and handling interface
renames and hotplug. Simply mounting the class directory leaves relative symlinks
into the container's sysfs.

### Updating the image

The official Python image is pinned to a multi-platform index. To refresh it,
check for `linux/amd64` (DXP4800 Plus) and compare the reported index digest with
the hash of the raw index. Replace the digest only if they match, then run both checks.

```sh
docker buildx imagetools inspect python:3-alpine
docker buildx imagetools inspect --raw python:3-alpine | shasum -a 256
mise-tasks/check
docker compose -f ugreen-leds.yml config --quiet
```

## Bay mapping

Bays are mapped by the SATA port in each disk's sysfs path (`ata1`…), which is stable across
boots unlike `/dev/sdX`. On the DXP4800 Plus `ata1`–`ata4` are bays 1–4 in order. Other models
may wire the ports differently — the DXP6800 Pro, for example, is known upstream to be
`ata3,ata4,ata5,ata6,ata1,ata2`. The `dd` in step 3 is the test: if the wrong bay blinks, run
`status` to see which disk is on which port and set `UGREEN_BAYS` to the ports in physical order.

## Compatibility

| Model | OS | Status |
| --- | --- | --- |
| DX4600 Pro | TrueNAS 27.0.1 | ✅ reported working by a user ([#5](https://github.com/pjrobot/ugreen-leds-truenas/issues/5)); that unit's power LED has lost its green, a hardware fault, not the model |
| DXP2800 | version not reported | ✅ reported working by a user ([#1](https://github.com/pjrobot/ugreen-leds-truenas/issues/1)) |
| DXP4800 Plus | TrueNAS SCALE 25.04.2.6 | ✅ tested |
| DXP4800 Plus | TrueNAS SCALE 25.10.10 | [Hardened non-root trials](#dxp4800-plus-hardware-trial) |
| DXP8800 Plus | TrueNAS SCALE (version not reported), app v0.2.0 | ✅ reported working by a user ([#1](https://github.com/pjrobot/ugreen-leds-truenas/issues/1#issuecomment-6675425700)); correct disk mapping required |
| other DX/DXP | any Linux with `i2c-dev` | untested — same controller per upstream; please open an issue with your `status` output |

### DXP4800 Plus hardware trial

On 26 December 2026, the hardened daemon completed two 60-second runs in
temporary containers on TrueNAS SCALE 25.10.10 at brightness 180. Both runs
used UID/GID 65534, supplementary group 132, a single I²C device (`/dev/i2c-0`),
a read-only root filesystem, all capabilities dropped, no new privileges,
host networking, 64 MiB of memory and a 32-task limit.

**First run (`ec023fa`).** The operator confirmed steady power, blinking on
network and disk activity, and an unlit empty fourth bay. The trial wrapper
retried one invalid status reply from bay 1 before startup and one from bay 2
during restoration. Both recovered, prompting the addition of retries to the
daemon's status reader.

**Native retry verification ([`e037e57`](https://github.com/randy-seng/ugreen-leds-truenas/commit/e037e5741bdbe974a6ed9bfb12a9ade43114d304)).**
An in-memory test first verified recovery from invalid replies, the 100 ms
retry delay and the three-invalid-reply limit. During the hardware trial,
the controller returned one invalid reply for power (register `0x81`) and
one for bay 2 (`0x84`). The daemon's status reader recovered both on the
next read. No channel exhausted its retry budget.

Both runs ended by timer. The trial wrapper restored power and bay 4 to ON
and the network LED and bays 1–3 to OFF. It verified that mode, brightness,
colour and timing matched the original readings on all six channels after
each run. Normal daemon shutdown leaves the LEDs in their configured idle
states. Neither trial tested a degraded pool.

### Post-reboot verification on TrueNAS SCALE 25.10.10

A separate reboot of the DXP4800 Plus confirmed automatic `i2c-dev` loading.
The boot ID changed and the enabled Pre Init command `/usr/sbin/modprobe i2c-dev`
retained its 10-second timeout. Without a manual `modprobe`, both `i2c_dev` and
`i2c_i801` were loaded. The Intel SMBus I801 adapter at `efa0` remained on
`/dev/i2c-0`, owned by `root:i2c` with mode `0660` and GID `132`. The existing
device mapping and supplementary group still matched the host.

To repeat the check, run these commands after rebooting and before loading
any modules manually. Use your own bus number if it differs.

```sh
lsmod | grep -E '^(i2c_dev|i2c_i801)[[:space:]]'
cat /sys/class/i2c-dev/i2c-0/device/name
stat -c '%n %U:%G mode=%a GID=%g' /dev/i2c-0
```

The Custom App had not been installed, so automatic app startup and its
ordering relative to device creation remain unverified.

## Running without Docker

`ugreen_leds.py` is a standalone script (Python 3.8+, no dependencies) and the same code that is
embedded in the YAML. For Debian, Proxmox or any systemd host with a writable root, see
[`ugreen-leds.service`](ugreen-leds.service). Not recommended on TrueNAS, where the root
filesystem is reset on every update.

`UGREEN_DRY_RUN=1` logs the I2C frames instead of sending them, and `UGREEN_SYSFS` /
`UGREEN_PROCFS` point the discovery at a fixture tree, which is how it is tested without
hardware. `mise run test` runs the unit tests in [`tests/`](tests/) against a simulated LED
controller that speaks the wire protocol below (and drops commands on request, like the real
one under load). `mise run check` also verifies the shipped user, supplementary group,
resource limits, device mapping and embedded daemon, then runs its dry-run status command.
Without [mise](https://mise.jdx.dev), run the scripts directly: `mise-tasks/test`,
`mise-tasks/check`.

## How it works

The `status` command retries short, all-zero or checksum-invalid replies after
100 ms. It stops after three invalid replies or five total transfers per LED,
including busy-bus retries. It reports an unavailable channel and continues
with the remaining LEDs. The activity loop and write retry timing are unchanged.

Each command is a 12-byte SMBus I2C-block write to register *led id*:
`[id, 0xA0, 0x01, 0x00, 0x00, cmd, p1, p2, p3, p4, cksum_hi, cksum_lo]`, where the checksum is
the plain sum of bytes 1–9. Commands: `0x01` brightness, `0x02` colour (R,G,B), `0x03` on/off,
`0x04` blink and `0x05` breathe (cycle and on-time in ms, big-endian). Register `0x80` reads `1`
if the last command was accepted; an 11-byte block read from `0x81 + id` returns the LED's
state. LED ids: power 0, network 1, bays 2–9.

Blinking uses the controller's own hardware blink mode (100 ms on / 100 ms off), so an I/O burst
costs two writes — blink on, steady again — rather than one per sample. Activity is detected by
watching `/sys/block/<dev>/stat` and `/sys/class/net/<if>/statistics`; pool health comes from
`/proc/spl/kstat/zfs/<pool>/state`.

## Credits and licence

The protocol, the LED ids and the model-specific port orders come from
[miskcoo/ugreen_leds_controller](https://github.com/miskcoo/ugreen_leds_controller) (MIT), which
did all the reverse-engineering. This is an independent userspace implementation of that
protocol, MIT licensed — see [LICENSE](LICENSE).
